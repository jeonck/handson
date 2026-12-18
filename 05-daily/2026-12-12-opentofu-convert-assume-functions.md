---
title: Topic of the day — OpenTofu 1.13's `convert()` only looks like a plan-time type check
date: 2026-12-12
domain: daily
tags: [daily, iac]
stack: [opentofu, terraform, random-provider]
summary: OpenTofu 1.13's new `convert()` function recovers a value's known structure at plan time even while its contents stay unknown — but when the assumed type turns out to be wrong, the mismatch isn't caught until apply, after the dependent resource is already created.
source: daily-topic
env: Docker 29.4.2 (containers only, no Kubernetes) · OpenTofu v1.13.11 run from its official container image (`ghcr.io/opentofu/opentofu:1.13.11`) · hashicorp/random v3.7.2
verified: 2026-12-12
duration: 25–30 min
risk: low
---

## Why this topic

[[topics]] lists IaC in scope — "Terraform / OpenTofu, module design, state operations, drift." IaC has had one daily-topic pick in the last 30 days, [[2026-12-01-opentofu-lint-flag]] (the experimental `-lint` flag), which itself noted that the previous OpenTofu pick, [[2026-08-13-opentofu-lifecycle-destroy]], covered a different feature area (lifecycle meta-arguments) over three months earlier. This pick is a third, still-different angle on the same OpenTofu 1.13 release: new built-in functions, not a flag or a lifecycle block.

**OpenTofu v1.13.0 shipped 2026-09-29** ([release blog](https://opentofu.org/blog/opentofu-1-13-0/)), and alongside the lint flag already covered, it introduced a general-purpose `convert()` function and an `assume...` family of functions, implementing RFC #4440 and closing issue #2630 ([PR #4449](https://github.com/opentofu/opentofu/pull/4449), merged 2026-08-13 for the 1.13.0 milestone). The release blog's own framing is a good summary of the split: *"`convert` allows you to hint to OpenTofu what type of result is expected, in situations where that's not predictable[...] The `assume...` family of functions allow you to give hints about the value itself."* Both are documented at [the `convert` function page](https://opentofu.org/docs/v1.13/language/functions/convert/) and [the assume family page](https://opentofu.org/docs/main/language/functions/assume_family/).

This connects to the two existing runbooks on this stack, [[terraform-state-operations]] and [[terraform-remote-backend-lock-import]], and to [[2026-08-13-opentofu-lifecycle-destroy]]: all three already deal with values that OpenTofu cannot fully resolve until apply. `convert()` is pitched as a way to make planning smarter about exactly that situation — this lab checks whether it actually behaves like a plan-time guarantee, because the docs don't say either way.

## 30-minute lab

Entirely offline, using `hashicorp/random` only (no network calls at apply, only at `init` to download the provider plugin). Each command is run as `docker run --rm -v "$(pwd)":/lab -w /lab ghcr.io/opentofu/opentofu:1.13.11 <command>`, shortened to `tofu <command>` below.

### 1. Confirm the version

```bash
docker run --rm ghcr.io/opentofu/opentofu:1.13.11 version
```

Observed: `OpenTofu v1.13.11` / `on linux_amd64`.

### 2. A config where one value is only known after apply

```bash
mkdir tofu-convert-demo && cd tofu-convert-demo
```

```hcl title="main.tf"
terraform {
  required_providers {
    random = {
      source  = "hashicorp/random"
      version = "3.7.2"
    }
  }
}

resource "random_id" "seed" {
  byte_length = 2
}

locals {
  # random_id.seed.hex is unknown until apply, so the whole JSON string
  # produced here is unknown too — not just the "id" field inside it.
  raw_json = jsonencode({
    id    = random_id.seed.hex
    count = 2
  })

  decoded = jsondecode(local.raw_json)

  typed = convert(local.decoded, object({
    id    = string
    count = number
  }))
}

output "keys_without_convert" {
  value = keys(local.decoded)
}

output "keys_with_convert" {
  value = keys(local.typed)
}
```

```bash
tofu init
tofu plan
```

Observed — on a fresh working directory with no prior state, `init` installed `hashicorp/random v3.7.2`, and `plan` printed:

```
Changes to Outputs:
  + keys_with_convert    = [
      + "count",
      + "id",
    ]
  + keys_without_convert = (known after apply)
```

`keys()` needs only the *type* of its argument (the set of attribute names), not its values. `jsondecode()` of an unknown string collapses to a fully opaque unknown — OpenTofu cannot tell you its keys even though "id" and "count" are literal strings right there in the `jsonencode()` call three lines above. `convert()` restores the type (and therefore the keys) at plan time, while `id` and `count`'s actual values stay unknown until apply, same as before.

```bash
tofu apply -auto-approve
```

Observed: both outputs converge to the identical value, `["count", "id"]`, once applied — `convert()` changes what is knowable **when**, not the final result.

### 3. Break the assumed type, and watch when it's actually caught

```hcl title="main.tf"
  raw_json = jsonencode({
    id    = random_id.seed.hex
    count = "two"   # <- was 2; now the wrong type for the convert() below
  })
```

```bash
rm -f terraform.tfstate terraform.tfstate.backup   # drop state only, so hex is unknown again — leave .terraform/ alone, see Clean up
tofu plan
```

Observed: `plan` **succeeded** — same `keys_with_convert`/`keys_without_convert` output as step 2, no error. `convert()`'s type assertion against an unknown value is not checked at plan time; it is deferred along with the value itself.

```bash
tofu apply -auto-approve
```

Observed: `random_id.seed` was created successfully, and only then did apply fail:

```
Error: Invalid function argument

  on main.tf line 22, in locals:
  22:   typed = convert(local.decoded, object({
  23:     id    = string
  24:     count = number
  25:   }))
    ├────────────────
    │ while calling convert(value, type)
    │ local.decoded is object with 2 attributes

Invalid value for "value" parameter: a number is required.
```

`tofu state list` afterward still shows `random_id.seed` — the resource exists and was never rolled back. `convert()` looked like a plan-time safety net; it is actually an apply-time one, and only once an input stops being unknown.

### Verify

```bash
tofu state list
```

**Pass, observed:** `random_id.seed` — present, despite the apply above ending in an error. This is the check with a realistic failure: someone expecting `convert()`'s type mismatch to block the apply *before* anything is touched would instead find a real resource already created and a state file that now needs reconciling, not reverting.

### Clean up

```bash
# main.tf must be fixed (or the broken `typed` local removed) before destroy will even run —
# destroy evaluates the same locals/outputs and fails identically on the broken convert() call.
```

```hcl title="main.tf"
terraform {
  required_providers {
    random = {
      source  = "hashicorp/random"
      version = "3.7.2"
    }
  }
}

resource "random_id" "seed" {
  byte_length = 2
}
```

```bash
tofu destroy -auto-approve
cd ..
docker run --rm -v "$(pwd)":/lab --entrypoint rm ghcr.io/opentofu/opentofu:1.13.11 -rf /lab/tofu-convert-demo/.terraform
rm -rf tofu-convert-demo
```

Observed: `destroy` only completed once `main.tf` no longer contained the broken `convert()` call — see the third trap below. The `.terraform/` subtree is root-owned by the container, same trap as [[2026-08-13-opentofu-lifecycle-destroy]] and [[2026-12-01-opentofu-lint-flag]]; a host-user `rm -rf` on it fails partway through unless removed through the same image first.

## Traps

**`convert()`'s type constraint is not enforced at plan time against an unknown value — only once the value becomes known.** Confirmed in step 3: the exact same broken config planned cleanly twice (fresh state, broken `count`) and only failed during `apply`, after `random_id.seed` already existed in state. A reviewer reading a clean `tofu plan` as proof the `convert()` call is sound is reading a check that cannot fail here — the mismatch is still waiting, one apply away.

**A failed `convert()` on an output doesn't roll back resources it didn't touch.** `random_id.seed` was created and stayed created when the subsequent output evaluation errored — confirmed by `tofu state list` after the failed apply in step 3. OpenTofu applies resources and evaluates output expressions as separate steps; a broken local used only by an output can fail the command after real infrastructure changes already landed.

**Once `convert()`'s assertion is wrong, `destroy` is blocked by the same error as `plan` and `apply` — including `destroy -target`.** Tried against the resource directly (`tofu destroy -target=random_id.seed`) in the same broken state: identical `Invalid function argument` error, because OpenTofu still evaluates every local and output in the configuration regardless of what's targeted. The only way out observed here was editing the `.tf` file to remove or fix the broken expression before any `tofu` command would complete — `-target` does not provide an escape hatch from a broken `locals` block.

**`jsonencode()`/`jsondecode()` of a partly-unknown object loses the whole structure, not just the unknown field.** Confirmed in step 2: `count = 2` is a literal, known value, sitting next to the unknown `id = random_id.seed.hex` — yet `keys(local.decoded)` came back `(known after apply)` for the *entire* object, including the key belonging to the already-known field. The round trip through a JSON string collapses everything to one opaque unknown; nothing about the surrounding literal survives it.

## If we applied this here

Neither [[terraform-state-operations]] nor [[terraform-remote-backend-lock-import]] currently calls `jsonencode()`/`jsondecode()` on a value derived from a resource attribute, so there's nothing in either document today that `convert()` or the assume family would change. The real blocker to reaching for `convert()` in a real module here is the trap above: it would need to ship with an explicit note that it is a documentation aid for module consumers, not a `plan`-time gate, since this repository's existing runbooks lean on `tofu plan` as the point where a mistake gets caught before anything changes — and this function, by design, is not that for unknown inputs.

## Follow-ups

- [ ] Check whether `assumenotnull()` or `assumeequal()` (the other half of this release, not exercised above) behave the same way — deferred to apply — when given a genuinely unknown value, or whether they differ from `convert()` 📅 2026-12-19

## Related

[[topics]] — why this topic was selected.
[[2026-08-13-opentofu-lifecycle-destroy]] — the only other OpenTofu daily-topic pick before the lint flag, same container-image execution method, same root-owned-`.terraform/` cleanup trap.
[[2026-12-01-opentofu-lint-flag]] — the other OpenTofu 1.13 feature covered this cycle, same version, same execution method.
[[terraform-state-operations]] — existing runbook on this stack; named above as having nothing yet for this feature to apply to.
[[terraform-remote-backend-lock-import]] — the other.
