# Domain 3 — Quiz 3: Core Terraform Workflow

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 21 exam-style questions (13 multiple choice · 4 multiple answer · 4 true/false) · about 1 minute each · answers hidden · full distractor analysis

---

### Question 1 (Objective 3a)

An engineer clones a repository whose configuration uses the local backend, and runs `terraform plan` before anything else.

**What happens?**

- **A.** The plan succeeds, because providers are downloaded automatically during planning
- **B.** The plan proposes no changes, because no state exists yet
- **C.** The plan fails and asks for `terraform init`, because the required providers are not installed
- **D.** Terraform runs `init` automatically, then continues with the plan

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Which step must come first in a fresh working directory? `terraform init`. A plan needs installed provider plugins, installed modules and an initialized backend, and the new clone has none of them. Terraform stops with an error that tells you to run `terraform init`; after that, the plan works.

#### Distractor Analysis
- **Why A is incorrect**: Only `init` downloads providers. A plan uses what is already installed.
- **Why B is incorrect**: The missing providers stop the plan before it compares anything.
- **Why D is incorrect**: Terraform never runs `init` implicitly.
</details>

---

### Question 2 (Objective 3b)

A CI job runs `terraform init` for a configuration with a partial backend block, `backend "s3" {}`. The job hangs until it times out.

**What fixes the job?**

- **A.** Pass the backend settings with `-backend-config` and add `-input=false` so that `init` fails instead of prompting
- **B.** Add `-auto-approve` so that `init` accepts default values for the backend settings
- **C.** Run `terraform init -backend=false` so that the S3 backend is configured later by `terraform plan`, once the bucket is known
- **D.** Set `TF_LOG=DEBUG` so that `init` prints the backend settings it is waiting for

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Why would `init` hang? With a partial backend configuration, `init` asks interactively for required settings such as `bucket` and `key`, and nobody in a CI job can answer. Supplying the values with `-backend-config`, as a file or as `key=value` pairs, completes the configuration. `-input=false` makes any value that is still missing an immediate error instead of a silent wait.

#### Distractor Analysis
- **Why B is incorrect**: `init` has no `-auto-approve` option, and the S3 backend has no default bucket or key.
- **Why C is incorrect**: `-backend=false` skips backend initialization, and `plan` cannot run without an initialized backend.
- **Why D is incorrect**: Logging adds detail but answers no prompts.
</details>

---

### Question 3 (Objective 3c)

**True or False:** `terraform validate` also checks the child modules that a configuration calls, so a type error inside a local module is reported.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
What does `validate` load? The whole configuration tree: the root module and every module it calls, once `init` has installed them. A value such as `byte_length = "two"` inside `modules/m` produces `Incorrect attribute value type`, with the file and line in the child module.

#### Distractor Analysis
- **Why B (False) is incorrect**: Validation covers every module in the tree, not just the root.
</details>

---

### Question 4 (Objective 3d)

A plan replaces one instance because its `ami` changed and updates the tags of one bucket. Nothing else changes.

**What is the plan's summary line?**

- **A.** `Plan: 0 to add, 2 to change, 0 to destroy.`
- **B.** `Plan: 1 to add, 1 to change, 0 to destroy.`
- **C.** `Plan: 0 to add, 1 to change, 1 to destroy.`
- **D.** `Plan: 1 to add, 1 to change, 1 to destroy.`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
How is a replacement counted? As two actions, one destroy and one create. The replaced instance contributes `1 to add` and `1 to destroy`, and the in-place tag update on the bucket contributes `1 to change`.

#### Distractor Analysis
- **Why A is incorrect**: A replacement is not an in-place change. Only the bucket is updated in place.
- **Why B is incorrect**: It leaves out the destroy half of the replacement.
- **Why C is incorrect**: It leaves out the create half of the replacement.
</details>

---

### Question 5 (Objective 3e)

A release pipeline runs Terraform with no terminal attached.

**Which TWO ways let an apply proceed without interactive approval? (Select TWO)**

- **A.** Run `terraform apply -input=false`
- **B.** Run `terraform apply tfplan` with a plan file saved earlier
- **C.** Set the environment variable `TF_INPUT=0`
- **D.** Run `terraform apply -auto-approve`
- **E.** Run `terraform apply -lock=false`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: B, D**

#### Explanation
What counts as approval? Either passing a saved plan file, because choosing that reviewed plan is the approval, or the `-auto-approve` flag. Disabling input approves nothing. With `-input=false` or `TF_INPUT=0` and no terminal, Terraform still asks for approval and then fails with `error asking for approval`.

#### Distractor Analysis
- **Why A is incorrect**: `-input=false` stops the prompts for variables, not the approval prompt.
- **Why C is incorrect**: `TF_INPUT=0` is the environment-variable form of `-input=false`, with the same limits.
- **Why E is incorrect**: `-lock=false` disables state locking. It approves nothing and is unsafe in shared pipelines.
</details>

---

### Question 6 (Objective 3f)

**True or False:** Running `terraform destroy` while the `dev` workspace is selected also destroys the resources tracked in the `prod` workspace of the same configuration.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
Which state does a command use? Only the selected workspace's state. `terraform destroy` in `dev` plans the destruction of the objects recorded in `dev`'s state, and `prod`'s state and objects are untouched. That separation is exactly what CLI workspaces provide.

#### Distractor Analysis
- **Why A (True) is incorrect**: Workspaces share configuration, not state, and each destroy affects one state.
</details>

---

### Question 7 (Objective 3g)

A directory contains `main.tf`, `terraform.tfvars`, `extra.tf.json`, `README.md` and `modules/vpc/main.tf`.

**Which TWO files does `terraform fmt`, run with no options, rewrite? (Select TWO)**

- **A.** `main.tf`
- **B.** `extra.tf.json`
- **C.** `modules/vpc/main.tf`
- **D.** `terraform.tfvars`
- **E.** `README.md`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, D**

#### Explanation
What does `fmt` format by default? Files in Terraform's native syntax, `.tf` and `.tfvars`, in the current directory only. JSON configuration files are left alone, other file types are ignored, and subdirectories are processed only with `-recursive`.

#### Distractor Analysis
- **Why B is incorrect**: `fmt` formats only native HCL syntax, so `.tf.json` files are not rewritten.
- **Why C is incorrect**: Without `-recursive`, subdirectories such as `modules/vpc` are skipped.
- **Why E is incorrect**: Non-Terraform files are never touched.
</details>

---

### Question 8 (Objective 3a)

**True or False:** `terraform apply` can run only after a separate `terraform plan` command has been run in the same directory.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
Does `apply` need an earlier plan? No. Without a plan file, `apply` creates its own plan, shows it and asks for approval before changing anything. Running `terraform plan -out=FILE` and then `terraform apply FILE` is useful when the reviewed plan must be exactly the one applied, but it is a choice, not a requirement.

#### Distractor Analysis
- **Why A (True) is incorrect**: `apply` always plans for itself unless you give it a saved plan.
</details>

---

### Question 9 (Objective 3b)

A configuration constrains a registry module with `version = "~> 3.2"` and the AWS provider with `version = "~> 6.0"`. Newer releases of both have been published.

**What does `terraform init -upgrade` do?**

- **A.** Upgrades the providers only, because modules always stay at the first version installed
- **B.** Upgrades both the module and the provider to the newest versions their constraints allow
- **C.** Upgrades the Terraform CLI itself to its newest release
- **D.** Upgrades the module and the provider to their newest releases, ignoring the constraints

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What does `-upgrade` unlock? Both kinds of dependency. For providers, it ignores the versions recorded in the lock file, selects the newest releases within the constraints and rewrites the lock file. For modules, it checks for newer versions that match each `version` constraint and downloads them. The constraints are always respected.

#### Distractor Analysis
- **Why A is incorrect**: `-upgrade` covers modules too. Without it, modules that are already installed stay as they are.
- **Why C is incorrect**: Terraform never upgrades its own binary.
- **Why D is incorrect**: Constraints are the bounds, and `-upgrade` stays inside them.
</details>

---

### Question 10 (Objective 3c)

`terraform validate` reports `Success! The configuration is valid.`, but `terraform plan` fails with `InvalidAMIID.NotFound`.

**Why didn't `validate` catch the problem?**

- **A.** `validate` checks only the root module, and the AMI is set in a child module
- **B.** `validate` skips every argument whose value comes from a variable
- **C.** `validate` runs before providers are installed, so it cannot check resource arguments
- **D.** `validate` never calls provider APIs, so it cannot know whether the AMI exists

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What can `validate` see? The configuration and the providers' schemas. As far as the schema is concerned, an AMI ID is just a string. Whether it exists in the region is something only the EC2 API knows, and the API is first contacted during planning. A successful validation is a prerequisite for a plan, not a substitute for one.

#### Distractor Analysis
- **Why A is incorrect**: `validate` checks child modules too.
- **Why B is incorrect**: Values are type-checked when they are known, but no type check can tell whether an image exists.
- **Why C is incorrect**: `validate` requires the installed providers, because it uses their schemas.
</details>

---

### Question 11 (Objective 3d)

In a plan, `aws_instance.app` is listed above `aws_subnet.private`, although the instance sets `subnet_id = aws_subnet.private.id`.

**In what order will the apply create them?**

- **A.** The subnet first; the plan output is sorted by address, not by execution order
- **B.** The instance first, because the apply follows the order shown in the plan output
- **C.** Both at the same time, because neither block uses `depends_on`
- **D.** Whichever block comes first in the configuration files

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Does the plan show the execution order? No. A plan lists its changes sorted by resource address, which is why `aws_instance.app` comes before `aws_subnet.private`. The apply follows the dependency graph instead: the instance references the subnet's ID, so the subnet is created first.

#### Distractor Analysis
- **Why B is incorrect**: The listing is sorted by address. Execution follows the dependency graph.
- **Why C is incorrect**: The reference is an implicit dependency. `depends_on` is needed only for dependencies that no expression shows.
- **Why D is incorrect**: Terraform ignores the order of blocks and files.
</details>

---

### Question 12 (Objective 3e)

During a long `terraform apply`, an engineer presses Ctrl+C once.

**What does Terraform do?**

- **A.** Exits immediately and leaves the state file as it was before the apply began
- **B.** Rolls back every resource that this apply has created so far
- **C.** Starts no new operations, waits for those in progress, saves state and exits
- **D.** Ignores the interrupt until the whole apply has finished

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Why not stop instantly? A provider call may be halfway through creating something, and Terraform must record whatever it created. On the first interrupt, Terraform begins a graceful shutdown: it starts no new operations, lets running ones finish, writes state and exits. A second interrupt forces an immediate exit, which can lose track of objects that were being created.

#### Distractor Analysis
- **Why A is incorrect**: An immediate exit would lose track of objects being created. Resources finished earlier in the run are already recorded in state.
- **Why B is incorrect**: Terraform has no rollback. Completed resources stay in place and in state.
- **Why D is incorrect**: The first interrupt starts the graceful stop right away.
</details>

---

### Question 13 (Objective 3f)

A database has `lifecycle { prevent_destroy = true }`. The project is being shut down, and every resource, including the database, must be destroyed.

**What must happen?**

- **A.** Run `terraform destroy -force` to override the setting
- **B.** Remove `prevent_destroy` from the configuration, then run `terraform destroy`
- **C.** Run `terraform destroy -target` on the database so that the setting is skipped
- **D.** Run `terraform state rm` on the database, then run `terraform destroy`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Where does the protection live? In the configuration, so that is where it must be lifted. While `prevent_destroy = true` is present, any plan that would destroy the database fails, and the whole destroy stops before deleting anything. Removing the argument, or setting it to `false`, in a reviewed change makes the destroy plan valid.

#### Distractor Analysis
- **Why A is incorrect**: No flag overrides `prevent_destroy`, and `-force` is not a `destroy` option in current Terraform.
- **Why C is incorrect**: Targeting the database still plans its destruction, which the setting forbids.
- **Why D is incorrect**: `state rm` makes Terraform forget the database, so the destroy skips it and it keeps running.
</details>

---

### Question 14 (Objective 3g)

**True or False:** When a file contains an HCL syntax error, such as an unclosed block, `terraform fmt` reports the error and leaves that file unchanged.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
Can `fmt` format what it cannot parse? No. It must parse a file before rewriting it, so a syntax error such as `Unclosed configuration block` is reported and that file is left alone. Other files that parse correctly are still formatted.

#### Distractor Analysis
- **Why B (False) is incorrect**: `fmt` is not a repair tool. It rewrites only files that it can parse.
</details>

---

### Question 15 (Objective 3a)

An engineer applied a change from a laptop, against the shared remote state, with an edit that was never committed. Every night, the team's pipeline applies the main branch.

**What will the next pipeline run most likely do?**

- **A.** Plan to undo the laptop change, because the main branch does not contain it
- **B.** Detect that the laptop change is newer than the main branch and keep it
- **C.** Fail, because state written from a laptop cannot be read by the pipeline
- **D.** Commit the laptop change to the main branch automatically

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Which source of truth does the pipeline use? The code on the main branch. Its plan compares that code with the state, which now reflects the laptop apply, and proposes reverting the change. Applies that skip version control cause exactly this kind of surprise, which is why the team workflow runs every apply from reviewed, merged code.

#### Distractor Analysis
- **Why B is incorrect**: Terraform has no notion of a "newer" change. The configuration being applied always wins.
- **Why C is incorrect**: Any client with access can read the shared remote state. The problem is the configuration, not the state.
- **Why D is incorrect**: Terraform never modifies your code or your repository.
</details>

---

### Question 16 (Objective 3b)

**Which TWO changes require running `terraform init` again before the next plan? (Select TWO)**

- **A.** Adding a resource that uses a provider that is already installed
- **B.** Changing the default value of an input variable
- **C.** Adding a new `module` block
- **D.** Adding a new `output` block
- **E.** Changing the settings in the `backend` block

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: C, E**

#### Explanation
What does `init` prepare that a plan cannot? Downloaded modules, installed providers and a configured backend. A new module block needs its source installed, and changed backend settings need the backend initialized again, possibly with state migration. Ordinary edits to resources, variables and outputs need no `init`, because every plan reads them directly.

#### Distractor Analysis
- **Why A is incorrect**: The provider is already installed and locked.
- **Why B is incorrect**: Variable defaults are read on every plan.
- **Why D is incorrect**: Outputs are part of the configuration that every plan reads.
</details>

---

### Question 17 (Objective 3c)

An editor plugin runs Terraform's validation on every save. It needs the diagnostics, with file names, line numbers and messages, in a machine-readable form.

**Which command provides this?**

- **A.** `terraform validate -no-color`
- **B.** `terraform validate -json`
- **C.** `terraform fmt -check -diff`
- **D.** `terraform plan -json`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which flag turns validation results into data? `-json`. `terraform validate -json` prints an object with a `valid` flag, error and warning counts, and a list of diagnostics with their severity, summary, detail and source ranges. Because `validate` needs no state or credentials, it is fast enough to run on every save.

#### Distractor Analysis
- **Why A is incorrect**: `-no-color` only removes terminal color codes. The output is still meant for people.
- **Why C is incorrect**: `fmt` reports formatting differences, not validation diagnostics.
- **Why D is incorrect**: `plan -json` is machine-readable too, but it needs the backend, state and provider credentials, and it does far more work than validation.
</details>

---

### Question 18 (Objective 3d)

`terraform plan -out=tfplan` saved a plan in the working directory.

**Which TWO commands display its contents? (Select TWO)**

- **A.** `cat tfplan`
- **B.** `terraform show tfplan`
- **C.** `terraform show -json tfplan`
- **D.** `terraform state show tfplan`
- **E.** `terraform plan tfplan`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: B, C**

#### Explanation
Can you read a saved plan directly? No. It is a binary file meant for Terraform. `terraform show tfplan` renders it in the same human-readable format as plan output, and `terraform show -json tfplan` prints the machine-readable JSON that policy tools and scripts consume.

#### Distractor Analysis
- **Why A is incorrect**: The file is binary, so `cat` shows nothing useful.
- **Why D is incorrect**: `terraform state show` takes a resource address and reads state, not a plan file.
- **Why E is incorrect**: `plan` does not accept a file argument. Terraform reports `Too many command line arguments`.
</details>

---

### Question 19 (Objective 3e)

Someone added a tag to a managed instance in the console. The team will add the tag to the configuration later, but first wants state to record it without changing any infrastructure.

**Which command records the change in state?**

- **A.** `terraform plan -refresh-only`
- **B.** `terraform apply -refresh=false`
- **C.** `terraform state push`
- **D.** `terraform apply -refresh-only`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Which operation writes refreshed values to state? Only an apply. `terraform apply -refresh-only` shows the changes made outside Terraform and, after approval, updates state to match them without touching infrastructure. A refresh-only plan only displays the same information. Until the configuration also declares the tag, a normal plan still proposes removing it.

#### Distractor Analysis
- **Why A is incorrect**: A plan never writes state, even in refresh-only mode.
- **Why B is incorrect**: `-refresh=false` skips reading the instance, and a normal apply would remove the tag.
- **Why C is incorrect**: `state push` uploads a whole state file. It never reads real infrastructure.
</details>

---

### Question 20 (Objective 3f)

`terraform destroy` removes most resources, but deleting an S3 bucket fails with `BucketNotEmpty`.

**What is the situation afterward?**

- **A.** Terraform recreated everything it had destroyed, because the destroy did not complete
- **B.** The state is unchanged, because Terraform writes state only after a destroy succeeds
- **C.** The destroyed resources are removed from state; the bucket, and resources that had to wait for it, remain
- **D.** The bucket is removed from state even though it still exists, so it must be imported again before the next destroy

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
What does Terraform record when a destroy fails partway? Every object it actually deleted is removed from state. The bucket still exists, so it stays in state, together with any resources that could be destroyed only after it. After the bucket is emptied, or `force_destroy = true` is set and applied, running `terraform destroy` again deletes what remains.

#### Distractor Analysis
- **Why A is incorrect**: Terraform never recreates resources to undo a failed destroy.
- **Why B is incorrect**: State is updated as each object is deleted, not only at the end.
- **Why D is incorrect**: Terraform removes an object from state only after deleting it successfully.
</details>

---

### Question 21 (Objective 3g)

A repository has a root configuration and nested modules under `modules/`. CI must fail if any file anywhere in the repository is not canonically formatted, and it must not change any file.

**Which command meets this?**

- **A.** `terraform fmt -recursive`
- **B.** `terraform fmt -check`
- **C.** `terraform fmt -write=false -recursive`
- **D.** `terraform fmt -check -recursive`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Which two behaviours are needed? Coverage of every subdirectory, which takes `-recursive`, and a failing exit status without rewriting, which takes `-check`. Together they list every unformatted file in the tree and exit with status `3`.

#### Distractor Analysis
- **Why A is incorrect**: `-recursive` on its own rewrites the files and exits `0`.
- **Why B is incorrect**: `-check` on its own ignores the `modules/` subdirectories.
- **Why C is incorrect**: `-write=false` lists unformatted files without changing them, but it exits `0`, so the job never fails.
</details>

---
