# Domain 6 — Quiz 2: Terraform State Management

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 11 exam-style questions (7 multiple choice · 2 multiple answer · 2 true/false) · about 1 minute each · answers hidden · full distractor analysis

---

### Question 1 (Objective 6a)

A small project stores its state with the `s3` backend. The team wants to keep the state in a local `terraform.tfstate` file from now on, and every resource must stay tracked.

**What should they do?**

- **A.** Keep the `backend` block and run `terraform state pull > terraform.tfstate`
- **B.** Delete the `backend` block and run `terraform plan`, which copies the state back automatically
- **C.** Delete the `backend` block and run `terraform init -migrate-state`
- **D.** Delete the `backend` block and run `terraform init -reconfigure`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
How do you stop using a backend? Remove the `backend` block, because no block means the local backend, and then run `terraform init -migrate-state`. Terraform sees that the backend has been unset, offers to copy the existing state, and reports `Successfully unset the backend "s3". Terraform will now operate locally.`. The resources stay tracked in the new `terraform.tfstate`.

#### Distractor Analysis
- **Why A is incorrect**: `state pull` writes a copy, but with the `backend` block still in place, Terraform keeps using the state in S3 and ignores the local file.
- **Why B is incorrect**: Once the block is removed, `terraform plan` stops with `Backend initialization required`, because a backend change must go through `terraform init`.
- **Why D is incorrect**: `-reconfigure` ignores the existing state. Terraform starts with an empty local state, and the next plan proposes to create every resource again.
</details>

---

### Question 2 (Objective 6b)

An S3 backend uses `key = "app/terraform.tfstate"` and `use_lockfile = true`. The CI role may get, put and delete only the object `app/terraform.tfstate`.

**What happens when the CI job runs `terraform plan`?**

- **A.** It runs without a lock, because Terraform skips locking when it cannot write a lock
- **B.** It succeeds, because the lock is stored as metadata on the state object, not in a file
- **C.** It succeeds, because S3 conditional writes need permission only on the state object
- **D.** It fails to acquire the lock, because it cannot create `app/terraform.tfstate.tflock`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Where does S3 native locking write? To a separate object next to the state, with the same key plus `.tflock`. Terraform needs `s3:GetObject`, `s3:PutObject` and `s3:DeleteObject` on that lock object as well as on the state. Without them, every operation that takes the lock, including `plan`, fails with `Error acquiring the state lock`.

#### Distractor Analysis
- **Why A is incorrect**: Terraform never skips a configured lock. A lock it cannot acquire is an error, unless someone passes `-lock=false`.
- **Why B is incorrect**: The lock is a separate object, `app/terraform.tfstate.tflock`, not metadata on the state object.
- **Why C is incorrect**: The conditional write creates the lock object, so the role needs permission on that object's key too.
</details>

---

### Question 3 (Objective 6c)

```hcl
data "terraform_remote_state" "network" {
  backend = "s3"
  config = {
    bucket = "acme-tf-state"
    key    = "network/terraform.tfstate"
    region = "us-east-1"
  }
}
```

The network configuration declares a root output named `vpc_id`.

**Which expression reads it?**

- **A.** `data.terraform_remote_state.network.vpc_id`
- **B.** `data.terraform_remote_state.network.outputs.vpc_id`
- **C.** `data.terraform_remote_state.network.outputs["module.vpc.vpc_id"]`
- **D.** `data.terraform_remote_state.network.resources.aws_vpc.main.id`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Where does the data source put the other configuration's values? In its `outputs` attribute, which holds the root module outputs recorded in that state. Resources and child module outputs are not exposed.

#### Distractor Analysis
- **Why A is incorrect**: Output values are nested under `outputs`, not exposed as attributes of the data source itself.
- **Why C is incorrect**: Only root outputs are exposed. The other configuration's root module must return a child module's output first.
- **Why D is incorrect**: The data source does not expose the resources recorded in the state.
</details>

---

### Question 4 (Objective 6c)

The `network` and `app` configurations store their state in the same S3 bucket.

**Which backend setting must be different for the two configurations?**

- **A.** `region`
- **B.** `use_lockfile`
- **C.** `encrypt`
- **D.** `key`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What identifies a state in an S3 bucket? Its object key. Two configurations with the same bucket and key would read and overwrite one state, so each needs its own key, such as `network/terraform.tfstate` and `app/terraform.tfstate`. The region, encryption and locking settings can be the same.

#### Distractor Analysis
- **Why A is incorrect**: `region` is where the bucket lives, so it is the same for both.
- **Why B is incorrect**: Both should enable locking. The lock file is named after the key, so different keys already have separate locks.
- **Why C is incorrect**: Both should encrypt their state. The setting does not separate one state from another.
</details>

---

### Question 5 (Objective 6a)

**True or False:** `terraform workspace select -or-create staging` switches to `staging`, and creates it first if it does not exist yet.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
What does `-or-create` add? Without it, `terraform workspace select` fails when the workspace does not exist. With it, Terraform creates the workspace and switches to it, printing `Created and switched to workspace "staging"!`. CI scripts become simpler, because the same command works on the first run and on every later one.

#### Distractor Analysis
- **Why B (False) is incorrect**: The `-or-create` flag exists for exactly this case. It creates a missing workspace and then selects it.
</details>

---

### Question 6 (Objective 6c)

**Which TWO can be used as `backend` types in Terraform 1.12? (Select TWO)**

- **A.** `backend "dynamodb"`
- **B.** `backend "gcs"`
- **C.** `backend "vault"`
- **D.** `backend "azurerm"`
- **E.** `backend "github"`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: B, D**

#### Explanation
Which backends exist? Only the ones built into Terraform, such as `local`, `s3`, `gcs`, `azurerm`, `consul`, `http`, `kubernetes` and `pg`. Unlike providers, backends cannot be installed as plugins, so state can be stored only in a service that a built-in backend supports, or in HCP Terraform through the `cloud` block.

#### Distractor Analysis
- **Why A is incorrect**: DynamoDB was only ever a lock table for the `s3` backend, set with the now-deprecated `dynamodb_table` argument.
- **Why C is incorrect**: Vault stores secrets, not Terraform state. There is no `vault` backend.
- **Why E is incorrect**: There is no `github` backend, and a Git repository is not a supported place to store state.
</details>

---

### Question 7 (Objective 6d)

To rename `aws_instance.web` to `aws_instance.app`, an engineer adds a new `aws_instance.app` block and the block below, but forgets to delete the old `aws_instance.web` block.

```hcl
moved {
  from = aws_instance.web
  to   = aws_instance.app
}
```

**What does `terraform plan` do?**

- **A.** It fails with `Moved object still exists`, because `aws_instance.web` is still declared
- **B.** It moves the instance to `aws_instance.app` and plans a new instance for `aws_instance.web`
- **C.** It ignores the `moved` block and plans a new instance for `aws_instance.app`
- **D.** It moves the instance and then deletes the old block from the configuration

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What does a `moved` block promise? That the old address no longer exists in the configuration and its object now lives at the new address. While `aws_instance.web` is still declared, both addresses would claim the same instance, so Terraform stops with `Moved object still exists` and points at the old block. Delete the old block and plan again.

#### Distractor Analysis
- **Why B is incorrect**: Terraform does not guess. The `moved` block contradicts the configuration, so planning stops with an error.
- **Why C is incorrect**: Terraform never ignores a `moved` block. It checks the move against the configuration first.
- **Why D is incorrect**: Terraform never edits configuration files. Removing the old block is the engineer's job.
</details>

---

### Question 8 (Objective 6b)

One configuration has the CLI workspaces `dev` and `prod`, with an S3 backend and `use_lockfile = true`. Two pipelines start `terraform apply` at the same moment, one in each workspace.

**What happens?**

- **A.** The second pipeline fails with `Error acquiring the state lock`, because the configuration is locked
- **B.** Both applies run, because each workspace has its own state and its own lock
- **C.** The second pipeline waits for the first to finish, because workspaces share one lock
- **D.** Both run, but neither takes a lock, because locking applies only to the default workspace

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What does a lock protect? One state. Each workspace keeps a separate state object in the bucket, and each state has its own lock object. The `dev` and `prod` applies take different locks, so neither blocks the other. Two runs in the same workspace would still conflict.

#### Distractor Analysis
- **Why A is incorrect**: Locks belong to states, not to configurations. The two workspaces never compete for the same lock.
- **Why C is incorrect**: Workspaces do not share a lock, and Terraform waits for a lock only when `-lock-timeout` is set.
- **Why D is incorrect**: Every workspace's state is locked during an apply, not just the `default` workspace's.
</details>

---

### Question 9 (Objective 6d)

**True or False:** `terraform refresh` shows the changes it found and asks for approval before it updates state.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
What does `terraform refresh` do? It is a deprecated alias for `terraform apply -refresh-only -auto-approve`, so it writes refreshed values to state without showing them first. If the credentials point at the wrong account or region, it can record every resource as missing. Use `terraform apply -refresh-only`, which shows the changes and asks for approval.

#### Distractor Analysis
- **Why A (True) is incorrect**: The command approves its own changes automatically. That is why it is deprecated.
</details>

---

### Question 10 (Objective 6a)

A CI job must run `terraform plan` against the existing CLI workspace `staging` without running `terraform workspace select` first.

**Which approach works?**

- **A.** Set `TF_VAR_workspace=staging`
- **B.** Run `terraform plan -workspace=staging`
- **C.** Set `TF_WORKSPACE=staging`
- **D.** Add `workspace = "staging"` to the `backend` block

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
How do you select a workspace without a command? The `TF_WORKSPACE` environment variable overrides the selected workspace for that process, which suits automation. Inside the configuration, `terraform.workspace` then evaluates to `staging`.

#### Distractor Analysis
- **Why A is incorrect**: That sets an input variable named `workspace`, which has nothing to do with selecting a workspace.
- **Why B is incorrect**: `terraform plan` has no `-workspace` option.
- **Why D is incorrect**: Backend blocks have no setting that selects the current workspace.
</details>

---

### Question 11 (Objective 6d)

**Which TWO changes to a configuration make the next normal plan propose destroying an object that Terraform manages? (Select TWO)**

- **A.** Adding `lifecycle { ignore_changes = all }` to its resource block
- **B.** Deleting its resource block from the configuration
- **C.** Renaming its resource block, for example from `aws_sqs_queue.orders` to `aws_sqs_queue.checkout`
- **D.** Adding `lifecycle { prevent_destroy = true }` to its resource block
- **E.** Changing one of its tags, which the provider can update in place

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: B, C**

#### Explanation
How does Terraform match objects to the configuration? By address. An object whose address no longer appears in the configuration is planned for destruction. Deleting a block does that directly, and renaming a block makes Terraform destroy the object at the old address and create a new one at the new address. A `moved` block, or a `removed` block with `destroy = false`, avoids the destroy.

#### Distractor Analysis
- **Why A is incorrect**: `ignore_changes = all` stops Terraform from updating the object. It never causes a destroy.
- **Why D is incorrect**: `prevent_destroy` makes plans that would destroy the object fail. Adding it never plans a destroy.
- **Why E is incorrect**: An in-place update changes the existing object without destroying it.
</details>

---
