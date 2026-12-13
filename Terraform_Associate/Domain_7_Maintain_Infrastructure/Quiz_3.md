# Domain 7 — Quiz 3: Maintain Infrastructure with Terraform

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 10 exam-style questions (6 multiple choice · 2 multiple answer · 2 true/false) · about 1 minute each · answers hidden · full distractor analysis

---

### Question 1 (Objective 7a)

A team imports an existing production instance into a new configuration so that they can experiment with it. Later, someone runs `terraform destroy` in that configuration.

**What happens to the instance?**

- **A.** Terraform plans to destroy it, like every other resource in the state
- **B.** Terraform keeps it, because objects that were imported are never destroyed
- **C.** Terraform removes it from state only, because `destroy` skips objects that it did not create
- **D.** The command fails, because the instance was created outside Terraform

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Does Terraform remember how an object entered state? No. After an import, the instance is managed exactly like one that Terraform created, so `terraform destroy` includes it in the destroy plan. Import production objects only into the configuration that should own them, and protect critical ones, for example with `lifecycle { prevent_destroy = true }`.

#### Distractor Analysis
- **Why B is incorrect**: Imported objects get no special protection. They are managed like every other resource.
- **Why C is incorrect**: `destroy` destroys every managed object in state. Forgetting an object without destroying it needs `terraform state rm` or a `removed` block.
- **Why D is incorrect**: Where an object came from does not matter once it is in state.
</details>

---

### Question 2 (Objective 7b)

A team switches from `hashicorp/aws` to a fork published as `registry.acme.corp/acme/aws` and updates `required_providers`. Plans now fail, because state still records the existing resources under `registry.terraform.io/hashicorp/aws`.

**Which command updates the state?**

- **A.** `terraform init -upgrade`
- **B.** `terraform providers lock -platform=linux_amd64`
- **C.** `terraform state replace-provider hashicorp/aws registry.acme.corp/acme/aws`
- **D.** `terraform state mv registry.terraform.io/hashicorp/aws registry.acme.corp/acme/aws`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Where is a resource's provider recorded? In state, as a full source address for every resource. When the source changes, `terraform state replace-provider` rewrites those records. It lists the affected resources and asks for confirmation, so save a copy with `terraform state pull` first.

#### Distractor Analysis
- **Why A is incorrect**: `-upgrade` installs providers that match the configuration, but state still names the old source.
- **Why B is incorrect**: `providers lock` updates the dependency lock file, not state.
- **Why D is incorrect**: `state mv` moves resource addresses, not provider addresses.
</details>

---

### Question 3 (Objective 7c)

`terraform plan` fails with a provider error that does not explain which API call failed.

**What is the first step to collect more detail?**

- **A.** Run `terraform plan -verbose`
- **B.** Run `terraform plan -detailed-exitcode`
- **C.** Run `terraform validate -json`
- **D.** Run `TF_LOG=DEBUG terraform plan`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
How do you see what Terraform and the provider actually did? Enable logging with `TF_LOG`. At `DEBUG` or `TRACE`, the log includes the provider's requests and responses. Add `TF_LOG_PATH` to keep the log in a file, and review it for secrets before sharing it.

#### Distractor Analysis
- **Why A is incorrect**: `terraform plan` has no `-verbose` option.
- **Why B is incorrect**: `-detailed-exitcode` changes the exit code to report whether there are changes. It adds no detail.
- **Why C is incorrect**: `validate` checks the configuration without calling provider APIs, so it cannot reproduce an API error.
</details>

---

### Question 4 (Objective 7a)

A configuration has `import` blocks for `aws_s3_bucket.logs`, which already has a `resource` block, and for `aws_s3_bucket.assets`, which does not.

**What does `terraform plan -generate-config-out=generated.tf` write?**

- **A.** Configuration for both buckets, replacing the existing `logs` block
- **B.** Configuration for `assets` only
- **C.** Nothing, because one of the targets already has a resource block
- **D.** Configuration for both buckets, with the existing `logs` block renamed to avoid a conflict

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which targets get generated configuration? Only import targets that have no resource block. `logs` is imported into its existing block, and `assets` gets a new block in `generated.tf`. The plan shows both imports, and nothing is written to state until you apply.

#### Distractor Analysis
- **Why A is incorrect**: Terraform never edits your existing configuration.
- **Why C is incorrect**: Generation is decided for each target. An existing block for one target does not stop generation for another.
- **Why D is incorrect**: Terraform does not rename blocks. It uses the existing `logs` block as written.
</details>

---

### Question 5 (Objective 7b)

In the `prod` workspace, `terraform state list` prints 40 addresses. After `terraform workspace select dev`, the same command prints nothing.

**Why?**

- **A.** Selecting a workspace clears the cached state until the next refresh
- **B.** The `dev` workspace is locked, so `state list` returns no output
- **C.** Each workspace has its own state, and `dev`'s state is still empty
- **D.** `state list` shows only the resources that the most recent apply changed

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Which state do inspection commands read? Only the state of the selected workspace. Each workspace has its own state, and a new workspace starts empty, so `dev` lists nothing until something is applied there. Select `prod` again, or set `TF_WORKSPACE=prod`, to inspect the production resources.

#### Distractor Analysis
- **Why A is incorrect**: Terraform keeps no state cache between commands, and selecting a workspace never clears state.
- **Why B is incorrect**: A lock never makes a command print empty output. `state list` simply prints the addresses in the selected workspace's state.
- **Why D is incorrect**: `state list` prints every address in the state, however long ago it was changed.
</details>

---

### Question 6 (Objective 7c)

`TF_LOG=WARN` is set.

**Which log messages does Terraform write?**

- **A.** Warnings and errors
- **B.** Warnings only, without errors
- **C.** Every level except `TRACE`
- **D.** None, because `WARN` turns logging off

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
How do log levels work? Each level includes itself and every less verbose level. From most to least verbose, the order is `TRACE`, `DEBUG`, `INFO`, `WARN` and `ERROR`, so `WARN` includes warnings and errors.

#### Distractor Analysis
- **Why B is incorrect**: Errors are less verbose than warnings, so they are included.
- **Why C is incorrect**: That describes `DEBUG`.
- **Why D is incorrect**: `WARN` is a valid level. It only reduces the detail.
</details>

---

### Question 7 (Objective 7a)

**True or False:** An `import` block can bring in an object that a different Terraform configuration already manages, because Terraform checks only its own state.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
Can Terraform see other configurations' states? No. It checks only its own state, so importing an object that another configuration manages succeeds. Two configurations then manage the same object and can undo each other's changes, or one can destroy it. Bind each remote object to exactly one resource address in one state.

#### Distractor Analysis
- **Why B (False) is incorrect**: Terraform has no view of other states, so it cannot detect or block the duplicate. Avoiding it is the team's responsibility.
</details>

---

### Question 8 (Objective 7c)

**True or False:** Setting only `TF_LOG_PATH=debug.log`, with no log level, writes `INFO`-level logs to `debug.log`.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
Does `TF_LOG_PATH` turn logging on? No. It only chooses where logs go once logging is enabled. Without `TF_LOG` (or `TF_LOG_CORE` or `TF_LOG_PROVIDER`), Terraform logs nothing, so `debug.log` stays empty even if the file is created.

#### Distractor Analysis
- **Why A (True) is incorrect**: There is no default level. A level must be set before any log line is written.
</details>

---

### Question 9 (Objective 7a)

The plan for an `import` block ends with `Plan: 1 to import, 0 to add, 0 to change, 0 to destroy.`

**Which TWO statements are true? (Select TWO)**

- **A.** State does not change until the plan is applied
- **B.** The object is already recorded in state
- **C.** Applying the plan creates a second copy of the object
- **D.** The `import` block must be deleted before applying the plan
- **E.** The resource block matches the real object, so no update is needed

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, E**

#### Explanation
What does an import plan promise? Imports happen at apply, like every other change, so state is untouched until then. `0 to change` means that the configuration matches the real object, so applying only records the object in state.

#### Distractor Analysis
- **Why B is incorrect**: Planning only previews the import.
- **Why C is incorrect**: Importing never creates anything. It attaches an existing object to an address.
- **Why D is incorrect**: The `import` block is what performs the import when the plan is applied.
</details>

---

### Question 10 (Objective 7b)

**Which TWO commands display the attributes of resources recorded in state? (Select TWO)**

- **A.** `terraform state list`
- **B.** `terraform output`
- **C.** `terraform show`
- **D.** `terraform validate`
- **E.** `terraform state show 'aws_instance.web[0]'`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: C, E**

#### Explanation
Which commands show attributes? `terraform show` prints the whole state in human-readable form, and `terraform state show` prints every attribute of one resource instance.

#### Distractor Analysis
- **Why A is incorrect**: `state list` prints addresses only.
- **Why B is incorrect**: `terraform output` prints root module output values only.
- **Why D is incorrect**: `validate` checks the configuration and does not read state.
</details>

---
