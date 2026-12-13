# Domain 6 — Quiz 1: Terraform State Management

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 11 exam-style questions (7 multiple choice · 2 multiple answer · 2 true/false) · about 1 minute each · answers hidden · full distractor analysis

---

### Question 1 (Objective 6a)

A lab uses the default local backend. An apply updated the tags on three instances in place, and then a script overwrote `terraform.tfstate` with an empty file. Nothing is under version control.

**Which file can you restore as `terraform.tfstate` so that Terraform keeps managing the three instances?**

- **A.** `.terraform/terraform.tfstate`
- **B.** `terraform.tfstate.d/default/terraform.tfstate`
- **C.** `terraform.tfstate.backup`
- **D.** `.terraform.lock.hcl`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
What does the local backend do before it overwrites state? It saves the previous snapshot as `terraform.tfstate.backup`. Because the apply only updated tags, that snapshot tracks the same three instance IDs. Copy it back to `terraform.tfstate` and run `terraform plan`, and the refresh reads the current tags from AWS. The local backend keeps only one previous snapshot. Versioned S3 storage or HCP Terraform keeps more versions for recovery.

#### Distractor Analysis
- **Why A is incorrect**: When a backend is configured, that file caches the working directory's backend settings. It never holds resource state.
- **Why B is incorrect**: The `default` workspace's state is `terraform.tfstate` itself. `terraform.tfstate.d/` holds only non-default workspaces, and it keeps no history.
- **Why D is incorrect**: The lock file records provider versions and checksums only.
</details>

---

### Question 2 (Objective 6a)

**True or False:** `terraform workspace delete -force feature-x` destroys the resources tracked by the `feature-x` workspace before it deletes the workspace.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
Does deleting a workspace ever destroy infrastructure? Never. A workspace is just a separate state. `-force` only allows deleting a workspace whose state still tracks resources, which leaves those resources running with nothing managing them. The clean sequence is `terraform destroy` while `feature-x` is selected, then `terraform workspace select default`, then `terraform workspace delete feature-x`. You cannot delete the workspace you are in, and you cannot delete `default`.

#### Distractor Analysis
- **Why A (True) is incorrect**: `-force` skips the "state must be empty" safety check. It does not run a destroy, so the resources are orphaned.
</details>

---

### Question 3 (Objective 6b)

A colleague's `terraform apply` is running against shared S3 state and holds its state lock.

**Which TWO commands can you run against the same configuration without waiting for the colleague's lock? (Select TWO)**

- **A.** `terraform plan`
- **B.** `terraform fmt -check -recursive`
- **C.** `terraform validate`
- **D.** `terraform state rm 'aws_instance.scratch'`
- **E.** `terraform import aws_instance.legacy i-0abc1234def567890`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: B, C**

#### Explanation
Which commands touch state at all? `fmt` only reads and rewrites files, and `validate` checks the configuration against provider schemas, so neither reads or locks state. The other commands must acquire the lock first, so while the colleague holds it they fail with `Error acquiring the state lock`, which shows the lock ID, who holds it, and since when.

#### Distractor Analysis
- **Why A is incorrect**: `plan` locks the state while it refreshes and computes the diff.
- **Why D is incorrect**: `state rm` writes state, so it must take the lock.
- **Why E is incorrect**: `terraform import` writes the imported object into state, so it must take the lock.
</details>

---

### Question 4 (Objective 6b)

Two pipelines share one S3 state with locking enabled. When they overlap, the second one fails at once with `Error acquiring the state lock`.

**Which change makes the second job wait up to ten minutes while both jobs keep using locking?**

- **A.** Add `-lock=false` to the job that only runs `terraform plan -refresh-only`
- **B.** Run `terraform force-unlock` at the start of each job
- **C.** Add `-parallelism=1` to both jobs
- **D.** Add `-lock-timeout=10m` to the plan and apply commands

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What does Terraform do by default when the lock is held? It gives up immediately (`-lock-timeout=0s`). `-lock-timeout=10m` makes it keep retrying for up to ten minutes and then continue normally once the other job releases the lock. If the lock is still held after ten minutes, the command fails.

#### Distractor Analysis
- **Why A is incorrect**: That job would no longer lock, which breaks the requirement, and its plan could read state in the middle of the other job's apply.
- **Why B is incorrect**: `force-unlock` breaks a lock that a running apply legitimately holds, which invites the concurrent writes locking exists to prevent.
- **Why C is incorrect**: `-parallelism` limits concurrent resource operations within one run. It has nothing to do with the state lock.
</details>

---

### Question 5 (Objective 6c)

The `network` configuration uses the CLI workspaces `default`, `staging` and `prod`, all with one S3 backend. The `app` configuration reads it with `terraform_remote_state`, and `app`'s `prod` workspace must use the outputs of `network`'s `prod` workspace.

**What does the data source need?**

- **A.** `workspace = "prod"`, or `workspace = terraform.workspace` to follow the reader
- **B.** Nothing, because the data source reads the workspace whose name matches the reader's
- **C.** Nothing, because the data source reads the most recently applied workspace in the backend
- **D.** The expression `outputs["prod"].vpc_id`, because outputs are grouped by workspace

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Which workspace does `terraform_remote_state` read? The one named in its `workspace` argument, or `default` when the argument is omitted, whatever workspace the reader has selected. `workspace = "prod"` reads `network`'s `prod` state. `workspace = terraform.workspace` reads the workspace with the reader's own name, so `staging` reads `staging` and `prod` reads `prod`.

#### Distractor Analysis
- **Why B is incorrect**: Without a `workspace` argument, the data source reads the `default` workspace, even when the reader is in `prod`.
- **Why C is incorrect**: The data source never looks at when workspaces were applied. It reads `default` unless told otherwise.
- **Why D is incorrect**: `outputs` holds the root outputs of one workspace's state. The workspace is chosen with the `workspace` argument, not inside `outputs`.
</details>

---

### Question 6 (Objective 6c)

A project manages 40 resources with `backend "local"` and `path = "team.tfstate"`. The team replaces that block with an S3 backend whose state key is still empty.

**Which command moves the existing state so that Terraform keeps managing the same 40 resources?**

- **A.** `terraform init -reconfigure`
- **B.** `terraform init -migrate-state`
- **C.** `terraform init -upgrade`
- **D.** `terraform init -reconfigure`, then `terraform apply -refresh-only`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which option copies state from the old backend to the new one? `-migrate-state`. Terraform detects the backend change, asks for confirmation, and copies the existing state into the S3 key. Afterwards, check the 40 addresses with `terraform state list` and confirm that a normal plan shows no unexpected changes.

#### Distractor Analysis
- **Why A is incorrect**: `-reconfigure` ignores the existing state. The S3 state starts empty, so the next plan proposes creating all 40 resources again.
- **Why C is incorrect**: `-upgrade` upgrades providers and modules. It does not migrate state.
- **Why D is incorrect**: Refresh updates only objects that are already in state. Terraform never discovers unmanaged resources by scanning the cloud.
</details>

---

### Question 7 (Objective 6c)

**Which TWO statements about state locking with the `s3` backend in Terraform 1.12 are true? (Select TWO)**

- **A.** Enabling bucket versioning provides locking when no DynamoDB table is set
- **B.** `use_lockfile` and `dynamodb_table` cannot be set in the same backend block
- **C.** `use_lockfile = true` locks state with a lock file that S3 conditional writes create
- **D.** `terraform init -migrate-state` moves existing lock entries from DynamoDB to S3
- **E.** Locking with a DynamoDB table (`dynamodb_table`) is deprecated

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: C, E**

#### Explanation
How does the S3 backend lock state without DynamoDB? With `use_lockfile = true`, it creates a `.tflock` object next to the state using S3 conditional writes, so only one run can hold it. DynamoDB locking has been deprecated since Terraform 1.11. To migrate safely while old and new configurations coexist, set both arguments: each run then acquires both locks. Remove `dynamodb_table` once every pipeline uses the new configuration.

#### Distractor Analysis
- **Why A is incorrect**: Bucket versioning keeps old state versions for recovery. It is not a locking mechanism.
- **Why B is incorrect**: Both can be set during a migration, and a run then takes both locks.
- **Why D is incorrect**: Locks are not state, so there is nothing to migrate.
</details>

---

### Question 8 (Objective 6c)

**True or False:** To read outputs with the `terraform_remote_state` data source, the reader's credentials must be able to read the entire state snapshot, not only its outputs.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
What does the data source actually fetch? The whole state snapshot. Only the root module's outputs are exposed to the configuration, but whoever reads them must be allowed to download everything in that state, including secrets such as VPN pre-shared keys. To share specific values without granting that access, publish them to a separate store, for example SSM parameters that the reader can access individually. In HCP Terraform, `tfe_outputs` reads only a workspace's outputs.

#### Distractor Analysis
- **Why B (False) is incorrect**: Exposing only outputs to the configuration is not the same as limiting access. The reader's credentials can download the full snapshot.
</details>

---

### Question 9 (Objective 6d)

Someone changed `instance_type` on `aws_instance.app` from `t3.micro` to `t3.large` in the AWS console. Afterwards, `terraform state show aws_instance.app` still prints `instance_type = "t3.micro"`.

**Why?**

- **A.** The console change failed, because the state lock prevented it
- **B.** The AWS provider caches attributes for 24 hours before reading them again
- **C.** `state show` prints the stored state and does not refresh it from AWS
- **D.** `state show` prints the values from the configuration, not from the state

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Where does `terraform state show` get its data? Only from the latest state snapshot, without contacting AWS. The stored state changes only when Terraform saves a refresh, for example in an approved `terraform apply -refresh-only` or a normal apply. `terraform plan` reports the drift without saving it.

#### Distractor Analysis
- **Why A is incorrect**: State locks control Terraform runs only. They cannot stop changes made in the AWS console.
- **Why B is incorrect**: Providers keep no cache between runs. `state show` simply never asks AWS.
- **Why D is incorrect**: `state show` reads the state, not the configuration, which is why it can disagree with both the configuration and AWS.
</details>

---

### Question 10 (Objective 6d)

`aws_s3_bucket.logs` is applied in 30 workspaces of one configuration. A refactor moves it into `module "logging"` as `aws_s3_bucket.this`. No bucket may be recreated, and nobody may run commands in individual workspaces.

**What makes every workspace adopt the new address?**

- **A.** A `moved` block in the root module from `aws_s3_bucket.logs` to `module.logging.aws_s3_bucket.this`
- **B.** A `moved` block in the logging module from `aws_s3_bucket.logs` to `aws_s3_bucket.this`
- **C.** `terraform state mv aws_s3_bucket.logs module.logging.aws_s3_bucket.this` in each workspace
- **D.** `lifecycle { create_before_destroy = true }` on the bucket in the logging module

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Where must a `moved` block live? In a module that can see both addresses. Addresses in a `moved` block are relative to the module that contains it, and only the root module can address both its own `aws_s3_bucket.logs` and the child's `module.logging.aws_s3_bucket.this`. Each workspace's next plan reports that the bucket "has moved" instead of planning a replacement, and the block is reviewed like any other code.

#### Distractor Analysis
- **Why B is incorrect**: Inside the child, `aws_s3_bucket.logs` means `module.logging.aws_s3_bucket.logs`, which no state contains. The root bucket would still be destroyed and a new one created.
- **Why C is incorrect**: It avoids the replacement, but it requires a manual, unreviewed command in all 30 workspaces.
- **Why D is incorrect**: The bucket is still replaced. A new, empty bucket is created and the old one is destroyed.
</details>

---

### Question 11 (Objective 6d)

The root module calls `module "tenant"` with `for_each` keys `blue` and `green`. In a Bash shell, a reviewer needs to see which state bindings a removal would select for the blue tenant only, without changing state.

**Which command shows that?**

- **A.** `terraform state rm -dry-run 'module.tenant'`
- **B.** `terraform state rm -dry-run 'module.tenant["blue"]'`
- **C.** `terraform state rm 'module.tenant["blue"]'`
- **D.** `terraform plan -destroy -target='module.tenant["blue"]'`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which part of the command limits the scope? The address `module.tenant["blue"]` selects only the blue module instance, and the single quotes keep Bash from stripping the double quotes around the key. `-dry-run` prints what would be removed without removing anything.

#### Distractor Analysis
- **Why A is incorrect**: The unindexed module address matches both tenants.
- **Why C is incorrect**: Without `-dry-run`, the command removes the selected bindings immediately.
- **Why D is incorrect**: A destroy plan previews infrastructure deletions, not a state removal.
</details>

---
