# Domain 6 — Quiz 3: Terraform State Management

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 11 exam-style questions (7 multiple choice · 2 multiple answer · 2 true/false) · about 1 minute each · answers hidden · full distractor analysis

---

### Question 1 (Objective 6a)

A configuration must create three instances in the `prod` CLI workspace and one instance in every other workspace.

**Which `count` expression does this?**

- **A.** `count = var.workspace_name == "prod" ? 3 : 1`
- **B.** `count = local.workspace == "prod" ? 3 : 1`
- **C.** `count = terraform.env == "prod" ? 3 : 1`
- **D.** `count = terraform.workspace == "prod" ? 3 : 1`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
How does a configuration learn which workspace is selected? From `terraform.workspace`, which evaluates to the selected workspace's name, `default` if no other is selected. Use it sparingly: environments that differ a lot are better kept in separate configurations.

#### Distractor Analysis
- **Why A is incorrect**: Terraform does not set a variable with the workspace name. `var.workspace_name` works only if you declare it and set it yourself.
- **Why B is incorrect**: There is no built-in local value for the workspace. Locals are values that you define.
- **Why C is incorrect**: `terraform.env` is the old name. It was removed in Terraform 0.12, and Terraform now reports `Invalid "terraform" attribute`, pointing to `terraform.workspace`.
</details>

---

### Question 2 (Objective 6b)

**True or False:** While `terraform apply` waits for you to type `yes`, it releases the state lock, so that other runs can use the state until you approve.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
How long does an apply hold the lock? From before it refreshes and plans until it finishes or is cancelled, including the time it waits at the approval prompt. Releasing the lock there would let another run change the state that the plan was built from. An apply left waiting therefore blocks every other run against that state, which fails with `Error acquiring the state lock`.

#### Distractor Analysis
- **Why A (True) is incorrect**: The lock is held for the whole operation, including the wait for approval.
</details>

---

### Question 3 (Objective 6c)

A team changes its `backend "s3"` block to point at a new bucket that already holds the correct, current state for this configuration. Nothing should be copied from the old bucket.

**Which command initializes the working directory?**

- **A.** `terraform init -migrate-state`
- **B.** `terraform init -upgrade`
- **C.** `terraform init -reconfigure`
- **D.** `terraform init -backend=false`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
What does `-reconfigure` do? It initializes the new backend settings and ignores the saved settings of the previous backend, without offering to copy state. Terraform then uses the state that already exists at the new location. `-migrate-state` is for copying state from the old backend.

#### Distractor Analysis
- **Why A is incorrect**: It offers to copy the old state to the new backend, which the team wants to avoid.
- **Why B is incorrect**: `-upgrade` updates providers and modules. Without `-reconfigure`, `init` would still offer to migrate state.
- **Why D is incorrect**: `-backend=false` skips backend initialization, so later commands still report that backend initialization is required.
</details>

---

### Question 4 (Objective 6d)

`aws_instance.web` used `count = 2`. You change it to `for_each = toset(["blue", "green"])` and add only this block:

```hcl
moved {
  from = aws_instance.web[0]
  to   = aws_instance.web["blue"]
}
```

**What does the next plan propose?**

- **A.** Moving both instances, because Terraform matches the remaining index to the remaining key
- **B.** Moving instance 0 to `["blue"]`, destroying instance 1 and creating `["green"]`
- **C.** Replacing both instances, because `count` instances cannot be converted into `for_each` instances
- **D.** An error, because a `moved` block cannot change a numeric index into a string key

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which instances does the block cover? Only the one it names. Instance 0 moves to `["blue"]` without replacement. Nothing maps instance 1, so it is destroyed because the resource no longer uses `count`, and `["green"]` is created. A second `moved` block from `aws_instance.web[1]` to `aws_instance.web["green"]` would make the plan show only moves.

#### Distractor Analysis
- **Why A is incorrect**: Terraform never guesses which index matches which key.
- **Why C is incorrect**: Indexes can be moved to keys, as the move for instance 0 shows.
- **Why D is incorrect**: Moving from an index to a key is exactly how you switch from `count` to `for_each`.
</details>

---

### Question 5 (Objective 6a)

Dev and prod must use different AWS accounts, different state buckets and different access controls.

**Which approach fits these requirements?**

- **A.** A separate root configuration per environment, each with its own backend
- **B.** One configuration with two CLI workspaces, `dev` and `prod`, sharing one backend
- **C.** One configuration whose state bucket name is chosen at init time from `terraform.workspace`
- **D.** One workspace, with `count = 0` on the prod resources while working on dev

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What do CLI workspaces share? The configuration, the backend and the credentials. Only the state differs, which suits short-lived copies such as feature branches, not environments that need separate accounts and permissions. Separate configurations, or HCP Terraform workspaces, give each environment its own backend, credentials and access controls.

#### Distractor Analysis
- **Why B is incorrect**: Both workspaces use the same backend and credentials, so anyone who can work on dev can also change prod.
- **Why C is incorrect**: Backend blocks cannot use expressions, including `terraform.workspace`.
- **Why D is incorrect**: That isolates nothing, and the prod resources would be destroyed whenever someone works on dev.
</details>

---

### Question 6 (Objective 6c)

An engineer edits the `key` in the configuration's `backend "s3"` block and then runs `terraform plan`, without running any other command first.

**What happens?**

- **A.** The plan fails with `Backend initialization required`, because the backend block changed
- **B.** The plan reads state from the new key, which is empty, and proposes to create every resource
- **C.** The plan copies the state to the new key, and then compares it with the configuration
- **D.** The plan uses the old key until the next `terraform apply` writes state to the new one

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
When does Terraform act on backend changes? Only during `terraform init`, which records the active backend settings in the working directory. Other commands compare the `backend` block with those settings. When they differ, the command stops with `Backend initialization required` and the reason `Backend configuration block has changed`. Running `terraform init` then lets you migrate the state or start fresh.

#### Distractor Analysis
- **Why B is incorrect**: Terraform never switches backends silently, so an empty state is never used by surprise.
- **Why C is incorrect**: Only `terraform init` migrates state, and it asks first.
- **Why D is incorrect**: Terraform refuses to run with an outdated backend setup, so it uses neither key until `init` runs.
</details>

---

### Question 7 (Objective 6d)

To stop managing `aws_s3_bucket.legacy` without destroying it, an engineer adds a `removed` block with `lifecycle { destroy = false }` but leaves the bucket's `resource` block in place.

**What happens when they run `terraform plan`?**

- **A.** The bucket is removed from state, and Terraform ignores the resource block
- **B.** The plan fails with `Removed resource still exists`
- **C.** The bucket is destroyed, because the `removed` block conflicts with the resource block
- **D.** The plan proposes no changes, and the bucket stays under management

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Can a resource be declared and removed at the same time? No. A `removed` block states that the resource is gone from the configuration, so Terraform rejects a configuration that still declares it. Delete the `resource` block in the same change, and the plan then reports that the bucket will no longer be managed but will not be destroyed.

#### Distractor Analysis
- **Why A is incorrect**: Terraform does not choose between the two blocks. It reports the contradiction as an error.
- **Why C is incorrect**: The configuration is invalid, so nothing is planned, and `destroy = false` rules out destruction anyway.
- **Why D is incorrect**: The plan fails instead of quietly ignoring the `removed` block.
</details>

---

### Question 8 (Objective 6b)

**Which TWO statements about state locking are true? (Select TWO)**

- **A.** Terraform acquires the lock automatically before operations that can write state
- **B.** `-lock=false` is safe whenever two engineers coordinate in chat first
- **C.** A lock error shows the lock's ID, who holds it and when it was created
- **D.** Locking encrypts the state while an operation runs
- **E.** A lock expires automatically once the `-lock-timeout` period has passed

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, C**

#### Explanation
What does locking provide? Exclusive access for operations that can write state. Terraform takes the lock automatically, and a second run fails or waits. The error shows the lock ID, the holder (`Who`), the operation and the creation time, which help you decide whether a lock is stale.

#### Distractor Analysis
- **Why B is incorrect**: Disabling locks removes the only protection against concurrent writes, and nothing enforces an agreement made in chat.
- **Why D is incorrect**: Locking controls access. Encryption is a separate backend setting.
- **Why E is incorrect**: `-lock-timeout` is how long a command waits for someone else's lock. Locks never expire on their own.
</details>

---

### Question 9 (Objective 6c)

**True or False:** If a child module contains a `backend` block, Terraform ignores it and shows a warning; only the root module's backend is used.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
Which module decides where state is stored? Only the root module. A configuration has one state for each workspace, so a backend block in a called module has no effect, and `terraform init` reports `Backend configuration ignored`.

#### Distractor Analysis
- **Why B (False) is incorrect**: A child module's backend block is not an error, and it is never used. Terraform warns and continues.
</details>

---

### Question 10 (Objective 6c)

The `app` configuration needs two values from the `network` configuration. The security team does not want the credentials that `app` uses to be able to read `network`'s state, which contains secrets.

**Which approach meets this requirement?**

- **A.** Read the values with `terraform_remote_state`, which can see only `network`'s root outputs
- **B.** Mark `network`'s outputs `sensitive = true`, so that `terraform_remote_state` cannot expose secrets
- **C.** Read `network`'s state with `terraform_remote_state` and filter it with a `for` expression
- **D.** Publish the values from `network` to SSM Parameter Store and read them with a data source

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Why is `terraform_remote_state` not enough? It shows only root outputs to the configuration, but whoever runs it must be able to read the entire state snapshot, secrets included. Publishing just the needed values to a separate store, for example with an `aws_ssm_parameter` resource in `network` and an `aws_ssm_parameter` data source in `app`, lets `app` read them without any access to the state. HashiCorp recommends this kind of explicit publishing where possible.

#### Distractor Analysis
- **Why A is incorrect**: The configuration sees only outputs, but its credentials still need read access to the whole state object.
- **Why B is incorrect**: `sensitive` affects display only. The secrets stay in the state, and the reader still needs access to all of it.
- **Why C is incorrect**: Filtering happens after the read, so the credentials still need access to the complete state.
</details>

---

### Question 11 (Objective 6a)

**Which TWO statements about CLI workspaces are true? (Select TWO)**

- **A.** Each CLI workspace can use a different `backend` block
- **B.** `terraform workspace new dev` creates the workspace and switches to it
- **C.** Each workspace automatically loads a variable file named after it, such as `dev.tfvars`
- **D.** The `default` workspace can be deleted once another workspace exists
- **E.** You cannot delete the workspace that is currently selected

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: B, E**

#### Explanation
How do the workspace commands behave? `new` creates a workspace and selects it, and `select` switches between workspaces. `delete` refuses the selected workspace and the `default` workspace, and it requires `-force` while the workspace still tracks resources. All workspaces share one configuration and one backend.

#### Distractor Analysis
- **Why A is incorrect**: All workspaces of a configuration use its single backend.
- **Why C is incorrect**: Terraform loads `terraform.tfvars` and `*.auto.tfvars` in every workspace. A file for one workspace must be passed with `-var-file`.
- **Why D is incorrect**: The `default` workspace always exists, and Terraform reports that it cannot delete it.
</details>

---
