# Domain 7 — Quiz 2: Maintain Infrastructure with Terraform

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 10 exam-style questions (6 multiple choice · 2 multiple answer · 2 true/false) · about 1 minute each · answers hidden · full distractor analysis

---

### Question 1 (Objective 7a)

`aws_instance.web` is in state, bound to the instance `i-0aaa1111bbbb22223`. An engineer runs `terraform import aws_instance.web i-0ccc3333dddd44445` to bind the address to a different instance.

**What happens?**

- **A.** It fails with `Resource already managed by Terraform`
- **B.** It rebinds the address, and the next plan proposes destroying the original instance
- **C.** It adds the second instance to state as `aws_instance.web[1]`
- **D.** It imports the second instance and terminates the first one straight away

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Can an import overwrite an address that is already in state? No. `terraform import` refuses with `Resource already managed by Terraform` and explains that the existing object must be removed from state first. To bind the address to another instance, run `terraform state rm aws_instance.web` and then import the new ID, keeping in mind that Terraform then no longer tracks the original instance.

#### Distractor Analysis
- **Why B is incorrect**: The import never changes the state, so the address stays bound to the original instance.
- **Why C is incorrect**: Terraform never adds instance keys on its own. `aws_instance.web` has no `count`, so `[1]` is not a valid address.
- **Why D is incorrect**: Importing never creates, changes or destroys real infrastructure, and this import fails anyway.
</details>

---

### Question 2 (Objective 7b)

A script must read every resource's attributes from the current state, in Terraform's documented JSON format, which stays stable across Terraform versions.

**Which command should the script run?**

- **A.** `terraform state pull`
- **B.** `terraform show -json`
- **C.** `terraform state show -json`
- **D.** `terraform output -json`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which output format is meant for programs? The JSON representation from `terraform show -json`. HashiCorp documents it and keeps it stable, and it lists every resource with its attribute values. The state file's own format is internal to Terraform and can change between versions, so scripts should not parse it.

#### Distractor Analysis
- **Why A is incorrect**: `state pull` prints the raw state in Terraform's internal storage format, which is not a stable interface.
- **Why C is incorrect**: `terraform state show` has no `-json` flag. The command fails with `flag provided but not defined: -json`.
- **Why D is incorrect**: `terraform output -json` returns only the root module's outputs, not resource attributes.
</details>

---

### Question 3 (Objective 7c)

Terraform Core maintainers ask for a log of graph building and expression evaluation at the most detailed level, without any provider plugin logs.

**Which setting produces it?**

- **A.** `TF_LOG=TRACE`
- **B.** `TF_LOG_PROVIDER=TRACE`
- **C.** `TF_LOG_CORE=TRACE`
- **D.** `TF_LOG=ERROR`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
How do you limit logs to one side? `TF_LOG_CORE` sets the level for Terraform Core only, and `TF_LOG_PROVIDER` sets it for provider plugins only. `TF_LOG` sets both. Add `TF_LOG_PATH` to write the log to a file.

#### Distractor Analysis
- **Why A is incorrect**: `TF_LOG` also includes the provider plugin logs.
- **Why B is incorrect**: That produces provider logs only, the opposite of what was asked.
- **Why D is incorrect**: `ERROR` is the least verbose level, and it still covers providers.
</details>

---

### Question 4 (Objective 7a)

An engineer imports `aws_instance.app` with an `import` block. The instance's security group and its IAM instance profile were also created by hand in the console.

**After the apply, what does Terraform manage?**

- **A.** The instance and everything attached to it, because an import follows the instance's dependencies
- **B.** The instance and its security group, because the instance's arguments reference the group's ID
- **C.** Nothing yet, because the attached objects must be imported before the instance can be
- **D.** Only the instance; the group and the profile each need their own resource block and import

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What does one import cover? Exactly one remote object, bound to one resource address. The instance's state records the IDs of its security group and instance profile as attribute values, but those objects stay unmanaged. To manage them, write a resource block for each and import each one, for example with two more `import` blocks.

#### Distractor Analysis
- **Why A is incorrect**: Imports never follow dependencies. Each object is imported on its own.
- **Why B is incorrect**: Storing the group's ID in the instance's attributes does not bring the group under management.
- **Why C is incorrect**: Objects can be imported in any order. The instance is managed as soon as its import is applied.
</details>

---

### Question 5 (Objective 7a)

**True or False:** Every resource type can be imported, because import is implemented by Terraform core rather than by providers.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
Who implements import? The provider, one resource type at a time. Terraform core asks the provider to read the object, and a type without import support fails with `Resource Import Not Implemented`, as `null_resource` does. The Import section of a resource type's documentation shows whether the type can be imported.

#### Distractor Analysis
- **Why A (True) is incorrect**: Terraform core cannot read remote objects itself. Each provider decides which of its resource types support import.
</details>

---

### Question 6 (Objective 7b)

An engineer runs `terraform state rm aws_instance.web` but leaves the `resource "aws_instance" "web"` block in the configuration.

**What does the next `terraform plan` propose?**

- **A.** No changes, because the instance still exists in AWS
- **B.** Destroying the original instance, because state no longer records it
- **C.** Creating a new instance, while the original keeps running unmanaged
- **D.** Importing the original instance again automatically, because the resource block still matches it

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
What does `state rm` change? Only state: Terraform forgets the instance, which keeps running. The resource block now has no object, so the plan proposes creating one, which would leave two instances. To stop managing the instance, delete the resource block as well, or use a `removed` block instead of the command.

#### Distractor Analysis
- **Why A is incorrect**: Terraform knows only what state records. It does not search for untracked objects.
- **Why B is incorrect**: Terraform cannot destroy an object that it no longer tracks.
- **Why D is incorrect**: Terraform never imports automatically. Importing needs an `import` block or `terraform import`.
</details>

---

### Question 7 (Objective 7c)

A support engineer needs a debug log of one `terraform apply` run, saved to `apply.log`, without enabling logging for later commands in the same shell.

**Which command does this?**

- **A.** `terraform apply -log-level=DEBUG -log-file=apply.log`
- **B.** `TF_LOG=DEBUG TF_LOG_PATH=apply.log terraform apply`
- **C.** `export TF_LOG_PATH=apply.log && terraform apply`
- **D.** `terraform apply 2> apply.log`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
How do you limit settings to one command? Environment variables written before a command apply only to that process. `TF_LOG` sets the level, and `TF_LOG_PATH` sends the log to the file.

#### Distractor Analysis
- **Why A is incorrect**: Terraform has no logging options on the command line. Logging is configured with environment variables.
- **Why C is incorrect**: Without `TF_LOG` or a scoped level, no log messages are written, and `export` keeps the setting for later commands.
- **Why D is incorrect**: Without `TF_LOG`, there are no log messages to capture. This saves only the errors and warnings that Terraform writes to standard error.
</details>

---

### Question 8 (Objective 7c)

**True or False:** Logs written at the `TRACE` level can contain sensitive data, such as credentials, so you should review them before sharing them.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
What do detailed logs contain? The requests and responses between Terraform, providers and APIs, which can include tokens, passwords and other secrets. Treat log files like state: keep them private, and redact them before attaching them to a support ticket or a CI artifact.

#### Distractor Analysis
- **Why B (False) is incorrect**: Terraform does not redact secrets from debug logs the way it redacts sensitive values in plan output.
</details>

---

### Question 9 (Objective 7a)

**Which TWO are required before `terraform import aws_instance.web i-0a1b2c3d4e5f67890` can succeed? (Select TWO)**

- **A.** An `import` block for `aws_instance.web`
- **B.** A `resource "aws_instance" "web"` block in the configuration
- **C.** Stopping the instance so that Terraform can read it
- **D.** A working directory initialized with `terraform init`, with credentials that the AWS provider can use
- **E.** Running `terraform plan -generate-config-out=web.tf` first

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: B, D**

#### Explanation
What does the command rely on? The configuration, to find the address, and the provider, to read the real object. So the resource block must exist, the working directory must be initialized, and the provider must be able to authenticate.

#### Distractor Analysis
- **Why A is incorrect**: The command and `import` blocks are two alternative methods. The command does not need a block.
- **Why C is incorrect**: Importing reads the object's attributes. The instance can keep running.
- **Why E is incorrect**: Configuration generation works only with `import` blocks.
</details>

---

### Question 10 (Objective 7b)

**Which TWO commands only read state and never change it? (Select TWO)**

- **A.** `terraform state list`
- **B.** `terraform state mv`
- **C.** `terraform state rm`
- **D.** `terraform state show`
- **E.** `terraform state push`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, D**

#### Explanation
Which `state` subcommands write? `mv`, `rm`, `push` and `replace-provider` change state immediately, without a plan, so save a copy with `terraform state pull` first. `list`, `show` and `pull` only read.

#### Distractor Analysis
- **Why B is incorrect**: `state mv` moves an object to a new address in state.
- **Why C is incorrect**: `state rm` removes an object from state.
- **Why E is incorrect**: `state push` overwrites the backend's state with a local file.
</details>

---
