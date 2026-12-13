# Domain 2 — Quiz 3: Terraform Fundamentals

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 11 exam-style questions (7 multiple choice · 2 multiple answer · 2 true/false) · about 1 minute each · answers hidden · full distractor analysis

---

### Question 1 (Objective 2a)

Release 5.31.0 of a provider has a bug that breaks your configuration. You want any other 5.x release from 5.30.0 upward.

**Which constraint expresses this?**

- **A.** `~> 5.30.0, != 5.31.0, < 6.0.0`
- **B.** `>= 5.30.0, != 5.31.0, < 6.0.0`
- **C.** `~> 5.32`
- **D.** `> 5.31.0, < 6.0.0`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Can one constraint combine a range with an exclusion? Yes. Commas join conditions with a logical AND, so `>= 5.30.0, != 5.31.0, < 6.0.0` accepts 5.30.x and every later 5.x release except 5.31.0. Writing `~> 5.30, != 5.31.0` expresses the same thing.

#### Distractor Analysis
- **Why A is incorrect**: `~> 5.30.0` allows only 5.30.x patch releases, so every later 5.x release is excluded.
- **Why C is incorrect**: `~> 5.32` starts at 5.32.0, so it drops the 5.30.x releases you wanted to keep.
- **Why D is incorrect**: `> 5.31.0` also excludes the 5.30.x releases.
</details>

---

### Question 2 (Objective 2b)

**Which TWO are supplied by a provider plugin rather than by Terraform core? (Select TWO)**

- **A.** The `s3` backend that stores state in an S3 bucket
- **B.** The dependency graph that orders operations across resources
- **C.** The schemas that define each resource type's arguments and attributes
- **D.** The `moved` and `import` blocks used to refactor and adopt resources
- **E.** The API calls that create, update and delete remote objects

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: C, E**

#### Explanation
What does core need from a provider? Knowledge of one platform. The provider describes its resource types and data sources, including their schemas and validation, and makes the API calls that create, read, update and delete real objects. Core supplies everything generic: the language, the dependency graph, planning, state and backends.

#### Distractor Analysis
- **Why A is incorrect**: Backends are built into Terraform core. The `s3` backend has its own settings and works even in a configuration that never uses the AWS provider.
- **Why B is incorrect**: Core builds one dependency graph from the references across all providers.
- **Why D is incorrect**: `moved` and `import` are blocks of the Terraform language, which core interprets.
</details>

---

### Question 3 (Objective 2c)

One configuration must create a Route 53 zone in a networking account and an S3 bucket in an application account. The pipeline's base credentials can assume a role in each account.

**How should the providers be configured?**

- **A.** Two `required_providers` entries, named `aws` and `network`, both with source `hashicorp/aws`
- **B.** One `provider "aws"` block, with each resource choosing its account through an `account_id` argument
- **C.** Two separate working directories, because one configuration can use only one set of AWS credentials
- **D.** Two `provider "aws"` blocks with different `assume_role` settings, one of them aliased

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
How do you use the same provider with two identities? Write two configurations of it. The default block assumes the application account's role, an aliased block such as `alias = "network"` assumes the networking role, and the zone sets `provider = aws.network`. Both configurations share one installed plugin; only their settings differ.

#### Distractor Analysis
- **Why A is incorrect**: Terraform warns that a provider can be required only once within `required_providers`. Extra configurations come from `alias`, not from extra local names.
- **Why B is incorrect**: AWS resources have no argument that selects an account. The account comes from the credentials of the provider configuration.
- **Why C is incorrect**: One configuration can hold any number of configurations of the same provider, through `alias`.
</details>

---

### Question 4 (Objective 2d)

**True or False:** With the local backend, `terraform apply` saves the previous state to `terraform.tfstate.backup` when it overwrites an existing `terraform.tfstate`.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
What protects a local state from a bad write? Before an apply or a destroy replaces an existing `terraform.tfstate`, the local backend saves the previous contents as `terraform.tfstate.backup`. That is one previous version, not a history. The `terraform state` subcommands write timestamped backups of their own instead, such as `terraform.tfstate.1797186158.backup`. Remote backends rely on their own versioning instead, such as S3 bucket versioning or HCP Terraform state versions.

#### Distractor Analysis
- **Why B (False) is incorrect**: The local backend writes the backup automatically whenever an apply replaces an existing state file.
</details>

---

### Question 5 (Objective 2a)

A platform team publishes a module that forty root configurations call. Some of those roots already use AWS provider 6.x, and others are still on 5.x.

**Which `version` constraint should the module declare for `hashicorp/aws`?**

- **A.** A minimum version, such as `>= 5.0`, leaving the upper bound to each root module
- **B.** An exact version, such as `= 6.4.0`, so that every caller tests the same release
- **C.** A pessimistic constraint, such as `~> 6.4.0`, matching the platform team's lock file
- **D.** No constraint, because modules cannot declare provider versions

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Who should pin the exact version? The root module, through its constraints and its lock file. Terraform selects one provider version for the whole configuration, so a tight constraint inside a shared module conflicts with every caller that needs a different version. HashiCorp recommends minimum versions in reusable modules and `~>` constraints in root modules.

#### Distractor Analysis
- **Why B is incorrect**: An exact pin forces every caller onto 6.4.0, and any root that needs another version fails `init`.
- **Why C is incorrect**: `~> 6.4.0` rejects every 5.x root and every release after 6.4.x.
- **Why D is incorrect**: Modules can and should declare their provider requirements, including source addresses. They just should not over-constrain versions.
</details>

---

### Question 6 (Objective 2c)

A configuration creates an EKS cluster with the `aws` provider. It also configures the `kubernetes` provider with `host = aws_eks_cluster.main.endpoint` and uses it to create namespaces.

**Why can the first plan fail for the Kubernetes resources?**

- **A.** One configuration cannot use two providers that manage the same platform
- **B.** The `kubernetes` provider must be given an alias whenever another provider is configured in the same module
- **C.** The provider block depends on a value that stays unknown until the cluster is created
- **D.** Provider blocks cannot contain expressions, only literal values

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
When does Terraform configure a provider? Before it can plan that provider's resources. Provider arguments may use expressions, but they can safely reference only values that are known before apply, such as variables or data sources. The endpoint of a cluster that does not exist yet is unknown during the first plan, so the Kubernetes provider cannot connect. HashiCorp recommends creating the cluster and the in-cluster resources in separate configurations or stages.

#### Distractor Analysis
- **Why A is incorrect**: Configurations routinely combine providers, and these two manage different APIs.
- **Why B is incorrect**: Aliases are needed only for a second configuration of the same provider.
- **Why D is incorrect**: Provider blocks accept expressions such as `var.region`. The problem is a value that is unknown at plan time.
</details>

---

### Question 7 (Objective 2d)

Two engineers clone the same configuration, and each runs `terraform apply` from a laptop with the default local backend. Neither has applied it before.

**What is the result?**

- **A.** The second apply detects the first engineer's resources and reports `No changes.`
- **B.** Each laptop's state tracks only its own objects, so the second apply tries to create everything again
- **C.** The local backend's lock makes the second apply wait until the first one finishes
- **D.** Terraform merges both local state files automatically the next time either engineer runs `terraform init`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What does each Terraform run know about? Only the state it can read. Two local backends mean two separate states, so the second engineer's plan sees no existing bindings and proposes creating every resource again. That either produces duplicates or fails on names that must be unique. A shared remote backend gives the team one state, and its locking makes runs take turns.

#### Distractor Analysis
- **Why A is incorrect**: Terraform never searches for objects it does not track. Without a shared state, the first engineer's resources are invisible.
- **Why C is incorrect**: The local backend locks a file on one machine. It cannot coordinate two laptops.
- **Why D is incorrect**: No command merges state files.
</details>

---

### Question 8 (Objective 2a)

A project uses the local backend and has been initialized and applied.

**Which TWO should be committed to version control? (Select TWO)**

- **A.** `.terraform.lock.hcl`
- **B.** The `.terraform` directory
- **C.** `terraform.tfstate`
- **D.** The `.tf` configuration files
- **E.** `terraform.tfstate.backup`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, D**

#### Explanation
What does a teammate need to reproduce your setup? The configuration and its provider selections. Committing `.terraform.lock.hcl` makes every `terraform init` install the same provider versions and verify the same checksums. The `.terraform` directory holds downloaded plugins and modules that `init` recreates, and state files can contain secrets in plain text.

#### Distractor Analysis
- **Why B is incorrect**: `.terraform` holds platform-specific provider binaries and cached modules, which `init` downloads again.
- **Why C is incorrect**: State can contain secrets and has no locking in Git. It belongs in a remote backend.
- **Why E is incorrect**: The backup is a previous state version, with the same risks as the state file.
</details>

---

### Question 9 (Objective 2c)

A child module declares `configuration_aliases = [aws.replica]` and also uses the default `aws` configuration. The root module has a default `aws` provider block and an `aws.usw2` alias.

**Which module argument passes the root's `aws.usw2` as the child's `aws.replica`?**

- **A.** `providers = { aws = aws, aws.usw2 = aws.replica }`
- **B.** `provider = aws.usw2`
- **C.** `providers = { aws = aws.usw2 }`
- **D.** `providers = { aws = aws, aws.replica = aws.usw2 }`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Which side of the map belongs to the child? The left. Each key names a configuration inside the child module, and each value names the parent configuration to pass in. `aws.replica = aws.usw2` fills the alias that the child declared, and `aws = aws` passes the root's default configuration alongside it.

#### Distractor Analysis
- **Why A is incorrect**: The alias entry is reversed. Keys refer to the child's configurations and values to the parent's, so `aws.usw2` is not a name the child declared.
- **Why B is incorrect**: The singular `provider` argument belongs to resources and data sources. Module blocks take the `providers` map.
- **Why C is incorrect**: That replaces the child's default with `aws.usw2` and leaves the declared `aws.replica` unmapped, so Terraform reports `Missing required provider configuration`.
</details>

---

### Question 10 (Objective 2b)

**True or False:** Upgrading the Terraform CLI to a newer version also upgrades the providers recorded in `.terraform.lock.hcl`.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
Are providers part of a Terraform release? No. Providers are separate plugins with their own version numbers, and `.terraform.lock.hcl` keeps the selected versions until someone runs `terraform init -upgrade` or changes the constraints. A newer CLI keeps installing the locked provider versions.

#### Distractor Analysis
- **Why A (True) is incorrect**: Terraform and its providers are released and versioned independently. Upgrading one never changes the other's locked version.
</details>

---

### Question 11 (Objective 2d)

A faulty script overwrote the state object in an S3 backend with an empty state, and `terraform plan` now proposes creating every resource again. The bucket has versioning enabled.

**Which recovery restores the correct state with the LEAST effort?**

- **A.** Restore the previous version of the state object in S3, then run `terraform plan` to confirm
- **B.** Run `terraform apply -refresh-only` so that Terraform rebuilds state from the real infrastructure
- **C.** Run `terraform init -reconfigure` so that Terraform downloads the last good state again
- **D.** Write an `import` block for every resource in the configuration, then apply the imports and review the result

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Where is the last good state? In the bucket's version history. Restoring the previous object version brings back every binding at once, and a plan with no unexpected changes confirms the result. Versioning is the standard safety net for remote state for exactly this reason.

#### Distractor Analysis
- **Why B is incorrect**: A refresh updates objects that state already tracks. An empty state has nothing to refresh, and Terraform never discovers untracked objects.
- **Why C is incorrect**: `-reconfigure` re-initializes the backend settings. It then reads the same broken object.
- **Why D is incorrect**: Importing every resource would work, but it is slow and error-prone when the previous version can simply be restored.
</details>

---
