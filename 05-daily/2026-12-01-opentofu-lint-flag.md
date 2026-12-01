---
title: Topic of the day — OpenTofu 1.13's experimental `-lint` flag catches dead variables, but never fails the build
date: 2026-12-01
domain: daily
tags: [daily, iac]
stack: [opentofu, terraform, local-provider]
summary: Try OpenTofu 1.13's new `-lint` flag — four built-in rules for dead variables, dead locals, and `count`-as-boolean — entirely offline against the local provider. The warnings fire exactly as documented; the trap is that none of them ever change the exit code.
source: daily-topic
env: Docker 29.4.2 (containers only, no Kubernetes) · OpenTofu v1.13.2 run from its official container image (`ghcr.io/opentofu/opentofu:1.13.2`)
verified: 2026-12-01
---

## Why this topic

[[topics]] lists IaC in scope — "Terraform / OpenTofu, module design, state operations, drift." This repository already has two runbooks on this stack, [[terraform-state-operations]] and [[terraform-remote-backend-lock-import]], plus [[2026-08-13-opentofu-lifecycle-destroy]], the last daily-topic pick on OpenTofu — but that one covered the `destroy` and dynamic `prevent_destroy` lifecycle meta-arguments from OpenTofu 1.12, a different feature area, and it ran over three months ago, well outside the 30-day repeat window. IaC itself has not been a daily-topic subject in the last 30 days — the three most recent picks were [[2026-11-19-ingress-nginx-retirement-gateway-api-migration]], [[2026-11-20-argocd-3-6-server-side-diff-default]], and [[2026-11-21-prometheus-runtime-log-level-reload]], covering networking, GitOps, and observability.

**OpenTofu v1.13.0 shipped 2026-09-29** ([release blog](https://opentofu.org/blog/opentofu-1-13-0/)), and its headline new capability is the first built-in linter the project has shipped — before this, catching a dead variable or an unused local in a `.tf` file meant running the third-party `tflint`. The changelog ([v1.13.0 CHANGELOG](https://raw.githubusercontent.com/opentofu/opentofu/v1.13.0/CHANGELOG.md)) lists it under EXPERIMENTS: *"Basic linting support introduced. The linting support can be enabled by using the `-lint` flag on the supported commands."* A companion post, [A Vision for Built-in Linting](https://opentofu.org/blog/plans-for-linting/) (2026-09-03), names the first four rule IDs and says explicitly this is "early plumbing to gather feedback" — the rule set is deliberately small and the CLI-flag-only configuration is a placeholder for a future config-file approach.

This is a genuinely new angle on a tool already in this repository, not a new stack: it touches the same `.tf` files [[terraform-state-operations]] and [[terraform-remote-backend-lock-import]] already walk through, and it is a static check that runs before `apply`, which fits directly into "catch it before it bites" territory that matches this repository's whole premise.

## 30-minute lab

No cloud account or provider plugin needed — everything below uses `hashicorp/local`, which only touches the filesystem. Each command is run as `docker run --rm -v "$(pwd)":/workspace -w /workspace ghcr.io/opentofu/opentofu:1.13.2 <command>`, shortened to `tofu <command>` below.

### 1. Confirm the version

```bash
docker run --rm ghcr.io/opentofu/opentofu:1.13.2 version
```

Observed: `OpenTofu v1.13.2` / `on linux_amd64`.

### 2. A config that trips all four built-in rules

```bash
mkdir tofu-lint-demo && cd tofu-lint-demo
```

```hcl title="main.tf"
variable "greeting" {
  default = "hello"
}

variable "enable_widget" {
  type    = bool
  default = true
}

variable "unused_input" {
  type    = string
  default = "never referenced anywhere"
}

locals {
  unused_message = "this local is never referenced"
}

resource "local_file" "widget" {
  count    = var.enable_widget ? 1 : 0
  filename = "${path.module}/widget.txt"
  content  = var.greeting
}
```

```hcl title="versions.tf"
terraform {
  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "2.5.2"
    }
  }
}
```

```bash
tofu init
tofu validate -lint=all
```

Observed — `init` installed `hashicorp/local v2.5.2` and `validate -lint=all` printed four warnings, one per rule, each naming the exact rule ID:

```
Warning: Variable with no type (core:no-type-variable)
  on main.tf line 1: variable "greeting" {
Variable "greeting" has no type specified.

Warning: Input variable not used (core:unused-variable)
  on main.tf line 10: variable "unused_input" {
Found no usage of the variable "unused_input".

Warning: Local value not used (core:unused-local)
  on main.tf line 16, in locals: unused_message = "this local is never referenced"
Found no usage of the local value "unused_message".

Warning: Could use enabled instead of count (core:count-instead-enabled)
  on main.tf line 20, in resource "local_file" "widget": count = var.enable_widget ? 1 : 0
"local_file.widget" uses "count" to choose between zero or one instances
using a boolean expression. Consider using "enabled" in a "lifecycle" block instead.

Warning: Experimental linting enabled
The linting functionality is under active development and may change or
break in future releases.
```

`Success! The configuration is valid, but there were some validation warnings as shown above.`

### 3. Confirm it is opt-in, and that you can select individual rules

```bash
tofu validate                                              # same broken config, no -lint
tofu validate -lint=core:unused-variable,core:unused-local # only two rule IDs named
```

Observed: plain `tofu validate` on the identical broken config printed only `Success! The configuration is valid.` — none of the four warnings appear unless `-lint` is passed. The comma-separated rule-ID form fired exactly the two named rules (`core:unused-variable`, `core:unused-local`) plus the standing "Experimental linting enabled" notice, and nothing else.

### 4. Fix the config and watch the warnings disappear

```hcl title="main.tf"
variable "greeting" {
  type    = string
  default = "hello"
}

variable "enable_widget" {
  type    = bool
  default = true
}

locals {
  message = "used now: ${var.greeting}"
}

resource "local_file" "widget" {
  filename = "${path.module}/widget.txt"
  content  = local.message

  lifecycle {
    enabled = var.enable_widget
  }
}
```

```bash
tofu plan -lint=all -input=false
```

Observed: only the standing `Warning: Experimental linting enabled` notice remained — none of the four rule warnings fired — and the plan itself was unaffected: `Plan: 1 to add, 0 to change, 0 to destroy`, same `local_file.widget` resource as before, now built from `lifecycle { enabled = ... }` instead of `count`.

### Verify

```bash
docker run --rm -v "$(pwd)":/workspace -w /workspace ghcr.io/opentofu/opentofu:1.13.2 validate -lint=all >/tmp/lint-out.txt 2>&1; echo "exit=$?"
```

**Pass, observed:** on the broken config (step 2), this printed four rule warnings plus the experimental notice, and still exited `0`. Re-run against the fixed config (step 4): zero rule warnings, exit still `0`. **The exit code does not change between four warnings and zero warnings — that is the actual thing being verified here, not a side note.** A step that checks `$?` after `tofu validate -lint=all` or `tofu plan -lint=all` will read "0" in both cases; it tells you nothing about whether a rule fired. The only way to gate on this today is to parse stdout for the literal string `Warning:` (and then subtract one, since "Experimental linting enabled" is always present whenever `-lint` is passed at all, even against a config with nothing else to flag) — confirmed in step 4, where that banner alone remained on an otherwise clean file.

### Clean up

```bash
cd ..
docker run --rm -v "$(pwd)":/workspace --entrypoint rm ghcr.io/opentofu/opentofu:1.13.2 -rf /workspace/tofu-lint-demo/.terraform
rm -rf tofu-lint-demo
```

The `.terraform/` subtree is written by the container's root user, same as observed in [[2026-08-13-opentofu-lifecycle-destroy]] — a host-user `rm -rf` fails partway through with `Permission denied` unless that subtree is removed through the same container image first.

## Traps

**A lint warning never changes the exit code, on any command.** Confirmed in the Verify step above: `tofu validate -lint=all` exited `0` whether it printed four warnings or zero. The same held for `tofu plan -lint=all`. There is no `-lint-strict` or equivalent today — a CI step cannot currently fail a build on a lint finding by checking `$?`; it has to grep stdout, and that parsing code does not exist in this repository yet.

**The "Experimental linting enabled" warning is not a sign something is wrong.** It is printed every single time `-lint` is passed, independent of whether any rule actually fired — confirmed in step 4, where it was the only warning left on an otherwise clean config. Someone fixing every flagged line and still seeing a `Warning:` block afterward may reasonably assume they missed one; they didn't — this banner is permanent while the feature stays experimental.

**`-lint` has no config-file form yet — it is CLI-flag-only, and per-invocation.** Confirmed by omission in step 3: running plain `tofu validate` against the same unmodified, rule-violating config produced zero warnings. Nothing in the working directory remembers that linting was wanted; every `validate`, `plan`, or `apply` invocation that should be linted needs `-lint=all` (or an explicit rule list) typed again. The official docs name this as a known, temporary limitation, not an oversight.

**`core:count-instead-enabled` only fires for the specific `cond ? 1 : 0` boolean-count idiom.** It did not fire in step 2's original config for anything else `count`-shaped — this repository's own [[terraform-state-operations]] and [[terraform-remote-backend-lock-import]] use neither `count` nor unused variables/locals in their example blocks, so running `-lint=all` against either file today would print only the standing experimental-notice warning and nothing else. Not a bug — just a narrower rule than "flags any use of count" might suggest from the name.

## If we applied this here

Neither [[terraform-state-operations]] nor [[terraform-remote-backend-lock-import]] has a dead variable, a dead local, or a boolean `count` in its current example blocks, so running `-lint=all` against them today would add nothing beyond the always-present experimental notice — there is nothing here yet for this feature to catch. The real blocker to adopting it is organizational, not technical: no workflow in `.github/workflows/` runs `tofu` at all (confirmed — `claude-ondemand.yml`, `pages.yml`, and `scheduled.yml` are the only files there, and none mention `tofu` or `terraform`), so there is no existing CI step to add `-lint=all` to, and because the exit code never reflects a finding, any future step built around it would have to be a stdout-grep from day one rather than a flag added to an existing gate.

## Follow-ups

- [ ] Re-run `tofu validate -lint=all` against [[terraform-state-operations]]'s actual example config once that document's `lifecycle` block gains a second resource, to confirm `core:count-instead-enabled` still doesn't false-positive on a real multi-resource module 📅 2026-12-15

## Related

[[topics]] — why this topic was selected.
[[2026-08-13-opentofu-lifecycle-destroy]] — the only other OpenTofu daily-topic pick, same container-image execution method, same root-owned-`.terraform/` cleanup trap.
[[terraform-state-operations]] — one of two existing runbooks on this stack; named above as having nothing for this lint feature to currently catch.
[[terraform-remote-backend-lock-import]] — the other.
