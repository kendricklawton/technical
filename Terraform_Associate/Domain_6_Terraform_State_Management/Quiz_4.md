# Domain 6 — Quiz 4: Terraform State Management

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 11 exam-style questions (7 multiple choice · 2 multiple answer · 2 true/false) · about 1 minute each · answers hidden · full distractor analysis

---

### Question 1 (Objective 6a)

The `feature-x` workspace is selected, and an engineer runs `terraform workspace delete feature-x`.

**What happens?**

- **A.** Terraform deletes the workspace and switches to `default`
- **B.** Terraform refuses, because the selected workspace cannot be deleted
- **C.** Terraform destroys the workspace's resources, then deletes the workspace
- **D.** Terraform deletes the workspace's state but keeps its name in the workspace list

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which workspaces cannot be deleted? The one that is selected, and `default`. Select another workspace first. If the workspace still tracks resources, `delete` also refuses unless you add `-force`, and even then it destroys nothing: the resources keep running without being tracked, so destroy them first if they should go.

#### Distractor Analysis
- **Why A is incorrect**: Terraform does not switch workspaces for you. It reports that you cannot delete the currently active workspace.
- **Why C is incorrect**: `workspace delete` never destroys infrastructure.
- **Why D is incorrect**: Deleting a workspace removes its state and its name together, and here nothing is deleted.
</details>

---

### Question 2 (Objective 6b)

Two engineers work in the same configuration and workspace. One applies a change to a DNS record. At the same moment, the other applies a change to an unrelated S3 bucket. The backend supports locking.

**What happens to the second apply?**

- **A.** It succeeds, because the two changes touch different resources
- **B.** It succeeds, and Terraform merges both changes into the state afterwards
- **C.** It fails to acquire the state lock, unless `-lock-timeout` lets it wait
- **D.** It applies its change but skips writing the state, to avoid a conflict

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
What does a state lock cover? The whole state, not individual resources. The first apply holds the lock until it finishes, so the second cannot get it, however unrelated its change is. Without `-lock-timeout`, it fails at once with `Error acquiring the state lock`. With it, Terraform keeps retrying until the lock is free or the timeout ends.

#### Distractor Analysis
- **Why A is incorrect**: Terraform does not lock per resource, so unrelated changes still compete for the same lock.
- **Why B is incorrect**: Terraform never merges concurrent writes. Locking exists to prevent them.
- **Why D is incorrect**: Terraform never applies changes without recording them. A run that cannot lock the state does not start.
</details>

---

### Question 3 (Objective 6c)

An `s3` backend sets `bucket = "acme-tf-state"` and `key = "app/terraform.tfstate"`, with no other path settings. The `staging` CLI workspace is selected, and an engineer runs `terraform apply`.

**Where in the bucket is the `staging` workspace's state stored?**

- **A.** `app/terraform.tfstate`, in a section of the default workspace's state
- **B.** `app/staging/terraform.tfstate`
- **C.** `env:/staging/app/terraform.tfstate`
- **D.** `staging/app/terraform.tfstate`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
How does the `s3` backend store non-default workspaces? At `<workspace_key_prefix>/<workspace_name>/<key>`, and the prefix defaults to `env:`. So `staging` uses `env:/staging/app/terraform.tfstate`, while the `default` workspace keeps `app/terraform.tfstate`. IAM policies for the backend must cover these prefixed keys too.

#### Distractor Analysis
- **Why A is incorrect**: Every workspace has its own state object. States are never stored as sections of one file.
- **Why B is incorrect**: The workspace name goes in front of the key, after the prefix, not inside the key's path.
- **Why D is incorrect**: The path starts with the prefix, which is `env:` unless `workspace_key_prefix` changes it.
</details>

---

### Question 4 (Objective 6d)

`aws_instance.web` uses `count = 3`. You rename the block to `aws_instance.app` and add a `moved` block with `from = aws_instance.web` and `to = aws_instance.app`.

**What does the plan show?**

- **A.** All three instances move to `aws_instance.app[0]` through `aws_instance.app[2]`, with no replacement
- **B.** Only instance 0 moves, and instances 1 and 2 are replaced
- **C.** An error, because a `moved` block for a resource that uses `count` must list each index
- **D.** All three instances are replaced, because `moved` blocks work only on resources without `count`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What does a `moved` block without an index cover? Every instance of the resource. Each index moves to the same index under the new name, so the plan reports three moves and no infrastructure changes. You need indexed addresses only to move individual instances, for example when changing indexes into keys.

#### Distractor Analysis
- **Why B is incorrect**: An address without an index refers to the whole resource, so every instance moves.
- **Why C is incorrect**: The whole-resource address is valid and moves all instances at once.
- **Why D is incorrect**: `moved` blocks work with `count` and `for_each` resources.
</details>

---

### Question 5 (Objective 6c)

**True or False:** Values passed to `terraform init` with `-backend-config` can be saved in `.terraform/terraform.tfstate` and in saved plan files.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
Where does Terraform keep backend settings? In `.terraform/terraform.tfstate` in the working directory, and saved plans include them so that `apply` can use the same backend. Passing secrets this way leaves copies on disk and in CI artifacts, so supply secrets through the backend's environment variables or credential chain instead.

#### Distractor Analysis
- **Why B (False) is incorrect**: Partial configuration keeps values out of `.tf` files, but Terraform still persists the backend settings it was given.
</details>

---

### Question 6 (Objective 6a)

A configuration uses the local backend, and its state must be kept in `../state/network.tfstate` instead of the working directory.

**Which configuration does this?**

- **A.** A `backend "local"` block with `path = "../state/network.tfstate"`
- **B.** Setting the environment variable `TF_DATA_DIR=../state`
- **C.** A `backend "local"` block with `workspace_dir = "../state/network.tfstate"`
- **D.** Adding `state_path = "../state/network.tfstate"` to the `terraform` block

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
How do you move the local backend's state file? Declare the `local` backend explicitly and set `path`. Run `terraform init` after adding the block, and it offers to copy any existing state to the new location.

#### Distractor Analysis
- **Why B is incorrect**: `TF_DATA_DIR` moves the `.terraform` directory, which holds providers, modules and backend settings, not the state.
- **Why C is incorrect**: `workspace_dir` sets where the state of non-default workspaces is kept, `terraform.tfstate.d` by default. It does not move the default workspace's file.
- **Why D is incorrect**: The `terraform` block has no `state_path` setting.
</details>

---

### Question 7 (Objective 6d)

`module "legacy"` uses `for_each` with the keys `a` and `b`. To stop managing all of its resources without destroying them, the team deletes the module block and adds a `removed` block with `lifecycle { destroy = false }`.

**Which `from` address does the `removed` block use?**

- **A.** `from = module.legacy["a"]`, in one `removed` block per key
- **B.** `from = module.legacy[*]`
- **C.** `from = "module.legacy"`
- **D.** `from = module.legacy`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What can a `removed` block name? A resource or a module call, without instance keys. `module.legacy` covers every instance of the module and every resource inside it, so the plan reports that all of them will no longer be managed and will not be destroyed.

#### Distractor Analysis
- **Why A is incorrect**: A `removed` block cannot name a single instance. Terraform reports `Module instance keys not allowed`.
- **Why B is incorrect**: Splat expressions are not addresses. Instances are covered by naming the module itself.
- **Why C is incorrect**: `from` takes an address, not a quoted string.
</details>

---

### Question 8 (Objective 6c)

**Which TWO are advantages of a remote backend, such as S3, over local state for a team? (Select TWO)**

- **A.** Remote state removes secrets from the state file
- **B.** Remote backends make `terraform plan` skip refreshing
- **C.** Every team member and pipeline works from one shared state
- **D.** Each team member automatically gets a private copy of the state
- **E.** With locking enabled, concurrent runs on different machines cannot both write the state

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: C, E**

#### Explanation
What does a team gain from remote state? One shared copy that every person and pipeline reads and writes, locking that works across machines, and storage features such as encryption, versioning and access control. The contents of the state, secrets included, are the same wherever it is stored.

#### Distractor Analysis
- **Why A is incorrect**: State holds the same data in any backend. Protect it with encryption and access control.
- **Why B is incorrect**: Refresh behavior does not depend on the backend.
- **Why D is incorrect**: One shared copy is the point. Private copies are what remote state avoids.
</details>

---

### Question 9 (Objective 6b)

An S3 backend sets `key = "network/terraform.tfstate"` and `use_lockfile = true`.

**Where does Terraform keep the lock during an apply?**

- **A.** In a DynamoDB table that Terraform creates automatically, named after the bucket
- **B.** In the object `network/terraform.tfstate.tflock`, in the same bucket
- **C.** In a `.terraform.tfstate.lock.info` file in the working directory
- **D.** In a `lock` attribute inside the state object

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
How does S3 native locking work? Terraform creates a lock object next to the state, with the same key plus `.tflock`, using a conditional write that fails if the object already exists. It deletes the object when the operation ends, so the credentials need permission to create and delete that key.

#### Distractor Analysis
- **Why A is incorrect**: DynamoDB locking requires a `dynamodb_table` setting and an existing table, and it is deprecated. Terraform never creates the table.
- **Why C is incorrect**: That file is how the local backend records lock details next to a local state file.
- **Why D is incorrect**: The lock is kept apart from the state, so it can be created and removed without rewriting the state.
</details>

---

### Question 10 (Objective 6d)

**True or False:** Renaming `aws_s3_bucket.logs` to `aws_s3_bucket.audit` with a `moved` block also renames the S3 bucket in AWS.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
What does a `moved` block change? Only the address under which Terraform tracks the object. The bucket's real name comes from its `bucket` argument, and the plan shows only the move. Changing `bucket` itself would force a new bucket.

#### Distractor Analysis
- **Why A (True) is incorrect**: Resource names in Terraform are labels inside the configuration. They are not the names of the real objects.
</details>

---

### Question 11 (Objective 6d)

**Which TWO statements about drift are true? (Select TWO)**

- **A.** A normal `terraform plan` refreshes first, so it reports changes made outside Terraform
- **B.** `terraform plan -refresh=false` reports drift more accurately than a normal plan
- **C.** Approving `terraform apply -refresh-only` makes later plans keep a change made in the console
- **D.** After someone changes a managed attribute in the console, a normal apply sets it back to the configured value
- **E.** The Terraform CLI checks for drift continuously in the background between runs

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, D**

#### Explanation
How does the CLI find and fix drift? Only when it runs. A normal plan refreshes state in memory, reports what changed outside Terraform, and then proposes changes that make reality match the configuration again. To keep a change made in the console permanently, change the configuration.

#### Distractor Analysis
- **Why B is incorrect**: `-refresh=false` skips refreshing, so the plan cannot see drift at all.
- **Why C is incorrect**: A refresh-only apply updates state only. The next normal plan still compares against the configuration and proposes reverting the change.
- **Why E is incorrect**: The CLI does nothing between runs. Continuous drift detection is an HCP Terraform feature.
</details>

---
