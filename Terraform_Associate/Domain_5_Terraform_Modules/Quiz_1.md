# Domain 5 — Quiz 1: Terraform Modules

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 10 exam-style questions (6 multiple choice · 2 multiple answer · 2 true/false) · about 1 minute each · answers hidden · full distractor analysis

---

### Question 1 (Objective 5d)

A module lives in a Git repository whose releases are tagged `v1.4.0` and `v1.5.0`. A team must stay on release 1.4.0 until it has tested 1.5.0.

**Which TWO statements are true? (Select TWO)**

- **A.** The `version` argument accepts a constraint such as `~> 1.4.0` for Git sources
- **B.** Appending `?ref=v1.4.0` to the `source` URL checks out that tag
- **C.** `.terraform.lock.hcl` records the Git commit that `terraform init` cloned
- **D.** Pinning `?ref=` to a full commit SHA protects against a tag being moved
- **E.** Without a `ref`, Terraform checks out the highest semantic-version tag

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: B, D**

#### Explanation
Who resolves a `version` argument? The module registry protocol, which lists the available versions so Terraform can pick a match. A Git source has no version list, and Terraform simply clones the repository. You select a revision with the `ref` query parameter, which accepts a tag, a branch, or a commit SHA, for example `git::https://gitlab.acme.internal/platform/terraform-aws-baseline.git?ref=v1.4.0`. Tags can be moved, so pin a full commit SHA when you need strict immutability.

#### Distractor Analysis
- **Why A is incorrect**: Any `version` argument, exact or a constraint, is rejected for non-registry sources with an error saying it applies only to registry modules.
- **Why C is incorrect**: The dependency lock file records providers only. It never records module versions or Git commits.
- **Why E is incorrect**: Without a `ref`, Terraform checks out the repository's default branch, whose tip can move at any time.
</details>

---

### Question 2 (Objective 5a)

A company publishes its repository `terraform-aws-vpc` to the HCP Terraform private registry of the organization `acme-platform`.

**Which `module` arguments consume any 2.x release from 2.1 onward?**

- **A.** `source = "acme-platform/vpc/aws"` and `version = "~> 2.1"`
- **B.** `source = "app.terraform.io/acme-platform/terraform-aws-vpc"` and `version = "~> 2.1"`
- **C.** `source = "app.terraform.io/acme-platform/vpc/aws"` and `version = "~> 2.1"`
- **D.** `source = "git::https://app.terraform.io/acme-platform/terraform-aws-vpc?ref=v2.1.0"`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
What does a registry address look like? `<HOSTNAME>/<NAMESPACE>/<NAME>/<PROVIDER>`. For the public registry, the hostname is omitted. For HCP Terraform's private registry, the hostname is `app.terraform.io` and the namespace is the organization name. The name and provider come from the repository name `terraform-<PROVIDER>-<NAME>`. Registry modules, public or private, support `version`, and `~> 2.1` means `>= 2.1.0, < 3.0.0`. Credentials for the hostname come from `terraform login` or a `TF_TOKEN_app_terraform_io` variable.

#### Distractor Analysis
- **Why A is incorrect**: Without a hostname, Terraform queries the public registry for the namespace `acme-platform`. Credentials never change which host an address points to.
- **Why B is incorrect**: That is the repository name, not the registry address. The address needs separate `<NAME>/<PROVIDER>` parts (`vpc/aws`).
- **Why D is incorrect**: The private registry serves modules through the registry protocol, not as a Git remote.
</details>

---

### Question 3 (Objective 5a)

The repository `github.com/acme/infra-modules` contains a module in its `modules/eks` directory.

**Which `source` retrieves that module at the Git tag `v3.2.0`?**

- **A.** `"git::https://github.com/acme/infra-modules.git//modules/eks?ref=v3.2.0"`
- **B.** `"git::https://github.com/acme/infra-modules.git?ref=v3.2.0//modules/eks"`
- **C.** `"git::https://github.com/acme/infra-modules.git//modules/eks"` with `version = "3.2.0"`
- **D.** `"acme/infra-modules/eks"` with `version = "3.2.0"`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
How does Terraform separate "which repository" from "which folder"? The double slash `//` marks a subdirectory inside the downloaded package, and query arguments such as `?ref=` come after it. Terraform clones the repository at tag `v3.2.0` and then uses `modules/eks` as the module root. The same `//` syntax works for registry, HTTP, and S3 sources.

#### Distractor Analysis
- **Why B is incorrect**: The subdirectory must come before the query arguments. Here `//modules/eks` becomes part of the `ref` value, so the checkout fails.
- **Why C is incorrect**: `version` applies only to registry sources. Git sources select a revision with `?ref=`.
- **Why D is incorrect**: That is a public registry address, and no such module was published there. The registry does not discover GitHub repositories on its own.
</details>

---

### Question 4 (Objective 5b)

**True or False:** If a `module` block does not pass `environment`, the child module's `var.environment` takes the value of the root module's variable with the same name.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
Can a child module see its caller's variables? No. Every module has its own namespace, and a child's input is set only by an explicit argument in the calling `module` block. If the block omits `environment`, the child uses its own default. If there is no default, planning fails with a missing required argument. A child default of `"dev"` can therefore silently tag production resources `dev`. Pass `environment = var.environment`, and consider removing the child's default so that a missing input fails loudly.

#### Distractor Analysis
- **Why A (True) is incorrect**: Terraform never shares or merges variables across modules. Same-named variables in different modules are unrelated.
</details>

---

### Question 5 (Objective 5b)

A child module declares a required, sensitive `variable "db_password"`. The pipeline exports `TF_VAR_db_password`, but `terraform plan` fails with `Missing required argument` for the module's `db_password` input.

**Which change lets the pipeline supply the secret without writing it to a file?**

- **A.** Rename the environment variable to `TF_VAR_database_db_password`
- **B.** Declare a root `db_password` variable and pass it in the module block
- **C.** Add only `db_password = var.db_password` to the module block
- **D.** Pass `-var='module.database.db_password=changeme'` to `terraform plan`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which variables do `TF_VAR_` environment variables, `-var`, and `.tfvars` files set? Only root-module variables. A child's inputs come exclusively from the arguments in its `module` block. So the root needs its own `variable "db_password"`, marked `sensitive = true`, which `TF_VAR_db_password` fills. The module block then passes `db_password = var.db_password`. The value is still stored in state unless the child sends it to a write-only argument.

#### Distractor Analysis
- **Why A is incorrect**: No naming convention routes environment variables to child modules.
- **Why C is incorrect**: `var.db_password` would refer to an undeclared root variable, so Terraform reports `Reference to undeclared input variable`.
- **Why D is incorrect**: `-var` accepts root variable names only, so a module path is rejected. It would also expose the secret in shell history and logs.
</details>

---

### Question 6 (Objective 5c)

```hcl
module "bucket" {
  source   = "./modules/s3-bucket"
  for_each = toset(["logs", "assets", "backups"])
  name     = "acme-${each.key}-prod"
}
```

The child module declares `output "arn"`.

**Which expression builds a `map(string)` of bucket ARNs keyed by service name?**

- **A.** `tomap({ for k, m in module.bucket : m.arn => k })`
- **B.** `tomap({ for k, m in module.bucket : k => m })`
- **C.** `tomap({ for k in module.bucket : k => module.bucket[k].arn })`
- **D.** `tomap({ for k, m in module.bucket : k => m.arn })`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What is `module.bucket` when the module block uses `for_each`? A map of module instances keyed by the `for_each` keys, so `module.bucket["logs"].arn` reads one instance's output. A `for` expression with two symbols binds the key and the instance object, and `k => m.arn` builds the map keyed by service name.

#### Distractor Analysis
- **Why A is incorrect**: The resulting map is keyed by ARN, so a lookup by service name fails.
- **Why B is incorrect**: Each value is the whole module instance object, not its ARN string.
- **Why C is incorrect**: With one symbol, a `for` over a map binds each *value* (the instance object), so `module.bucket[k]` fails with `Invalid object key`.
</details>

---

### Question 7 (Objective 5c)

**True or False:** A child module that contains a `provider` block with its own settings, such as `region`, cannot be called with `count`, `for_each`, or `depends_on`.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
Why does Terraform reject such a call? A module that configures its own provider is a legacy module, and Terraform reports `Module is incompatible with count, for_each, and depends_on`, even for `count = 1`. To use the module unchanged, call it without those arguments: a plain module block creates one instance, referenced without an index. The lasting fix is to remove the provider block from the module and pass provider configurations from the caller.

#### Distractor Analysis
- **Why B (False) is incorrect**: The restriction applies to any non-empty provider configuration inside the module, whatever the `count` value.
</details>

---

### Question 8 (Objective 5d)

A root module uses `source = "terraform-aws-modules/vpc/aws"` with `version = "~> 5.1"`. A developer's machine installed 5.1.2 months ago, and the team commits `.terraform.lock.hcl`. The registry now offers 5.1.2, 5.8.0, and 6.0.0.

**Which release does `terraform init` install on a brand-new CI runner?**

- **A.** 5.1.2, the release recorded in `.terraform.lock.hcl`
- **B.** 5.8.0
- **C.** 6.0.0
- **D.** None, because `init` fails until it is run with `-upgrade`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What does `.terraform.lock.hcl` lock? Provider versions and checksums only. For modules, a machine with nothing installed selects the newest release that satisfies the constraint. `~> 5.1` means `>= 5.1.0, < 6.0.0`, so the runner gets 5.8.0 while the laptop still has 5.1.2. The two machines now plan with different module code. Pin an exact version when every run must use the same release.

#### Distractor Analysis
- **Why A is incorrect**: Module selections are never written to the lock file.
- **Why C is incorrect**: The constraint is always honoured, and 6.0.0 is outside `~> 5.1`.
- **Why D is incorrect**: A fresh `init` installs modules normally. `-upgrade` only matters when modules are already installed.
</details>

---

### Question 9 (Objective 5c)

An initialized root module calls the local module `./modules/network` and the registry module `terraform-aws-modules/eks/aws` with `version = "~> 20.8"` (20.8.4 is installed).

**Which TWO changes make the next `terraform plan` fail until `terraform init` runs? (Select TWO)**

- **A.** Adding a second module block, `module "network_dr"`, that also uses `./modules/network`
- **B.** Adding an `aws_nat_gateway` resource to `./modules/network/main.tf`
- **C.** Changing the value passed to the EKS module's `cluster_version` input
- **D.** Adding an output to `./modules/network/outputs.tf` and referencing it in the root
- **E.** Changing the EKS module's constraint to `~> 21.0`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, E**

#### Explanation
What does `init` record about modules? A manifest of every module call (`.terraform/modules/modules.json`). A new module block, even one that points at an existing local directory, has no manifest entry, so plan fails with `Module not installed`. A constraint that the installed release no longer satisfies also fails until `init` installs a matching release. Edits *inside* a local module's files are read from disk on every run.

#### Distractor Analysis
- **Why B is incorrect**: Local module sources are read in place, so new resources are picked up immediately.
- **Why C is incorrect**: Input values are evaluated during the plan, and nothing has to be installed.
- **Why D is incorrect**: A new output in a local module is read from disk like any other edit.
</details>

---

### Question 10 (Objective 5b)

A module has a required input `service` and an optional string input `prefix` with `default = null`. The effective prefix must be the caller's value when one is supplied, even an empty string, and `var.service` when `prefix` is omitted.

**Which implementation is correct?**

- **A.** A local value `var.prefix == null ? var.service : var.prefix`
- **B.** A local value `coalesce(var.prefix, var.service)`
- **C.** `default = var.service` in the `prefix` variable block
- **D.** A local value `try(var.prefix, var.service)`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Which value signals that the caller omitted the input? The `null` default. Testing for `null` in a local value lets the module fall back to another input while keeping an explicit empty string.

#### Distractor Analysis
- **Why B is incorrect**: `coalesce()` skips empty strings as well as nulls, so `coalesce("", "svc")` returns `"svc"` and discards a valid caller choice.
- **Why C is incorrect**: A variable default must be a literal value. It cannot reference another variable.
- **Why D is incorrect**: `try()` falls back only when an expression raises an error. `var.prefix` evaluates to `null` without error, so the result is `null`.
</details>

---
