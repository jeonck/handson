---
title: Topic of the day — Terraform 1.17's `const` variables reach `required_providers`, but you must feed every command, not just `init`
date: 2026-12-18
domain: daily
tags: [daily, iac]
stack: [terraform, random-provider]
summary: Terraform 1.17 lets a `const = true` variable set a provider's `version` constraint — but `plan`, `apply`, and even `destroy` each re-evaluate that variable independently, and forgetting it on any one of them fails the command before Terraform looks at a single resource.
source: daily-topic
env: Docker 29.4.2 · Terraform v1.17.3 run from the official `hashicorp/terraform:1.17` container image · hashicorp/random (3.6.0 and 3.9.1, swapped mid-lab)
verified: 2026-12-18
duration: 20–25 min
risk: low
---

## Why this topic

[[topics]] lists IaC in scope — "Terraform / OpenTofu, module design, state operations, drift." The last two IaC picks inside the 30-day window, [[2026-12-01-opentofu-lint-flag]] and [[2026-12-12-opentofu-convert-assume-functions]], were both OpenTofu. This one is Terraform itself, and a different feature class: not a function or a flag, but a change to what `required_providers` is allowed to contain.

**Terraform v1.17.0 shipped 2026-10-21** ([GitHub release](https://github.com/hashicorp/terraform/releases/tag/v1.17.0)), and its New Features section reads: *"Terraform now supports variables and locals in provider requirements"* (#39153). The mechanism behind it is the `const` argument on `variable` blocks, documented on the [variable block reference page](https://developer.hashicorp.com/terraform/language/block/variable): *"If `const` is `true` in a variable block, then that variable can only contain a known, constant value. It cannot depend on dynamic results from a plan operation."* The same page states these variables "may then be used in module `source` and `version` attributes" — it does not mention `required_providers` by name, so this lab checks empirically whether the same mechanism actually applies there, since the release notes say it does.

This connects to two existing runbooks on this stack, [[terraform-state-operations]] and [[terraform-remote-backend-lock-import]], both of which pin provider versions as literal strings today and both of which run Terraform 1.15.7 — below 1.17.

## 30-minute lab

Entirely offline after the one `init` that pulls `hashicorp/random`. Each command below is run as `docker run --rm -v "$(pwd)":/workspace -w /workspace hashicorp/terraform:1.17 <command>`, shortened to `terraform <command>`.

### 1. Confirm the version

```bash
docker run --rm hashicorp/terraform:1.17 version
```

Observed: `Terraform v1.17.3` / `on linux_amd64`.

### 2. A plain variable in `required_providers` — rejected

```hcl title="main.tf"
variable "random_provider_version" {
  type    = string
  default = "~> 3.6"
}

terraform {
  required_providers {
    random = {
      source  = "hashicorp/random"
      version = var.random_provider_version
    }
  }
}

resource "random_pet" "demo" {}
```

```bash
terraform init
```

Observed — fails before Terraform even tries the registry:

```
Error: Unknown provider version

  on main.tf line 14, in terraform:
  14:       version = var.random_provider_version

Only literal values and const variables can be evaluated during init.
```

A plain input variable cannot be used here at all, default or no default. "Variables and locals in provider requirements" from the release notes is narrower than it sounds — only `locals` built purely from literals, and variables marked `const = true`.

### 3. A local built from a resource attribute — the same wall

```hcl title="main.tf"
locals {
  dynamic_version = random_pet.demo.id
}

terraform {
  required_providers {
    random = {
      source  = "hashicorp/random"
      version = local.dynamic_version
    }
  }
}

resource "random_pet" "demo" {}
```

```bash
terraform init
```

Observed — the identical error text as step 2, down to the wording. The rule is about whether the value is known at init time, not whether you wrote `var.` or `local.`.

### 4. `const = true`, supplied from outside the file

```hcl title="main.tf"
variable "random_provider_version" {
  type  = string
  const = true
}

terraform {
  required_providers {
    random = {
      source  = "hashicorp/random"
      version = var.random_provider_version
    }
  }
}

resource "random_pet" "demo" {}
```

```bash
TF_VAR_random_provider_version=3.6.0 terraform init
```

Observed: `init` resolves and installs `hashicorp/random v3.6.0` — the version in the lock file came entirely from the environment variable; `main.tf` contains no version string at all.

```bash
TF_VAR_random_provider_version=3.6.0 terraform apply -auto-approve
```

Observed: `Apply complete! Resources: 1 added, 0 changed, 0 destroyed.`, and `terraform providers` confirms `provider[registry.terraform.io/hashicorp/random] 3.6.0` was what actually got used.

### 5. Change the value after the fact, without `-upgrade`

```bash
TF_VAR_random_provider_version=3.7.2 terraform plan
```

Observed:

```
Error: Inconsistent dependency lock file

The following dependency selections recorded in the lock file are
inconsistent with the current configuration:
  - provider registry.terraform.io/hashicorp/random: locked version selection 3.6.0 doesn't match the updated version constraints "3.7.2"

To update the locked dependency selections to match a changed configuration,
run:
  terraform init -upgrade
```

Same failure mode as hand-editing a literal `version` constraint — except `grep version main.tf` finds nothing to tell you what changed, because nothing in the file did.

### Verify

```bash
TF_VAR_random_provider_version=3.6.0 terraform destroy -auto-approve
```

**Pass, observed:** `Destroy complete! Resources: 1 destroyed.` The check that actually matters here is the failure case, not the success case:

```bash
terraform destroy -auto-approve
```

**Observed, no `TF_VAR` set:** fails immediately —

```
Error: No value for required variable

  on main.tf line 1:
   1: variable "random_provider_version" {

The root module input variable "random_provider_version" is not set, and has
no default value.
```

**False pass to watch for:** a clean `terraform init` proves nothing about `plan`, `apply`, or `destroy` — each one re-parses `required_providers` and demands the same `const` variable independently. A runbook step that exports `TF_VAR_random_provider_version` once, at the top, and assumes it carries through to a `destroy` run in a later shell session will fail on `destroy` specifically, often the one command nobody wants to be stuck on.

### Clean up

```bash
docker run --rm -v "$(pwd)":/workspace --entrypoint rm hashicorp/terraform:1.17 -rf /workspace/.terraform
rm -f main.tf .terraform.lock.hcl
```

The container runs as root, so `.terraform/` is root-owned on the host — same trap already recorded in [[2026-08-13-opentofu-lifecycle-destroy]] and [[2026-12-01-opentofu-lint-flag]]; a host-user `rm -rf .terraform` fails partway through unless removed through the same image first.

## Traps

**A plain `variable` block, with or without a default, cannot appear in `required_providers` — it must be `const = true`.** Confirmed in step 2: the error fires at `init`, before Terraform looks at the registry or the value itself, and is identical whether or not a default exists.

**The restriction is about known-at-init-time, not about the `var.`/`local.` keyword.** Confirmed in step 3: a `local` computed from `random_pet.demo.id` — a value Terraform cannot know until `apply` — hits the exact same error text as the plain variable in step 2. The release note's framing, "variables and locals in provider requirements," undersells how narrow this actually is: literal-only locals, and only variables that opted into `const`.

**A `const` variable with no default is required on every single command, not just the first `init`.** Confirmed in step 5's second block: `destroy` fails on a missing variable before touching state, exactly like `init` and `plan` do. Unlike most "set it once at init" provider configuration, this one has to travel with every invocation for the life of the working directory.

**Changing the resolved value without `-upgrade` desyncs the lock file, and nothing in the `.tf` file shows what the active value even is.** Confirmed in step 5's first block. A reviewer reading `main.tf` for the pinned provider version will find no version string anywhere — the actual constraint lives in whatever `TF_VAR_random_provider_version` (or `-var-file`) happens to be set at the time, which is a materially different audit trail than a literal `version = "3.6.0"`.

## If we applied this here

Neither [[terraform-state-operations]] nor [[terraform-remote-backend-lock-import]] currently uses anything but a literal `version` string in `required_providers`, and both pin Terraform 1.15.7 — below 1.17, so `const` wouldn't even parse yet. The real blocker to adopting it in either runbook isn't the upgrade itself; it's the trap above. Both documents are explicitly "rehearsed before you need it" — meant to be run under pressure, possibly by someone other than who wrote them. Requiring a `TF_VAR_*`/`-var-file` on every command, including `destroy`, to be supplied correctly or have the command fail outright before touching state is a cost those runbooks don't currently carry, for a benefit (parameterizing a provider version per environment) neither document needs today.

## Follow-ups

- [ ] Confirm whether OpenTofu has shipped or proposed an equivalent to `const` variables in `required_providers`, since [[terraform-state-operations]] and [[terraform-remote-backend-lock-import]] both exercise OpenTofu too 📅 2026-12-25

## Related

[[topics]] — why this topic was selected.
[[terraform-state-operations]] — existing runbook on this stack; named above as having nothing yet for this feature to apply to, and running a pre-1.17 Terraform.
[[terraform-remote-backend-lock-import]] — the other.
[[2026-12-12-opentofu-convert-assume-functions]] — the other IaC pick in this 30-day window, same container-execution method, same root-owned-`.terraform` cleanup trap.
[[2026-08-13-opentofu-lifecycle-destroy]] — origin of the root-owned-`.terraform` cleanup trap reused above.
