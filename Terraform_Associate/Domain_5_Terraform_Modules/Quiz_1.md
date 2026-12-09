# Domain 5 — Quiz 1: Terraform Modules

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 10 scenario questions · answers hidden · full distractor analysis

---

### Question 1: Pinning a module from an internal Git server (Objective 5d)

A platform team hosts its baseline module at `https://gitlab.acme.internal/platform/terraform-aws-baseline.git` and tags releases `v1.4.0` and `v1.5.0`. An application team writes:

```hcl
module "baseline" {
  source  = "git::https://gitlab.acme.internal/platform/terraform-aws-baseline.git"
  version = "1.4.0"
}
```

`terraform init` fails with `Invalid registry module source address` and a note that the `version` argument "applies only to registry modules." The team must stay on release 1.4.0 until it has tested 1.5.0.

**Which change installs exactly release 1.4.0?**

- **A.** Change the argument to `version = "~> 1.4.0"`, because Git sources accept constraints even though they reject exact versions
- **B.** Remove `version` and omit a Git ref, relying on the latest checkout to match release 1.4.0
- **C.** Remove `version` and append `?ref=v1.4.0` to the `source` URL, so Terraform checks out that tag
- **D.** Remove `version` and commit `.terraform.lock.hcl`, which records the Git commit that `init` cloned

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Why does the error talk about *registry* modules? The `version` argument works through the module registry protocol: the registry lists available versions and Terraform picks one that matches. A Git source has no version list; Terraform simply clones the repository. You select a revision with the `ref` query parameter in the URL, which accepts a tag, a branch, or a commit SHA: `git::https://gitlab.acme.internal/platform/terraform-aws-baseline.git?ref=v1.4.0`. Tags can be moved, so pin a full commit SHA when you need strict immutability.

#### Distractor Analysis
- **Why A is incorrect**: Any `version` argument, exact or constraint, is rejected for non-registry sources.
- **Why B is incorrect**: Without a ref, Terraform checks out the default branch. Its tip can move independently of the v1.4.0 tag.
- **Why D is incorrect**: The dependency lock file records provider versions and checksums only. It never records module versions or Git commits.
</details>

---

### Question 2: Moving to the private registry (Objective 5a)

A company copies the community VPC module into its own repository, `terraform-aws-vpc`, and publishes it to the HCP Terraform private registry of the organization `acme-platform`. Consumers currently use the public module `terraform-aws-modules/vpc/aws`. They must switch to the private module at any 2.x release from 2.1 onward. CI runners authenticate with the `TF_TOKEN_app_terraform_io` environment variable.

**Which `module` block consumes the private module correctly?**

- **A.** `source = "app.terraform.io/acme-platform/vpc/aws"` with `version = "~> 2.1"`
- **B.** `source = "acme-platform/vpc/aws"` with `version = "~> 2.1"`, as the token selects the private registry
- **C.** `source = "git::https://app.terraform.io/acme-platform/terraform-aws-vpc?ref=v2.1.0"`
- **D.** `source = "app.terraform.io/acme-platform/terraform-aws-vpc"` with `version = "~> 2.1"`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What does a registry address look like? `<HOSTNAME>/<NAMESPACE>/<NAME>/<PROVIDER>`. For the public registry the hostname is omitted, which means `registry.terraform.io`. For HCP Terraform's private registry the hostname is `app.terraform.io`, the namespace is the organization name, and the name and provider come from the repository name `terraform-<PROVIDER>-<NAME>`. Registry modules, public or private, support the `version` argument, so `~> 2.1` (that is, `>= 2.1.0, < 3.0.0`) works as usual. The token for that hostname comes from `terraform login` or a `TF_TOKEN_<host>` variable.

#### Distractor Analysis
- **Why B is incorrect**: Without a hostname, Terraform queries the public registry for namespace `acme-platform`. A token only authenticates requests; it never changes which host an address points to.
- **Why C is incorrect**: The private registry serves modules through the registry protocol, not as a Git remote. Consumers use the registry address.
- **Why D is incorrect**: That is the repository name, not the registry address. The address needs separate `<NAME>/<PROVIDER>` parts (`vpc/aws`).
</details>

---

### Question 3: A module in a repository subdirectory (Objective 5a)

The repository `github.com/acme/infra-modules` holds several modules, including one in `modules/eks`. The team needs the EKS module exactly as it was at the Git tag `v3.2.0`.

**Which `source` argument retrieves it?**

- **A.** `"git::https://github.com/acme/infra-modules.git?ref=v3.2.0//modules/eks"`
- **B.** `"git::https://github.com/acme/infra-modules.git//modules/eks"`, plus `version = "3.2.0"`
- **C.** `"acme/infra-modules/eks"`, plus `version = "3.2.0"` so the registry resolves the repo
- **D.** `"git::https://github.com/acme/infra-modules.git//modules/eks?ref=v3.2.0"`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
How does Terraform separate "which repository" from "which folder"? The double slash `//` marks the subdirectory inside the downloaded package, and query arguments such as `?ref=` come after it. Terraform clones the repository at tag `v3.2.0`, then uses `modules/eks` as the module root. The same `//` syntax works for registry, HTTP, and S3 sources.

#### Distractor Analysis
- **Why A is incorrect**: The subdirectory must come before the query arguments. Here `//modules/eks` becomes part of the `ref` value, so the checkout fails.
- **Why B is incorrect**: `version` applies only to registry sources. Git sources select a revision with `?ref=`.
- **Why C is incorrect**: That is a public registry address, and nothing named `acme/infra-modules/eks` was published there. The registry does not discover GitHub repositories on its own.
</details>

---

### Question 4: A default that hides a missing input (Objective 5b)

The production root module contains:

```hcl
variable "environment" {
  type    = string
  default = "prod"
}

module "compute" {
  source        = "./modules/compute"
  instance_type = "m7i.large"
}
```

The child module declares `variable "environment"` with `default = "dev"` and `variable "instance_type"` with no default. It tags every resource with `Environment = var.environment`. After an apply in the production account, every instance is tagged `Environment = dev`.

**Which statement explains the tag?**

- **A.** Children read a root variable of the same name, so `TF_VAR_environment=dev` in CI must have overridden `"prod"`
- **B.** The child's `var.environment` is its own variable; the module block never sets it, so the child's default applies
- **C.** A child's default always wins over a value from its caller, so passing `environment` would not change the tag
- **D.** Terraform merges same-named variables across modules and keeps the lexically first value, which is `"dev"`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Can a child module see its caller's variables? No. Every module has its own namespace. The child's `var.environment` is set only by an explicit `environment` argument in the calling `module` block; nothing else reaches it. Because the block doesn't pass it, the child falls back to its own default, `"dev"`. The fix is `environment = var.environment` in the module block. Better still, remove the child's default so that a missing input fails loudly instead of silently mislabelling production.

#### Distractor Analysis
- **Why A is incorrect**: `TF_VAR_` variables set root-module variables only, and the root value here is `"prod"`. Neither value reaches the child automatically.
- **Why C is incorrect**: A value passed by the caller always overrides the child's default. The default applies only when no value is passed.
- **Why D is incorrect**: Terraform never merges variables across modules. Same-named variables in different modules are unrelated.
</details>

---

### Question 5: Feeding a secret to a child module (Objective 5b)

A pipeline exports `TF_VAR_db_password` from the company's secret store before it runs Terraform. The child module `./modules/database` declares:

```hcl
variable "db_password" {
  type      = string
  sensitive = true
}
```

The root module declares no `db_password` variable, and its `module "database"` block doesn't set the input. `terraform plan` fails with `Missing required argument: The argument "db_password" is required, but no definition was found.` The secret must not be written to any file in the repository.

**Which change lets the pipeline supply the secret?**

- **A.** Rename the environment variable to `TF_VAR_database_db_password`, so Terraform routes it to that module's input
- **B.** Add `db_password = var.db_password` to the `module "database"` block and change nothing else in the root module
- **C.** Declare a sensitive `variable "db_password"` in the root and pass `db_password = var.db_password` to the module
- **D.** Run `terraform plan -var='module.database.db_password=changeme'`, so the CLI sets the child module's input directly

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Which variables do `TF_VAR_`, `-var`, and `.tfvars` files set? Only root-module variables. A child's inputs come exclusively from the arguments in its `module` block. So the root needs its own `variable "db_password"` (mark it `sensitive = true`), which `TF_VAR_db_password` fills, and the module block passes it down. No file in the repository ever contains the value. Remember that the value is still stored in state unless the child sends it to a write-only argument.

#### Distractor Analysis
- **Why A is incorrect**: Terraform has no naming convention that routes environment variables to child modules.
- **Why B is incorrect**: `var.db_password` then refers to an undeclared root variable, so Terraform reports `Reference to undeclared input variable`.
- **Why D is incorrect**: `-var` accepts root variable names only, so a module path is rejected. It would also put the secret in shell history and CI logs.
</details>

---

### Question 6: Collecting outputs from module instances (Objective 5c)

```hcl
module "bucket" {
  source   = "./modules/s3-bucket"
  for_each = toset(["logs", "assets", "backups"])
  name     = "acme-${each.key}-prod"
}
```

The child module declares `output "arn"`. A deployment tool expects a root output of type `map(string)` keyed by service name. Each value must be that service’s bucket ARN.

**Which `value` expression produces that map?**

- **A.** `tomap({ for k, m in module.bucket : k => m.arn })`
- **B.** `tomap({ for k, m in module.bucket : m.arn => k })`
- **C.** `tomap({ for k, m in module.bucket : k => m })`
- **D.** `tomap({ for k in module.bucket : k => module.bucket[k].arn })`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What is `module.bucket` when the block uses `for_each`? A map of module instances keyed by the `for_each` keys: `module.bucket["logs"]` is one instance, and `.arn` reads its output. A two-symbol `for` expression gives the service key and the instance object. The expression builds an object keyed by service, and `tomap` converts its string attributes to the requested map type.

#### Distractor Analysis
- **Why B is incorrect**: The resulting map is keyed by ARN. A lookup by service name would fail.
- **Why C is incorrect**: Each map value would be the full module output object. The caller expects its ARN string.
- **Why D is incorrect**: With a single symbol, a `for` over a map binds each value (the module instance object), not the key. `module.bucket[k]` then tries to index the map with an object and fails.
</details>

---

### Question 7: Calling a legacy child module once (Objective 5c)

A legacy child module configures its own AWS provider with a region. Its code cannot change this quarter. A new root configuration calls it once with `count = 1`. Nothing has yet been deployed. Validation reports `Module is incompatible with count, for_each, and depends_on`.

**Which change lets this root deploy exactly one instance of the existing module?**

- **A.** Replace the count argument with a for_each argument over a one-element set
- **B.** Keep count and explicitly map the root provider to the child’s default provider
- **C.** Keep count and omit the instance index when referring to module outputs
- **D.** Remove count from the module call and use the unindexed module address

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Which feature triggers the diagnostic? A child module containing its own configured provider cannot be used in a call with count, even when the count is one. A plain module call creates one instance, and its outputs use the unindexed address.

#### Distractor Analysis
- **Why A is incorrect**: A one-element collection still uses for_each, which has the same restriction.
- **Why B is incorrect**: A caller mapping does not remove the provider configuration declared inside the legacy module.
- **Why C is incorrect**: An output expression cannot change whether the module call passes validation.
</details>

---

### Question 8: Two machines, two module releases (Objective 5d)

A root module contains:

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.1"
}
```

Months ago a developer ran `terraform init` and got release 5.1.2. The registry now offers 5.1.2, 5.8.0, and 6.0.0. The team commits `.terraform.lock.hcl` and expects every machine to use the developer's module release. A brand-new CI runner runs `terraform init` without `-upgrade`.

**Which release does the CI runner install, and what makes the selection repeatable?**

- **A.** 5.1.2, because `.terraform.lock.hcl` records the module release that was selected on the developer's laptop
- **B.** 5.8.0, because the lock file records only providers; an exact `version = "5.1.2"` makes the choice repeatable
- **C.** 6.0.0, because without `-upgrade` Terraform ignores module constraints and takes the newest available release
- **D.** 5.1.2, because a fresh `terraform init` always chooses the oldest release that satisfies the version constraint

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What does `.terraform.lock.hcl` actually lock? Provider versions and checksums only. For modules, a machine with nothing installed selects the newest release that satisfies the constraint. `~> 5.1` means `>= 5.1.0, < 6.0.0`, so the runner gets 5.8.0 while the laptop still has 5.1.2 in `.terraform/modules`. The two machines now plan with different module code. Pin an exact version when every run must use the same release, and upgrade deliberately by changing the pin.

#### Distractor Analysis
- **Why A is incorrect**: Module selections are never written to the lock file.
- **Why C is incorrect**: The constraint is always honoured, and 6.0.0 is outside `~> 5.1`.
- **Why D is incorrect**: Terraform picks the newest matching release, not the oldest.
</details>

---

### Question 9: What needs `terraform init`? (Objective 5c)

An initialized root module calls the local module `./modules/network` and the registry module `terraform-aws-modules/eks/aws` with `version = "~> 20.8"` (20.8.4 is installed). An engineer makes several separate changes.

**Which TWO changes make the next `terraform plan` fail until `terraform init` (or `terraform get`) runs? (Select TWO)**

- **A.** Adding an `aws_nat_gateway` resource to `./modules/network/main.tf`
- **B.** Adding a second module block, `module "network_dr"`, that also uses `./modules/network`
- **C.** Changing the value passed to the EKS module's `cluster_version` input
- **D.** Changing the EKS module's constraint to `~> 21.0`, which no installed release satisfies
- **E.** Adding an output to `./modules/network/outputs.tf` and referencing it in the root

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: B, D**

#### Explanation
What does `init` record about modules? A manifest of every module call (`.terraform/modules/modules.json`): its key, source, directory, and registry version when applicable. A new module call, even one that points at an existing local directory, has no manifest entry, so plan fails with `Module not installed`. A version constraint that the installed release no longer satisfies fails with an error saying the module's version requirements have changed. In both cases `terraform init` fixes the manifest. Edits *inside* a local module's files are read directly from disk on every run.

#### Distractor Analysis
- **Why A is incorrect**: Local module sources are read in place, so new resources are picked up immediately.
- **Why C is incorrect**: Input values are evaluated during plan; nothing has to be installed.
- **Why E is incorrect**: New outputs in a local module are read from disk like any other edit.
</details>

---

### Question 10: Computing a default from another module input (Objective 5b)

A storage module has a required string input named `service`. An optional string input named `prefix` defaults to `null`. For each call, the effective prefix must be the caller’s explicit value when supplied and the service name when omitted. An explicit empty string is meaningful.

**Which expression and location implement that interface?**

- **A.** In the prefix variable, set `default = var.service`
- **B.** In module resources, always use `var.service` and let callers override it through the prefix input
- **C.** In the child module, set a local to `var.prefix == null ? var.service : var.prefix` and use it in resources
- **D.** In the child module, set a local to `coalesce(var.prefix, var.service)` and use it in resources

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Which value signals omission? The variable’s literal null default does. Testing for null inside a local lets the module use another input as its fallback while preserving an explicit empty string.

#### Distractor Analysis
- **Why A is incorrect**: Input defaults must be literal values, so they cannot reference the service variable.
- **Why B is incorrect**: Reading only the service variable leaves an explicit prefix unused.
- **Why D is incorrect**: For string arguments, coalesce also skips an empty string. This would discard a valid caller choice.
</details>

---
