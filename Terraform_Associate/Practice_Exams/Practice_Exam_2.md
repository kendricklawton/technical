# Terraform Associate (004) — Practice Exam 2: Modules, State Management & Maintaining Infrastructure

**Difficulty:** Advanced practice for the 004 objectives. Use the scenario’s constraints to distinguish plausible answers.
**Format:** 25 questions · multiple choice, multiple answer ("Select TWO") and true/false
**Time Allowed:** 30 minutes
**Passing Target:** 20 / 25 (80%)
**Objectives:** 5a–5d ×8 · 6a–6d ×10 · 7a–7c ×7 (Terraform 1.12)

**How to use:** Answer all 25 questions before opening the answer key at the end. Mark every question you guessed, and read the explanation for it even if you got it right.

---

## Question 1 (Objective 5a)

The public registry module `terraform-aws-modules/iam/aws` ships several submodules in its `modules/` directory. A team needs the `iam-role-for-service-accounts-eks` submodule from any 5.x release.

**Which `module` block arguments retrieve it?**

- A. `source = "terraform-aws-modules/iam/aws//modules/iam-role-for-service-accounts-eks"` and `version = "~> 5.0"`
- B. `source = "terraform-aws-modules/iam/aws/modules/iam-role-for-service-accounts-eks"` and `version = "~> 5.0"`
- C. `source = "terraform-aws-modules/iam/aws?ref=v5.0.0//modules/iam-role-for-service-accounts-eks"`
- D. `source = "terraform-aws-modules/iam/aws"` with `version = "~> 5.0"`, using the package root as the module

---

## Question 2 (Objective 5a)

A root module contains:

```hcl
module "network" {
  source = "modules/network"
}
```

The directory `modules/network` exists next to `main.tf`. `terraform init` fails with `Invalid module source address`.

**Which change fixes the error?**

- A. Add `version = "1.0.0"`, so that Terraform knows the module is versioned locally
- B. Run `terraform get` before `terraform init`, so the local module is downloaded first
- C. Change the source to `"./modules/network"`, so that Terraform treats it as a local path
- D. Rename the directory to `terraform-local-network` to match the module naming convention

---

## Question 3 (Objective 5b)

The root module defines:

```hcl
locals {
  common_tags = { CostCenter = "fin-204", Owner = "platform" }
}
```

Resources inside the child module `./modules/storage` set `tags = local.common_tags`. Running `terraform validate` reports `Reference to undeclared local value` in the child module.

**Which change gives the child module the tags?**

- A. Move the root's `locals` block into a file named `locals.tf`, which child modules also load
- B. Declare `variable "tags"` in the child, pass `tags = local.common_tags` from the module block, and use `var.tags`
- C. Add `output "common_tags"` to the root module, so the child can read `module.root.common_tags`
- D. Run `terraform init` again, so the child module is reloaded with the root's local values in scope

---

## Question 4 (Objective 5b)

```hcl
provider "aws" {
  region = "us-east-1"
}

provider "aws" {
  alias  = "dr"
  region = "us-west-2"
}

module "dr_bucket" {
  source = "./modules/bucket"
}
```

The child module creates an `aws_s3_bucket` and contains no provider blocks. The first apply has not run. The bucket must be created in `us-west-2`.

**Which change places the bucket in `us-west-2`?**

- A. Add an output in the child exposing the region of its inherited AWS configuration
- B. Add `configuration_aliases = [aws.dr]` to the child’s AWS requirement without changing the call
- C. None; a child module always uses the root's default provider configuration
- D. Add `providers = { aws = aws.dr }` to the `module "dr_bucket"` block

---

## Question 5 (Objective 5c)

```hcl
module "monitoring" {
  source = "./modules/monitoring"
  count  = var.enable_monitoring ? 1 : 0
}

output "alerts_topic_arn" {
  value = module.monitoring[0].topic_arn
}
```

With `enable_monitoring = false`, planning fails with `Invalid index`. The output must be the topic ARN as a string when monitoring is enabled and `null` when it is not, and it must never be a list.

**Which `value` expression meets the requirement?**

- A. `module.monitoring.topic_arn`
- B. `module.monitoring[*].topic_arn`
- C. `one(module.monitoring[*].topic_arn)`
- D. `try(module.monitoring[0].topic_arn, [])`

---

## Question 6 (Objective 5c)

A root module calls a storage module once per tenant with `for_each = var.tenants`. The map keys are stable tenant IDs. Each value is an object with a changeable `bucket_name` attribute. The child expects a string named `name`.

**Which argument passes the desired bucket name while retaining the existing module instance keys?**

- A. `name = each.value.bucket_name`
- B. `name = each.key`
- C. `name = var.tenants[each.value.bucket_name].bucket_name`
- D. `name = each.value`

---

## Question 7 (Objective 5d)

A root module uses a registry module with `version = "~> 3.2"`, and release 3.2.0 is installed. Release 3.4.1 has just been published. The team's policy is that provider versions in `.terraform.lock.hcl` change only in dedicated pull requests.

**Which command installs the newest matching module release without changing any provider selection?**

- A. `terraform init -upgrade`
- B. `terraform init`
- C. Delete `.terraform.lock.hcl`, then `terraform init`
- D. `terraform get -update`

---

## Question 8 (Objective 5d)

A team tries to publish its public GitHub repository `aws-vpc-module` to the public Terraform Registry, and the registry rejects it. The repository's only tags are `release-june` and `release-july`.

**Which change publishes versions that consumers can pin?**

- A. Rename the repository to `terraform-vpc-aws` and tag releases `1.0` and `1.1`
- B. Rename the repository to `terraform-aws-vpc` and tag releases `v1.0.0` and `v1.1.0`
- C. Keep the name, and add a `version` argument to every `module` block that uses it
- D. Rename it to `terraform-aws-vpc` and keep the tags, since versions come from tag dates

---

## Question 9 (Objective 6a)

A build host runs two jobs at the same time in the same working directory. The configuration has no `backend` block, so it uses the default local backend.

**True or False:** The local backend locks the state file, so the second job cannot acquire the state lock while the first job's apply is running.

- A. True
- B. False

---

## Question 10 (Objective 6a)

A team uses CLI workspaces named `default`, `dev`, and `prod` with the local backend and its default paths.

**Which TWO statements are true? (Select TWO)**

- A. The `default` workspace's state is the file `terraform.tfstate` in the working directory
- B. Each workspace can be pointed at a different backend type with `terraform workspace select`
- C. `terraform workspace new prod` copies the current workspace's state into the new workspace
- D. The `prod` workspace's state is stored at `terraform.tfstate.d/prod/terraform.tfstate`
- E. `terraform.workspace` evaluates to `default` in every workspace unless `TF_WORKSPACE` is set

---

## Question 11 (Objective 6b)

A platform team audits four configurations, each using a different backend with only the required settings.

**Which backend stores state remotely but does NOT lock it unless an additional argument is set?**

- A. `gcs`
- B. `azurerm`
- C. `s3`
- D. HCP Terraform (`cloud` block)

---

## Question 12 (Objective 6b)

A CI runner lost power during `terraform apply`. Every later run fails with `Error acquiring the state lock`, showing `ID: 3f8a6c1e-9b2d-4c7a-8e15-2d6f0b9a4c71`. The team has confirmed that no Terraform process is still running.

**What does `terraform force-unlock 3f8a6c1e-9b2d-4c7a-8e15-2d6f0b9a4c71` do?**

- A. Deletes the lock with that ID from the backend, without changing the state or stopping any process
- B. Stops the process that holds the lock and rolls back the changes that process already made
- C. Restores the state to the last version that was written before the lock was acquired
- D. Clears every lock in the backend; the ID only selects which workspace's runs to restart

---

## Question 13 (Objective 6c)

An automated job is moving 40 configurations from the state bucket `old-tf-state` to `acme-tf-state-prod`. For each configuration it edits the `backend "s3"` block and runs `terraform init -migrate-state`. The job hangs at `Do you want to copy existing state to the new backend?`, and no human is available to answer.

**Which command copies the state without prompting?**

- A. `terraform init -reconfigure`
- B. `terraform init -migrate-state -input=false`
- C. `terraform init -migrate-state -lock-timeout=10m`
- D. `terraform init -migrate-state -force-copy`

---

## Question 14 (Objective 6c)

The S3 backend needs an environment-specific bucket name and temporary AWS credentials. Both must stay out of Git, and the credentials must also stay out of saved plan files.

**Which TWO methods are supported? (Select TWO)**

- A. Put the access key in `var.backend_access_key`, and set it with `TF_VAR_backend_access_key`
- B. Let the backend use standard AWS credential sources, such as `AWS_PROFILE` or an instance role
- C. Read the key from Secrets Manager with a data source that the `backend` block references
- D. Reference `local.backend_key`, computed from a map of environment-specific values
- E. Supply only the bucket name from an untracked `-backend-config` file at initialization

---

## Question 15 (Objective 6c)

The network configuration calls `module "vpc"`, which declares `output "vpc_id"`. The network root module itself declares no outputs. The application configuration reads:

```hcl
subnet_vpc = data.terraform_remote_state.network.outputs.vpc_id
```

Planning fails with `Unsupported attribute`. The application must use the real VPC ID.

**Which change fixes it?**

- A. Read `outputs.module.vpc.vpc_id`, which addresses the child module's output stored in remote state
- B. Add `output "vpc_id" { value = module.vpc.vpc_id }` to the network root module and apply it
- C. Add `defaults = { vpc_id = "" }` to the data source, so that the missing output resolves
- D. Run `terraform refresh` in the network configuration, which copies module outputs to the root

---

## Question 16 (Objective 6d)

Someone deleted the queue managed as `aws_sqs_queue.events` in the AWS console. `terraform plan -refresh-only` reports that the queue has been deleted outside Terraform, and an engineer approves `terraform apply -refresh-only`. The configuration is unchanged.

**What does the next normal `terraform plan` propose?**

- A. Nothing, because the refresh-only apply made the deletion the new desired state
- B. An error, because state and configuration disagree until the queue is imported
- C. Creating the queue, because the configuration still declares `aws_sqs_queue.events`
- D. Removing the queue's resource block, so the configuration matches the new state

---

## Question 17 (Objective 6d)

A root module renames `module "web"` to `module "frontend"` (same source, 14 resources inside). No resource may be destroyed or recreated, and the team wants the least effort.

**Which change accomplishes this?**

- A. In the root module, add a `moved` block from `module.web` to `module.frontend`
- B. In the child module: one `moved` block per resource, each moving `aws_x.name` to `aws_x.name`
- C. Run `terraform init -upgrade` so Terraform installs the module under its new name
- D. A `removed` block with `destroy = false` for `module.web`, plus 14 `import` blocks for `module.frontend`

---

## Question 18 (Objective 6d)

The S3 bucket `aws_s3_bucket.archive` must leave Terraform management but keep existing in AWS. The engineer will delete its `resource` block in either case.

**Which TWO additions make Terraform forget the bucket without deleting it? (Select TWO)**

- A. Nothing; deleting the `resource` block is enough on its own
- B. Run `terraform state rm aws_s3_bucket.archive` before the next apply
- C. Add `lifecycle { prevent_destroy = true }` to the block before deleting it
- D. Add a `removed` block for `aws_s3_bucket.archive` with `lifecycle { destroy = false }`
- E. Run `terraform apply -refresh-only` after deleting the block

---

## Question 19 (Objective 7a)

An engineer imports an existing subnet association managed by `aws_route_table_association` with an `import` block, using the association ID `rtbassoc-0a1b2c3d4e5f67890` as the `id`. The provider rejects the plan, saying the import ID has an unexpected format.

**Where is the correct `id` format documented?**

- A. Nowhere; every provider accepts the object's ARN as the import ID for every resource type
- B. In `terraform state show` output for a similar resource, whose `id` attribute is the import ID
- C. In the object's `Name` tag, because providers look imported objects up by their name
- D. In the Import section of that resource type's documentation in the provider's registry docs

---

## Question 20 (Objective 7a)

An engineer runs `terraform import aws_instance.bastion i-0a1b2c3d4e5f67890`. It fails with `resource address "aws_instance.bastion" does not exist in the configuration`.

**What must the engineer do?**

- A. Run `terraform init -upgrade`, so the provider can create the missing import target
- B. Write a `resource "aws_instance" "bastion"` block first, then run the command again
- C. Add `-generate-config-out=bastion.tf` to the `terraform import` command line
- D. Pass the instance's ARN instead of its ID, so Terraform can derive the configuration

---

## Question 21 (Objective 7a)

```hcl
variable "legacy_sgs" {
  default = {
    web   = "sg-0111111111111111a"
    db    = "sg-0222222222222222b"
    cache = "sg-0333333333333333c"
  }
}

resource "aws_security_group" "legacy" {
  for_each = var.legacy_sgs
  # arguments written to match each existing group
}
```

All three groups must be imported through one reviewable plan.

**Which `import` block does this?**

- A. One block with `to = aws_security_group.legacy` and `id = var.legacy_sgs`
- B. One block with `for_each = var.legacy_sgs`, targeting `legacy[each.value]` using the import ID `each.key`
- C. One block with `for_each = var.legacy_sgs`, targeting `aws_security_group.legacy[each.key]` using ID `each.value`
- D. One block targeting `aws_security_group.legacy[*]` with `id = values(var.legacy_sgs)`

---

## Question 22 (Objective 7b)

A service exports the current workspace state to a restricted audit directory. It must preserve the state format accepted by `terraform state push`.

**True or False:** The JSON produced by `terraform show -json` is suitable for this export because it can be passed directly to `terraform state push`.

- A. True
- B. False

---

## Question 23 (Objective 7b)

An engineer needs a read-only inventory before refactoring the network module.

**Which command lists every resource address inside `module.network`, including those in modules nested within it?**

- A. `terraform state show module.network`
- B. `terraform output module.network`
- C. `terraform state pull module.network`
- D. `terraform state list module.network`

---

## Question 24 (Objective 7c)

A developer investigates two consecutive failures. Both runs use `TF_LOG=DEBUG` and the same `TF_LOG_PATH`. The second file contains diagnostics from both runs. The team needs a separate log per run without altering normal command output.

**Which change meets the requirement?**

- A. Add `-no-color` to each plan and retain the shared log path
- B. Give each run its own log filename in `TF_LOG_PATH`
- C. Switch `TF_LOG` to `JSON` and retain the shared log path
- D. Replace `TF_LOG` with `TF_LOG_CORE` and retain the shared log path

---

## Question 25 (Objective 7c)

A provider maintainer requests a bug report at maximum verbosity. The operator also needs the available levels in order so the next run can produce less output.

**Which list orders the `TF_LOG` levels from MOST to LEAST verbose?**

- A. `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR`
- B. `DEBUG`, `TRACE`, `INFO`, `WARN`, `ERROR`
- C. `TRACE`, `INFO`, `DEBUG`, `WARN`, `ERROR`
- D. `ERROR`, `WARN`, `INFO`, `DEBUG`, `TRACE`

---

## Answer Key & Detailed Explanations

| Q | Answer | Objective | | Q | Answer | Objective |
|---|---|---|---|---|---|---|
| 1 | A | 5a | | 14 | B, E | 6c |
| 2 | C | 5a | | 15 | B | 6c |
| 3 | B | 5b | | 16 | C | 6d |
| 4 | D | 5b | | 17 | A | 6d |
| 5 | C | 5c | | 18 | B, D | 6d |
| 6 | A | 5c | | 19 | D | 7a |
| 7 | D | 5d | | 20 | B | 7a |
| 8 | B | 5d | | 21 | C | 7a |
| 9 | A (True) | 6a | | 22 | B (False) | 7b |
| 10 | A, D | 6a | | 23 | D | 7b |
| 11 | C | 6b | | 24 | B | 7c |
| 12 | A | 6b | | 25 | A | 7c |
| 13 | D | 6c | | | | |

---

### Question 1 — Answer: A

**Why A is correct:** How do you point at a folder inside a module package? With the double slash: `<package>//<subdirectory>`. For a registry package, the part before `//` is a normal registry address, so the `version` argument still applies. Terraform downloads the matching 5.x release and uses `modules/iam-role-for-service-accounts-eks` as the module root.

**Why the others are wrong:**
- **B.** Without `//`, the extra path segments make the string an invalid registry address.
- **C.** `?ref=` is a Git feature, and query arguments must come after the subdirectory.
- **D.** The package root and the requested subdirectory are separate modules. Calling the root does not select the EKS submodule.

---

### Question 2 — Answer: C

**Why C is correct:** How does Terraform tell a local path from a registry address? By the prefix: local paths must start with `./` or `../`. `modules/network` looks like a (malformed) remote address, so `init` rejects it and suggests `./modules/network`. Local modules are then read in place, not copied.

**Why the others are wrong:**
- **A.** `version` applies only to registry sources. On a local path it causes an error of its own.
- **B.** `terraform get` parses the same source address and fails the same way.
- **D.** Directory names don't matter. The `terraform-<PROVIDER>-<NAME>` convention is for registry repositories.

---

### Question 3 — Answer: B

**Why B is correct:** Do child modules share the caller's `local`, `var`, or `data` namespace? No. Every module is its own scope, and data enters a child only through its declared input variables. Declaring `variable "tags"` in the child and passing `tags = local.common_tags` in the module block is the supported interface.

**Why the others are wrong:**
- **A.** File names have no effect on scope. All `.tf` files in a directory form one module.
- **C.** There is no `module.root` reference, and a child can never read its caller's outputs.
- **D.** Re-initializing doesn't change scoping rules.

---

### Question 4 — Answer: D

**Why D is correct:** Which provider configurations does a child module receive? Default (unaliased) configurations are passed implicitly; any other configuration must be passed with the `providers` map. `providers = { aws = aws.dr }` makes `aws.dr` the child's default `aws` configuration, so every AWS resource in that module instance uses `us-west-2`.

**Why the others are wrong:**
- **A.** An output can report the effective region. It cannot change the provider binding.
- **B.** Declaring an expected alias requires the caller to pass it. The declaration alone does not bind the child’s default AWS provider to the root’s dr instance.
- **C.** The `providers` argument exists precisely to override that default.

---

### Question 5 — Answer: C

**Why C is correct:** What is `module.monitoring` when `count` is used? A list of module instances, empty when `count = 0`. The splat `module.monitoring[*].topic_arn` turns it into a list with zero or one ARN, and `one()` converts that into `null` or the single string, exactly as required.

**Why the others are wrong:**
- **A.** A module with `count` must be referenced by index, so the plain reference is invalid.
- **B.** The splat returns a list, which the requirement forbids.
- **D.** The fallback `[]` is a list, so the disabled case returns an empty list instead of `null`.

---

### Question 6 — Answer: A

**Why A is correct:** What does each map entry contain? The key identifies the module instance. Its value contains the child inputs, so selecting the attribute passes the string without changing the instance address.

**Why the others are wrong:**
- **B.** This passes the stable tenant ID, which is independent of the requested bucket name.
- **C.** The map is indexed by tenant ID. A bucket name is not its key.
- **D.** The entire object cannot satisfy the child’s string input.

---

### Question 7 — Answer: D

**Why D is correct:** Which command updates modules and only modules? `terraform get -update` checks already-installed modules for newer releases that satisfy their constraints and downloads them. It never touches providers or the lock file. Review the plan afterwards for changes the new module release introduces.

**Why the others are wrong:**
- **A.** `init -upgrade` also upgrades every provider to the newest allowed version and rewrites the lock file, which the policy forbids.
- **B.** A plain `init` keeps an installed module that still satisfies its constraint (3.2.0).
- **C.** Deleting the lock file makes Terraform choose providers again, which the policy forbids. It doesn't even upgrade the module, because modules are not recorded in the lock file and the installed 3.2.0 still satisfies the constraint.

---

### Question 8 — Answer: B

**Why B is correct:** What does a registry need from a module repository? A name in the form `terraform-<PROVIDER>-<NAME>` (here `terraform-aws-vpc`, so consumers use `<namespace>/vpc/aws`), and releases as semantic-version tags such as `v1.0.0` or `1.0.0`. Each valid tag becomes a version that consumers can pin with `version`.

**Why the others are wrong:**
- **A.** The provider comes first in the name (`terraform-aws-vpc`), and versions need all three parts.
- **C.** Consumers can only pin versions that the registry has published.
- **D.** Versions come from semantic-version tags, not tag dates.

---

### Question 9 — Answer: A (True)

**Why A is correct:** Does the local backend lock? Yes. It uses the operating system's file-locking APIs, so a second process on the same machine fails with `Error acquiring the state lock` while the first holds it. Jobs using separate local disks have separate state files and locks. A shared remote backend can coordinate those jobs.

**Why the others are wrong:**
- **B.** Both jobs use the same host and state file. The local backend uses the operating system’s lock for that file.

---

### Question 10 — Answers: A, D

**Why A and D are correct:** Where does the local backend put each workspace? The `default` workspace keeps the classic `terraform.tfstate`. Every other workspace gets `terraform.tfstate.d/<name>/terraform.tfstate`. Inside configuration, `terraform.workspace` returns the current workspace's name.

**Why the others are wrong:**
- **B.** All workspaces of a working directory share one backend configuration; workspaces only select different state instances.
- **C.** A new workspace starts with empty state.
- **E.** `terraform.workspace` reflects whichever workspace is selected. `TF_WORKSPACE` is simply another way to select one.

---

### Question 11 — Answer: C

**Why C is correct:** Which backend's locking is opt-in? The S3 backend's. `use_lockfile` defaults to `false`, so a minimal `backend "s3"` block stores state without locking. Set `use_lockfile = true` for S3-native locking (the DynamoDB option is deprecated). GCS, Azure Storage (blob leases), and HCP Terraform lock by default.

**Why the others are wrong:**
- **A.** The `gcs` backend locks natively.
- **B.** The `azurerm` backend locks with blob leases by default.
- **D.** HCP Terraform locks the workspace during every run automatically.

---

### Question 12 — Answer: A

**Why A is correct:** What does `force-unlock` touch? Only the lock record. It needs the exact lock ID from the error message, it never modifies state, and it doesn't know or care whether a process is still running. That's why HashiCorp says to use it only when you are certain that no other run is active, since unlocking a live run invites concurrent writes.

**Why the others are wrong:**
- **B.** Terraform has no rollback, and `force-unlock` cannot reach another machine's process.
- **C.** State is untouched. Restoring old versions is a backend feature, such as S3 versioning.
- **D.** It removes one lock, identified by the ID you supply.

---

### Question 13 — Answer: D

**Why D is correct:** Which flag answers the migration prompt? `-force-copy` suppresses the prompts about copying state and answers "yes", so `init -migrate-state -force-copy` copies the state into the new bucket non-interactively. Afterwards, run `terraform plan` in each configuration and expect no changes.

**Why the others are wrong:**
- **A.** `-reconfigure` skips the migration, so the destination uses whatever state it already contains.
- **B.** With input disabled, Terraform cannot ask the question, so the migration fails instead of copying.
- **C.** A lock timeout governs how long Terraform waits for state locking. It cannot answer the migration prompt.

---

### Question 14 — Answers: B, E

**Why B and E are correct:** Which values can reach a backend? Values in the `backend` block itself, values supplied with `-backend-config` at init time (a file kept out of version control, or `key=value` pairs), and the backend's own environment and credential sources. Use the AWS credential chain for secrets and the partial backend file for the bucket name. Credentials passed through `-backend-config` can be copied into backend metadata and saved plans.

**Why the others are wrong:**
- **A.** Backend blocks cannot reference variables, however they are set.
- **C.** Data sources cannot be referenced either; the backend is configured before anything is evaluated.
- **D.** Locals are rejected for the same reason (`Variables not allowed`).

---

### Question 15 — Answer: B

**Why B is correct:** What does `terraform_remote_state` expose? Only the target configuration's *root-module* outputs. A child module's output stays internal unless the root re-exports it. After the network configuration adds the root output and applies, the application reads `outputs.vpc_id`.

**Why the others are wrong:**
- **A.** Child module outputs are not exposed through `outputs` under any address.
- **C.** `defaults` exists, but it would hand the application an empty string instead of the real VPC ID.
- **D.** A refresh updates state from real objects. It doesn't create root outputs that the configuration doesn't declare.

---

### Question 16 — Answer: C

**Why C is correct:** What did the refresh-only apply change? Only the state: it recorded that the queue no longer exists. The configuration still declares `aws_sqs_queue.events`, so the next normal plan compares configuration with reality and proposes creating the queue. Refresh-only mode never changes your desired state; only editing the configuration does.

**Why the others are wrong:**
- **A.** Desired state lives in the configuration, which still declares the queue.
- **B.** A missing object is an ordinary situation: Terraform plans to create it.
- **D.** Terraform never edits configuration files.

---

### Question 17 — Answer: A

**Why A is correct:** Can a `moved` block move a whole module call? Yes. A move from `module.web` to `module.frontend` in the calling module re-addresses all 14 resources at once. The plan shows each one as moved, and nothing is replaced.

**Why the others are wrong:**
- **B.** Inside the child, addresses are relative to the module, so `from` and `to` would be the same address. Terraform rejects that as a `Redundant move statement`. The rename happened in the caller, so the `moved` block belongs there.
- **C.** Reinstalling a module doesn't change resource addresses in state.
- **D.** It could work, but it is far more effort (14 import IDs to find) and more error-prone than one `moved` block.

---

### Question 18 — Answers: B, D

**Why B and D are correct:** How do you make Terraform forget an object? Imperatively, with `terraform state rm` (immediate, no plan), or declaratively, with a `removed` block that sets `lifecycle { destroy = false }` (reviewed, and applied during the next apply). Either way the real bucket keeps existing and is no longer managed.

**Why the others are wrong:**
- **A.** Deleting the block alone makes Terraform plan to destroy the bucket.
- **C.** `prevent_destroy` lives in the block being deleted, so its protection disappears with it.
- **E.** A refresh-only apply doesn't act on configuration changes, and the next normal apply still plans the destroy.

---

### Question 19 — Answer: D

**Why D is correct:** Who defines what an import ID looks like? Each provider, for each resource type. The registry documentation page for the resource has an "Import" section showing the expected `id`. For the subnet association in this question it is `<subnet-id>/<route-table-id>`, which is not the association ID.

**Why the others are wrong:**
- **A.** Formats vary: IDs, names, ARNs, and composite strings are all used.
- **B.** A resource's `id` attribute is not necessarily its import ID, as this resource type shows.
- **C.** Providers don't import by tag.

---

### Question 20 — Answer: B

**Why B is correct:** Why does the command need configuration? The legacy `terraform import` command attaches the remote object to an *existing* resource address in the configuration, and it can't invent one. Write the `resource` block (a skeleton is enough), run the import (which writes state immediately), then complete the arguments until `terraform plan` shows no changes.

**Why the others are wrong:**
- **A.** Upgrading providers does nothing for a missing configuration block.
- **C.** `-generate-config-out` is a `terraform plan` option that works with `import` blocks, not with the `import` command.
- **D.** The resource type defines the ID format, and the missing block is the actual problem.

---

### Question 21 — Answer: C

**Why C is correct:** How do you import many instances declaratively? `import` blocks support `for_each` (Terraform 1.7 and later). Iterating over the same map that drives the resource lets each key import its group into `aws_security_group.legacy[each.key]`, all in one plan.

**Why the others are wrong:**
- **A.** One `import` block without `for_each` imports exactly one object into one instance address.
- **B.** This swaps the names and the remote IDs. There is no resource instance keyed by a security group ID in this configuration.
- **D.** A splat cannot be an import target. Each target must be a single instance address.

---

### Question 22 — Answer: B (False)

**Why B is correct:** Which representation does `state push` accept? It reads Terraform’s native state file format. Use `terraform state pull` to export that representation from the backend.

**Why the others are wrong:**
- **A.** `show -json` produces a documented representation for external readers. Valid JSON alone does not make that representation a Terraform state file.

---

### Question 23 — Answer: D

**Why D is correct:** How do you filter a state listing? `terraform state list` takes optional address prefixes. `module.network` matches every resource in that module, including resources in modules nested within it, such as `module.network.module.subnets.aws_subnet.private[0]`.

**Why the others are wrong:**
- **A.** `state show` displays one resource instance and cannot take a module address.
- **B.** `terraform output` reads root output names, not module addresses.
- **C.** `state pull` takes no address. It always prints the entire raw state.

---

### Question 24 — Answer: B

**Why B is correct:** What happens when the named log file already exists? Terraform appends to it. A distinct path per run keeps records separate without redirecting stdout.

**Why the others are wrong:**
- **A.** Removing display color does not change where diagnostics are appended.
- **C.** JSON changes log encoding and verbosity, not the destination.
- **D.** Selecting Core limits which components write logs. Both runs still append to the same file.

---

### Question 25 — Answer: A

**Why A is correct:** Which setting reveals the lowest-level diagnostics? TRACE. From most to least verbose, the levels are `TRACE` > `DEBUG` > `INFO` > `WARN` > `ERROR`. `TRACE` is the level HashiCorp asks for in bug reports. `TF_LOG=JSON` is a special setting that logs at `TRACE` with JSON encoding.

**Why the others are wrong:**
- **B.** `TRACE` is more verbose than `DEBUG`, not less.
- **C.** `DEBUG` is more verbose than `INFO`.
- **D.** That is the same list in reverse, from least to most verbose.
