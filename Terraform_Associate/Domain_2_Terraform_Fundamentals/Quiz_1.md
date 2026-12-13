# Domain 2 — Quiz 1: Terraform Fundamentals

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 11 exam-style questions (7 multiple choice · 2 multiple answer · 2 true/false) · about 1 minute each · answers hidden · full distractor analysis

---

### Question 1 (Objective 2a)

**True or False:** Terraform selects a single version of each provider for the entire configuration, so the root module and all of its child modules use the same version.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
How many versions of `hashicorp/aws` can one configuration use? Exactly one. Terraform combines the version constraints from every module and selects the newest release that satisfies all of them, then records that one selection in the root module's `.terraform.lock.hcl`. If the root requires `>= 5.30, < 6.0` and a child module requires `>= 6.0`, no release satisfies both, so `terraform init` fails until the constraints are made compatible.

#### Distractor Analysis
- **Why B (False) is incorrect**: Child modules cannot pin their own copy of a provider. An `alias` adds another configuration (region, credentials) of the same installed version; it never installs a second version.
</details>

---

### Question 2 (Objective 2a)

A configuration contains:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.12.0"
    }
  }
}
```

The lock file records `hashicorp/aws` 6.12.1. The registry also offers 6.12.4, 6.13.0, and 6.22.0.

**Which version does `terraform init -upgrade` select?**

- **A.** 6.12.1
- **B.** 6.12.4
- **C.** 6.13.0
- **D.** 6.22.0

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which part of the version may move? The `~>` operator lets only the rightmost component you wrote increase, so `~> 6.12.0` means `>= 6.12.0, < 6.13.0`. A plain `terraform init` would reuse the locked 6.12.1. The `-upgrade` flag tells Terraform to ignore the locked selection and pick the newest version that satisfies the constraint, which is 6.12.4. It then rewrites `.terraform.lock.hcl`, and that change should be reviewed and committed.

#### Distractor Analysis
- **Why A is incorrect**: That is what `terraform init` does without `-upgrade`. The flag exists to override the locked selection.
- **Why C is incorrect**: `~>` has no "next minor release" rule. With the patch component written, the minor version cannot change at all.
- **Why D is incorrect**: That would be the result of `~> 6.12`, with two components, which allows any `6.x` release from 6.12 upward.
</details>

---

### Question 3 (Objective 2a)

A `.terraform.lock.hcl` file was generated on a `darwin_arm64` laptop that installs providers from a network mirror. On a `linux_amd64` CI runner, `terraform init` now fails because the provider package doesn't match any checksum in the lock file.

**Which command fixes the lock file while keeping checksum verification?**

- **A.** `terraform init -upgrade`
- **B.** `terraform providers mirror -platform=linux_amd64 ./mirror`
- **C.** `terraform init -lockfile=readonly`
- **D.** `terraform providers lock -platform=darwin_arm64 -platform=linux_amd64`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Why does the lock file hold only one usable checksum? When Terraform installs a provider from a mirror instead of its origin registry, it can record only the checksum of the package it actually installed, here the `darwin_arm64` build. `terraform providers lock` asks the origin registry for the official checksums of every `-platform` you list and records them. Commit the updated file, and `terraform init` then verifies packages on both platforms.

#### Distractor Analysis
- **Why A is incorrect**: `-upgrade` discards the reviewed selection, may move to a newer version, and still records only the runner's own checksum from the mirror.
- **Why B is incorrect**: `terraform providers mirror` downloads provider packages into a directory so you can build a mirror. It does not change the lock file.
- **Why C is incorrect**: `-lockfile=readonly` makes `terraform init` fail instead of updating the lock file. It enforces the file; it does not repair it.
</details>

---

### Question 4 (Objective 2b)

The root module declares `datadog = { source = "DataDog/datadog" }` in `required_providers`. A child module uses `datadog_monitor` resources but has no `required_providers` block.

**What happens when you run `terraform init`?**

- **A.** Initialization fails because the child module implies `hashicorp/datadog`, which does not exist
- **B.** The child module inherits the `DataDog/datadog` source address from the root module
- **C.** Initialization succeeds, but the child module's resources are skipped until it has a provider block
- **D.** Terraform installs a second copy of `DataDog/datadog` for use by the child module only

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Do child modules inherit provider source addresses? No. Provider requirements are declared per module. When a child uses a `datadog_*` resource without declaring the local name `datadog`, Terraform assumes the default `hashicorp` namespace and looks for `hashicorp/datadog`, which the registry does not have. Adding `datadog = { source = "DataDog/datadog" }` to the child's own `required_providers` fixes it. The root's default `datadog` provider configuration is then passed to the child automatically.

#### Distractor Analysis
- **Why B is incorrect**: Child modules inherit provider *configurations*, never source addresses. Each module maps its own local names to sources.
- **Why C is incorrect**: Terraform never skips resources. A provider block also would not fix the source address that the local name resolves to.
- **Why D is incorrect**: Terraform installs one package per provider source for the whole configuration, and the child's requirement points at a different source anyway.
</details>

---

### Question 5 (Objective 2b)

A configuration declares `google-beta = { source = "hashicorp/google-beta" }` and contains:

```hcl
provider "google-beta" {
  project = "acme-edge-prod"
  region  = "us-central1"
}

resource "google_compute_security_policy" "edge" {
  name = "edge-waf"
}
```

`terraform init` also installs `hashicorp/google`, and the plan fails because that provider has no project configured.

**Which change makes Terraform manage the resource with the `google-beta` configuration?**

- **A.** Move the resource into a file named `google-beta.tf` next to the provider block
- **B.** Add `alias = "beta"` to the provider block and `provider = google.beta` to the resource
- **C.** Add `provider = google-beta` to the resource block
- **D.** Rename the resource type to `google-beta_compute_security_policy`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
How does Terraform choose a provider for a resource that has no `provider` argument? It treats the first word of the resource type, here `google`, as a provider local name. That name is not declared, so Terraform implies `hashicorp/google`, installs it, and uses its empty default configuration. The `google-beta` provider implements the same `google_*` resource types, so `provider = google-beta` selects the configuration you wrote.

#### Distractor Analysis
- **Why A is incorrect**: Terraform loads every file in the module together. File names never bind resources to provider configurations.
- **Why B is incorrect**: An alias on the `google-beta` block is referenced as `google-beta.beta`. `google.beta` names an alias of the `google` provider, which does not exist.
- **Why D is incorrect**: No such resource type exists. The `google-beta` provider uses the same `google_*` type names as the `google` provider.
</details>

---

### Question 6 (Objective 2c)

A configuration contains:

```hcl
provider "aws" {
  alias  = "use1"
  region = "us-east-1"
}

provider "aws" {
  alias  = "euw1"
  region = "eu-west-1"
}

resource "aws_s3_bucket" "audit" {
  bucket = "acme-audit-logs-210987654321"
}
```

No AWS region is set in the environment or in a shared config file.

**Which provider configuration does `aws_s3_bucket.audit` use?**

- **A.** `aws.use1`, the first `aws` block in the file
- **B.** Both aliases, creating one bucket in each region
- **C.** None, because validation requires a `provider` argument
- **D.** An implied, empty default `aws` configuration

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Which configuration is the default when every block has an alias? None of them. A resource without a `provider` argument uses the default (unaliased) configuration. If you write only aliased blocks, Terraform creates an implied empty default configuration, and neither alias's region carries over to it. The plan then fails for lack of a region. Fix it with `provider = aws.use1` on the bucket, or by removing the alias from the block that should be the default.

#### Distractor Analysis
- **Why A is incorrect**: Block order never selects a provider configuration. Only the `provider` meta-argument or the unaliased default does.
- **Why B is incorrect**: Exactly one provider configuration manages each resource instance. Terraform never fans a resource out across aliases.
- **Why C is incorrect**: Omitting `provider` is valid. Terraform falls back to the default configuration, which is empty here.
</details>

---

### Question 7 (Objective 2c)

A queue was managed through the aliased configuration `aws.archive` and must now be destroyed. An engineer deleted both the queue's resource block and the `aws.archive` provider block, and `terraform plan` now fails with `Provider configuration not present`.

**What lets Terraform plan the destroy?**

- **A.** Remove the queue from state with `terraform state rm`
- **B.** Restore the `aws.archive` provider block until the destroy is applied
- **C.** Run `terraform init -upgrade` to restore the missing configuration
- **D.** Add the archive account's region to the default (unaliased) `aws` provider block

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which configuration does Terraform use for a resource whose block is gone? State records the provider configuration that manages each resource, here `aws.archive`. Without that configuration, Terraform has no credentials or region to refresh and delete the queue. Restore the provider block (leaving the resource block deleted), apply the destroy, and then remove the provider block in a later change.

#### Distractor Analysis
- **Why A is incorrect**: `terraform state rm` makes Terraform forget the queue, but the queue keeps running. Nothing would delete it.
- **Why C is incorrect**: `terraform init` installs provider plugins. It cannot recreate a provider configuration that was deleted from the code.
- **Why D is incorrect**: The default configuration has a different address. State still points at `aws.archive`, so the error remains.
</details>

---

### Question 8 (Objective 2c)

**Which TWO statements about passing provider configurations to child modules are true? (Select TWO)**

- **A.** One module block with `for_each` can map a different provider configuration to each instance
- **B.** A child module called without a `providers` argument inherits the root's default provider configurations
- **C.** A module input variable can hold a provider reference for the child's resources to use in `provider`
- **D.** `providers = { aws = aws.finance }` makes the child's default `aws` configuration use the root's `aws.finance`
- **E.** A reusable module should contain its own `provider` blocks with the credentials it needs

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: B, D**

#### Explanation
How does a child module get its provider configurations? By default it inherits the parent's default (unaliased) configurations. The `providers` map overrides that: `providers = { aws = aws.finance }` binds the child's default `aws` configuration to the root's `aws.finance`. To deploy one module into two accounts, you write two module blocks, each with its own static `providers` map.

#### Distractor Analysis
- **Why A is incorrect**: The `providers` map is static. Every instance created by one module block with `for_each` shares the same mapping.
- **Why C is incorrect**: A variable holds a value. The `provider` meta-argument requires a static provider configuration reference.
- **Why E is incorrect**: Reusable modules should leave provider configuration to the caller. A provider block with its own settings inside a module also prevents that module from being called with `count`, `for_each`, or `depends_on`.
</details>

---

### Question 9 (Objective 2d)

**Which TWO are purposes of Terraform state? (Select TWO)**

- **A.** Mapping resource addresses in the configuration to real-world object IDs
- **B.** Recording the provider versions and checksums selected by `terraform init`
- **C.** Storing a copy of the configuration so a plan can run without the `.tf` files
- **D.** Preventing changes to managed resources that are made outside Terraform
- **E.** Recording dependencies so that Terraform can destroy objects whose blocks were removed

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, E**

#### Explanation
What would Terraform lose without state? It would not know which remote object each resource address manages. It would also lose metadata such as each instance's dependencies. That metadata matters when you delete two related blocks: the references are gone from the configuration, so Terraform uses the dependencies recorded in state to destroy the dependent object first. State also caches attribute values for performance and, in a remote backend, keeps a team working from one shared record.

#### Distractor Analysis
- **Why B is incorrect**: Provider versions and checksums live in the dependency lock file, `.terraform.lock.hcl`.
- **Why C is incorrect**: State holds no configuration. Every plan reads the `.tf` files.
- **Why D is incorrect**: Terraform cannot block out-of-band changes. It detects them as drift during the next plan.
</details>

---

### Question 10 (Objective 2d)

A team keeps `terraform.tfstate` in Git. Two concurrent applies have overwritten each other, and a scanner found a plaintext database password in the file even though its variable is marked `sensitive = true`.

**Which change fixes BOTH problems?**

- **A.** Mark every output that uses the password as `sensitive = true`
- **B.** Encrypt the state file in the repository with git-crypt
- **C.** Move state to a remote backend that supports locking, encryption, and access control
- **D.** Add `terraform.tfstate` to `.gitignore` so each engineer keeps a local copy

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Why did `sensitive = true` not help? It only redacts values in CLI output; Terraform still writes them to state and plan files in plain text. A remote backend such as S3 with `use_lockfile = true` and encryption, or HCP Terraform, fixes both problems. Locking stops the second writer instead of letting it overwrite state, and encryption at rest with access controls limits who can read the secret. Git history keeps old commits, so the leaked password must also be rotated.

#### Distractor Analysis
- **Why A is incorrect**: `sensitive` changes only what the CLI displays. It neither removes values from state nor prevents concurrent writes.
- **Why B is incorrect**: Encryption helps confidentiality, but Git has no state locking, so two applies can still overwrite each other.
- **Why D is incorrect**: Private copies diverge immediately, and there is still no locking.
</details>

---

### Question 11 (Objective 2d)

**True or False:** State locking prevents conflicting changes when two different state files manage the same remote object.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
What does a lock protect? One state, against concurrent operations on that state. If a second team imports an object that another state already manages, each state treats the object as its own managed resource. Their locks are independent, so one configuration's apply can undo the other's changes. Each remote object should be bound to exactly one resource address in one state.

#### Distractor Analysis
- **Why A (True) is incorrect**: Locks are per state. Nothing coordinates two states that claim the same object.
</details>

---
