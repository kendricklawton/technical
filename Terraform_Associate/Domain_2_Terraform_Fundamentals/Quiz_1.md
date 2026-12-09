# Domain 2 — Quiz 1: Terraform Fundamentals

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 11 scenario questions · answers hidden · full distractor analysis

---

### Question 1: A version constraint you did not write (Objective 2a)

The root module requires `hashicorp/aws >= 5.30, < 6.0`. A new child module requires `hashicorp/aws >= 6.0` and receives a separate AWS provider configuration for its account. CI runs a fresh `terraform init` with both 5.x and 6.x packages available.

**Why does initialization fail?**

- **A.** Each alias installs its own release, and the child must declare the exact 6.x version to install
- **B.** Both modules require the same provider source, and no release satisfies both version constraints
- **C.** Only the root constraint governs installation, so the child must inherit its caller's local provider name
- **D.** The child needs its own dependency lock file before Terraform can install a second major version

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
How many versions can Terraform select for one provider source in a configuration? It selects one release compatible with every module. The root excludes 6.0 and above, while the child requires at least 6.0. Use compatible module requirements before running `init` again.

#### Distractor Analysis
- **Why A is incorrect**: An alias selects another configuration of the same installed provider. An exact child constraint cannot resolve this conflict.
- **Why C is incorrect**: Terraform considers the child's version constraint as well. Local names can differ between modules that use the same provider source.
- **Why D is incorrect**: The root configuration's lock file records the selected release for each provider source. A lock file in a child module cannot select another release for the caller.
</details>

---

### Question 2: What `-upgrade` actually picks (Objective 2a)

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

The committed `.terraform.lock.hcl` records `hashicorp/aws` 6.12.1. The registry now offers 6.12.4, 6.13.0, and 6.22.0. An engineer runs `terraform init -upgrade`.

**Which `hashicorp/aws` version does the command select?**

- **A.** `6.12.1`, because the version recorded in the lock file always wins over newer releases that also match
- **B.** `6.22.0`, because `~>` allows any newer minor or patch release within the same major version
- **C.** `6.13.0`, because `~>` allows the next minor release but blocks anything two or more minors ahead
- **D.** `6.12.4`, because `-upgrade` ignores the locked selection and `~> 6.12.0` allows only 6.12.x releases

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Which part of the version may move? The `~>` operator lets only the rightmost component you wrote increase. With three components, `~> 6.12.0` means `>= 6.12.0, < 6.13.0`. A plain `terraform init` would reinstall the locked 6.12.1, but `-upgrade` tells Terraform to disregard the lock file's selection and pick the newest version that satisfies the constraint, 6.12.4. It then rewrites `.terraform.lock.hcl`, and that change should be reviewed and committed.

#### Distractor Analysis
- **Why A is incorrect**: That is what `terraform init` does without `-upgrade`. The flag exists precisely to override the locked selection.
- **Why B is incorrect**: That would be the behaviour of `~> 6.12` (two components). The third component in `~> 6.12.0` pins the minor version.
- **Why C is incorrect**: `~>` has no "next minor only" rule. With a patch component written, no minor change is allowed at all.
</details>

---

### Question 3: Lock file checksums from a mirror (Objective 2a)

Developers install providers through a company network mirror configured in their CLI configuration file. A developer on an Apple Silicon laptop (`darwin_arm64`) added `hashicorp/aws`, ran `terraform init`, and committed the new `.terraform.lock.hcl`. The Linux CI runner (`linux_amd64`) uses the same mirror and now fails `terraform init` with:

```text
Error: Failed to install provider

Error while installing hashicorp/aws v6.18.0: the current package for
registry.terraform.io/hashicorp/aws 6.18.0 doesn't match any of the checksums
previously recorded in the dependency lock file
```

**Which fix lets every platform install the same version while keeping checksum verification in place?**

- **A.** From a host with registry access, run `terraform providers lock -platform=darwin_arm64 -platform=linux_amd64` and commit the updated lock file
- **B.** Delete `.terraform.lock.hcl` in the CI job before `terraform init`, so the runner records its own checksums each run
- **C.** Run `terraform init -upgrade` in CI so the runner selects a version again and rewrites the lock file for Linux
- **D.** Add `.terraform.lock.hcl` to `.gitignore` so each machine keeps the checksums from its own first `terraform init`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Why did the laptop record only one checksum? When a provider comes from a mirror instead of its origin registry, Terraform can only record the checksum of the package it actually installed, here the `darwin_arm64` build. The Linux package therefore matches nothing in the lock file. `terraform providers lock` contacts the origin registry by default, verifies the signed official checksums, and records enough of them to cover every `-platform` you list. Future `terraform init` runs on either platform then verify the mirror's packages against the official checksums.

#### Distractor Analysis
- **Why B is incorrect**: Deleting the lock file on every run turns off the "trust on first use" protection and lets the runner select a different version.
- **Why C is incorrect**: `-upgrade` discards the reviewed selection, may move to a newer version, and records checksums only for the runner's own platform from the mirror.
- **Why D is incorrect**: Without a committed lock file, machines can drift to different versions and nothing is reviewed in version control, which is the opposite of the goal.
</details>

---

### Question 4: A third-party provider inside a child module (Objective 2b)

The root module of a monitoring configuration declares:

```hcl
terraform {
  required_providers {
    datadog = {
      source  = "DataDog/datadog"
      version = "~> 3.60"
    }
  }
}
```

A local child module, `./modules/alerts`, contains only `datadog_monitor` resources and no `terraform` block. `terraform init` installs `datadog/datadog` and then fails:

```text
Error: Failed to query available provider packages

Could not retrieve the list of available versions for provider
hashicorp/datadog: provider registry registry.terraform.io does not have a
provider named registry.terraform.io/hashicorp/datadog
```

**Which change fixes the error while keeping the module reusable?**

- **A.** Add `provider = datadog` to each `datadog_monitor` resource in the child module so it uses the root's configuration
- **B.** Pass `providers = { datadog = datadog }` in the root's module block so the child receives the root configuration
- **C.** Add a `required_providers` entry with `source = "DataDog/datadog"` to a `terraform` block in the child module
- **D.** Add an empty `provider "datadog" {}` block to the child module so that it inherits the root's source address

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Where does `hashicorp/datadog` come from? Provider requirements are declared per module, and child modules do not inherit source addresses. When the child uses a `datadog_*` resource without declaring the local name `datadog`, Terraform assumes the default namespace and looks for `hashicorp/datadog`, which does not exist. Declaring `datadog = { source = "DataDog/datadog" }` in the child fixes the mapping. The root's default `datadog` provider configuration is then passed to the child automatically, and the module stays free of provider blocks.

#### Distractor Analysis
- **Why A is incorrect**: The `provider` meta-argument selects a configuration by local name, and inside the child the name `datadog` still resolves to `hashicorp/datadog`.
- **Why B is incorrect**: A `providers` map passes configurations, not source addresses. Terraform rejects it with "Provider type mismatch" because the two modules disagree about what `datadog` means.
- **Why D is incorrect**: An empty provider block is a deprecated proxy configuration, and without a `required_providers` entry it still implies `hashicorp/datadog`.
</details>

---

### Question 5: Resources that belong to another provider (Objective 2b)

A team needs a Cloud Armor feature that is available only in the `google-beta` provider. It adds:

```hcl
terraform {
  required_providers {
    google-beta = {
      source  = "hashicorp/google-beta"
      version = ">= 6.0"
    }
  }
}

provider "google-beta" {
  project = "acme-edge-prod"
  region  = "us-central1"
}

resource "google_compute_security_policy" "edge" {
  name = "edge-waf"
}
```

`terraform init` unexpectedly installs `hashicorp/google` as well, and the plan fails because that provider has no project configured.

**Which change makes Terraform manage this resource with the configured `google-beta` provider?**

- **A.** Move the resource into `google-beta.tf` beside the existing `provider "google-beta"` configuration
- **B.** Add `alias = "beta"` to the provider block and set `provider = google.beta` in the resource block
- **C.** Delete `.terraform.lock.hcl` and re-run `terraform init`, so Terraform stops adding `hashicorp/google`
- **D.** Add `provider = google-beta` to the resource block so it stops using an implied `google` provider

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
How does Terraform choose a provider for a resource that has no `provider` argument? It takes the first word of the resource type, here `google`, as a provider local name. That name is not declared, so Terraform implies `hashicorp/google`, installs it, and uses its empty default configuration. The `google-beta` provider implements the same `google_*` resource types, so `provider = google-beta` on the resource selects the configuration you actually wrote.

#### Distractor Analysis
- **Why A is incorrect**: Terraform loads the module’s configuration files together. The filename does not bind resources to provider configurations.
- **Why B is incorrect**: An alias on the `google-beta` block is referenced as `google-beta.beta`. `google.beta` names an alias of the `google` provider, which does not exist.
- **Why C is incorrect**: The extra requirement comes from the resource type's prefix in the configuration, so `terraform init` adds `hashicorp/google` again.
</details>

---

### Question 6: Every provider block has an alias (Objective 2c)

A configuration defines two AWS provider configurations and one bucket:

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

The CI runner sets no AWS region environment variables and has no shared AWS config file. The engineer expected the bucket to land in `us-east-1` because that block comes first.

**What does Terraform do with `aws_s3_bucket.audit`?**

- **A.** It uses the first `aws` provider block in the file, so the bucket is created in `us-east-1` as the engineer expected
- **B.** It uses an implied empty default `aws` configuration with no region, so neither alias supplies a region to the bucket
- **C.** It fails validation because every resource must set `provider` once two or more aliased configurations exist
- **D.** It creates the bucket in both regions, once per aliased configuration, because the resource selects no provider

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which configuration is the default when every block has an alias? None of them. A resource without a `provider` argument uses the default (unaliased) configuration, and if you write only aliased blocks, Terraform creates an implied empty default configuration. Neither aliased region carries over to that configuration. The fix is to set `provider = aws.use1` on the bucket or to remove the alias from the block that should be the default.

#### Distractor Analysis
- **Why A is incorrect**: Block order never selects a provider configuration. Only the `provider` meta-argument or the unaliased default does.
- **Why C is incorrect**: Omitting `provider` is valid; Terraform simply falls back to the default configuration, which is empty here.
- **Why D is incorrect**: A resource instance is managed by exactly one provider configuration. Terraform never fans a resource out across aliases.
</details>

---

### Question 7: Retiring a secondary provider configuration (Objective 2c)

A root configuration managed a queue with the aliased provider configuration `aws.archive`. The team removed both the queue block and the alias in one commit. State still tracks the queue, and planning reports `Provider configuration not present`. The queue must be deleted by the next approved apply.

**Which repair lets Terraform plan and perform that deletion?**

- **A.** Restore the original alias with access to the archive account and keep it through the deletion
- **B.** Add the archive account’s region to the default provider configuration and leave the alias absent
- **C.** Remove the queue’s address from state before planning the deletion
- **D.** Run `terraform init -upgrade` to restore missing provider configurations from the lock file

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What tells Terraform which configuration to use after the queue block disappears? State retains the association with `aws.archive`. Restore that configuration so Terraform can refresh and delete the orphaned queue, then remove the alias after the apply.

#### Distractor Analysis
- **Why B is incorrect**: The default configuration has a different address. Matching the region does not restore the required alias.
- **Why C is incorrect**: Forgetting the queue removes the binding Terraform needs to plan its deletion.
- **Why D is incorrect**: The dependency lock file records provider packages. It cannot recreate a configuration for the archive account.
</details>

---

### Question 8: Deploying one module into two accounts (Objective 2c)

A reusable audit module contains no provider blocks. The root defines `aws.finance` and `aws.research` with credentials for different accounts. An engineer wants an instance of the module in each account. The module’s AWS resources use its default provider.

**Which design gives each deployment the intended credentials?**

- **A.** Use one module block with `for_each`, and select its provider from `each.key` inside the providers map
- **B.** Give the module an account-name input and have its resources use the input as their provider reference
- **C.** Write two module blocks, mapping each child’s default AWS provider to its corresponding root alias
- **D.** List both root aliases as child configuration aliases and call the child once without a providers map

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
When is a module instance associated with its provider configuration? Terraform establishes that association while building its graph. Separate calls can reuse the same module source with different static mappings, such as `providers = { aws = aws.finance }` and `providers = { aws = aws.research }`.

#### Distractor Analysis
- **Why A is incorrect**: All instances created by one module call with for_each share the same provider mapping.
- **Why B is incorrect**: An input variable supplies a value. The provider meta-argument requires a provider configuration reference.
- **Why D is incorrect**: Declaring accepted aliases does not supply credentials to the child or create separate deployments.
</details>

---

### Question 9: Destroy order without configuration (Objective 2d)

An engineer deletes two blocks from a configuration: `aws_instance.app` and the `aws_security_group.app` that the instance referenced through `vpc_security_group_ids`. The plan shows that both will be destroyed, the instance first and then the security group, even though the configuration no longer contains the reference that created the dependency.

**Where does Terraform get the ordering information for this destroy plan?**

- **A.** From dependency metadata saved with each resource instance in state, which remains after the configuration is removed
- **B.** From the cloud provider's API, which Terraform queries for attachments between objects before every destroy plan
- **C.** From `.terraform.lock.hcl`, which records the dependency graph of the most recent successful apply operation
- **D.** From the alphabetical order of resource types, because `aws_instance` sorts before `aws_security_group`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Normally Terraform derives order from references in the configuration, so what happens when the configuration is gone? State is more than a map of resource addresses to remote IDs: each resource instance also records the dependencies it had at its last apply. When blocks disappear, Terraform uses those recorded dependencies to destroy dependents before the objects they relied on. This metadata role, alongside mapping, performance caching, and team synchronization, is one of the documented purposes of state.

#### Distractor Analysis
- **Why B is incorrect**: Terraform does not ask providers to discover relationships. Ordering across providers would be impossible that way, so Terraform keeps its own record.
- **Why C is incorrect**: The lock file records provider versions and checksums only. It contains no resource graph.
- **Why D is incorrect**: Terraform never orders operations by resource type name.
</details>

---

### Question 10: State in Git (Objective 2d)

A four-person team keeps `terraform.tfstate` in its Git repository. Twice this month, two engineers applied at the same time and one overwrote the other's state. Separately, a secret scanner flagged that the file contains the plaintext RDS master password, even though the input variable is declared with `sensitive = true`.

**Which change addresses BOTH problems?**

- **A.** Mark every output that touches the password `sensitive = true`, and add a pre-commit hook that runs `terraform fmt -check`
- **B.** Move state to a remote backend that encrypts it, restricts access, and locks it, then remove the state file from Git
- **C.** Encrypt `terraform.tfstate` in Git with git-crypt, and have engineers announce in chat before they run `terraform apply`
- **D.** Add `terraform.tfstate` to `.gitignore` so that each engineer keeps a private copy of the state on their own laptop

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Why did `sensitive = true` not help? It only redacts values in CLI output; Terraform still writes them to state and plan files in plaintext. A remote backend such as S3 with `use_lockfile = true` and encryption, or HCP Terraform, fixes both problems: locking blocks the second writer instead of letting it overwrite state, and encryption at rest with access controls limits who can read the secret. Because Git history keeps old commits, the exposed password should also be rotated, ideally to a write-only argument such as `password_wo` so it never reaches state again.

#### Distractor Analysis
- **Why A is incorrect**: `sensitive` changes only what the CLI displays, and `fmt -check` checks style. Neither keeps secrets out of state nor prevents concurrent writes.
- **Why C is incorrect**: Encryption in Git helps confidentiality, but a chat announcement is not a lock. Two applies can still race and overwrite each other.
- **Why D is incorrect**: Private copies diverge immediately, so each engineer works against a different version of reality and there is still no locking.
</details>

---

### Question 11: One remote object under two addresses (Objective 2d)

A second team imports a shared DNS record into its own state. Both states now associate a different resource address with the same record ID. Why can later applies still interfere even if each backend has locking?

- **A.** The second import assigns the record a new provider ID
- **B.** State locking requires the addresses to have identical names
- **C.** Each state independently treats the record as its managed object
- **D.** Terraform merges matching record IDs when it refreshes both states

<details><summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Where does Terraform record ownership? Each state stores its own address-to-object binding. Separate backend locks cannot coordinate two configurations that claim the same record.

#### Distractor Analysis
- **Why A is incorrect**: Import records an existing provider identity.
- **Why B is incorrect**: The lock belongs to a state and does not depend on resource names.
- **Why D is incorrect**: A refresh reads remote objects for the current state. It does not merge separate states.
</details>

---
