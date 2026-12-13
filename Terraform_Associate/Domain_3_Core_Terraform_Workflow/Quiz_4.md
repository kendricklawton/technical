# Domain 3 — Quiz 4: Core Terraform Workflow

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 21 exam-style questions (13 multiple choice · 4 multiple answer · 4 true/false) · about 1 minute each · answers hidden · full distractor analysis

---

### Question 1 (Objective 3a)

A repository keeps each environment in its own directory, such as `envs/prod`. A script that runs from the repository root must plan the production configuration without changing directory.

**Which command does this?**

- **A.** `terraform -chdir=envs/prod plan`
- **B.** `terraform plan envs/prod`
- **C.** `terraform plan -dir=envs/prod`
- **D.** `terraform plan -state=envs/prod/terraform.tfstate`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
How do you point Terraform at another directory? With the global `-chdir` option, written before the subcommand. Terraform switches to `envs/prod` first, so the configuration, the `.terraform` directory, the lock file and the variable files all come from there.

#### Distractor Analysis
- **Why B is incorrect**: Terraform no longer accepts a directory argument. It reports `Too many command line arguments` and suggests `-chdir`.
- **Why C is incorrect**: There is no `-dir` option.
- **Why D is incorrect**: `-state` is a legacy option of the local backend that changes only where state is read and written. The configuration still comes from the current directory.
</details>

---

### Question 2 (Objective 3b)

A configuration adds a module block that uses the Terraform Registry. An engineer wants to download the module without touching the backend or the providers.

**Which command does only that?**

- **A.** `terraform init -backend=false`
- **B.** `terraform providers mirror ./mirror`
- **C.** `terraform get`
- **D.** `terraform init -upgrade`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Which command is limited to modules? `terraform get`, which downloads and updates the modules that the configuration calls into `.terraform/modules`. `terraform init` does that too, but it also installs providers and configures the backend. In everyday use `init` is the normal choice; `get` is useful when only modules changed.

#### Distractor Analysis
- **Why A is incorrect**: `-backend=false` skips the backend, but `init` still installs providers.
- **Why B is incorrect**: `providers mirror` copies provider packages into a directory and ignores modules.
- **Why D is incorrect**: `-upgrade` also upgrades providers and rewrites the lock file.
</details>

---

### Question 3 (Objective 3c)

A variable is declared with `type = number` and `default = "three"`.

**What does `terraform validate` report?**

- **A.** Nothing, because a default is checked only when an expression uses the variable
- **B.** An `Invalid default value for variable` error
- **C.** A warning, after which Terraform treats the default as `0`
- **D.** Nothing, because only `validation` blocks check default values

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Does a type constraint apply to the default? Yes. Terraform converts the default to the declared type, and `"three"` cannot become a number, so `validate` fails with `Invalid default value for variable` and explains that a number is required. A default such as `"3"` would be converted to `3` and accepted.

#### Distractor Analysis
- **Why A is incorrect**: Defaults are checked against the type constraint even when nothing uses the variable.
- **Why C is incorrect**: A conversion failure is an error, and Terraform never substitutes a value.
- **Why D is incorrect**: `validation` blocks add custom rules. The type constraint is checked without them.
</details>

---

### Question 4 (Objective 3d)

A plan for a new instance shows `+ id = (known after apply)` and `+ public_ip = (known after apply)`.

**What does `(known after apply)` mean?**

- **A.** The values come from variables that were not supplied, and Terraform will prompt for them
- **B.** The values are sensitive, so the plan hides them
- **C.** The values could not be refreshed, because the provider was unreachable
- **D.** The provider will learn the values only when the instance is actually created

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Who chooses an instance's ID and public IP? AWS, when it creates the instance. During planning, Terraform knows that these attributes will exist but not their values, so it marks them `(known after apply)`. Anything that references them, such as a DNS record, is also unknown until then.

#### Distractor Analysis
- **Why A is incorrect**: Unsupplied variables are dealt with before planning starts. They never appear in a plan as unknown values.
- **Why B is incorrect**: Sensitive values are shown as `(sensitive value)`.
- **Why C is incorrect**: An unreachable provider produces an error, not unknown values.
</details>

---

### Question 5 (Objective 3e)

A plan is saved with `terraform plan -var="db_password=$PW" -out=tfplan`, where `db_password` is declared with `ephemeral = true`. Later, `terraform apply tfplan` runs without the variable.

**What happens?**

- **A.** The apply fails until the variable is supplied again, because ephemeral values are not saved in the plan
- **B.** The apply succeeds, because a saved plan stores every variable value
- **C.** The apply asks for approval, because the plan is now incomplete
- **D.** The apply succeeds, and Terraform sets the missing ephemeral variable to `null` for every resource that uses it

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Which variable values does a saved plan keep? Ordinary ones, yes; ephemeral ones, never, because ephemeral values must not be written to plan or state files. The apply must receive the value again. Otherwise, Terraform stops with an error explaining that the ephemeral variable was set during the plan and must also be set during the apply.

#### Distractor Analysis
- **Why B is incorrect**: That is true only for ordinary variables.
- **Why C is incorrect**: Applying a saved plan never asks for approval, and a missing ephemeral value is an error.
- **Why D is incorrect**: Terraform does not substitute `null` for a missing ephemeral value.
</details>

---

### Question 6 (Objective 3f)

**True or False:** By default, `terraform destroy` refreshes the state before it plans which objects to delete.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
Is a destroy plan built from stale data? No. `terraform destroy` is `terraform apply -destroy`, and like every plan it refreshes by default. Objects that were already deleted outside Terraform drop out of the plan instead of causing errors. `-refresh=false` skips the refresh when needed.

#### Distractor Analysis
- **Why B (False) is incorrect**: Destroy mode still refreshes, unless you pass `-refresh=false`.
</details>

---

### Question 7 (Objective 3g)

A pre-commit hook runs `terraform fmt -check`, and it fails with exit status `3`.

**What does that mean?**

- **A.** A file contains an HCL syntax error
- **B.** `terraform init` has not been run in the directory
- **C.** At least one file is not in canonical format, and no file was changed
- **D.** The files were reformatted, and the hook must run again to confirm the result

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
What does `-check` report through its exit status? `0` when every file is already canonical, and `3` when at least one file would change. The file names are listed, and nothing is rewritten. Running `terraform fmt` without `-check` fixes the files, and the hook then passes.

#### Distractor Analysis
- **Why A is incorrect**: A syntax error is reported as a parse error with its own message and status. Status `3` signals formatting differences.
- **Why B is incorrect**: `fmt` does not depend on `init` at all.
- **Why D is incorrect**: `-check` never rewrites files.
</details>

---

### Question 8 (Objective 3a)

An engineer splits a large `main.tf` into `network.tf`, `compute.tf` and `outputs.tf` in the same directory, without changing any block.

**What does the next `terraform plan` show?**

- **A.** `No changes.`, because Terraform treats all `.tf` files in a directory as one module
- **B.** Replacement of every resource, because resource addresses include the file name
- **C.** An error until `main.tf` is restored, because Terraform must load `main.tf` first
- **D.** Only the resources still in `main.tf`, until the other files are listed in an `include` block

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Is a file name part of a resource's identity? No. Terraform reads every `.tf` file in the directory and merges them into one module, and a resource's address is its type and name, plus any module path. Splitting files is purely organizational, so the plan is empty.

#### Distractor Analysis
- **Why B is incorrect**: Addresses such as `aws_instance.web` contain no file name.
- **Why C is incorrect**: `main.tf` is a naming convention. Nothing requires it.
- **Why D is incorrect**: HCL has no `include` block. Every `.tf` file in the directory is loaded automatically.
</details>

---

### Question 9 (Objective 3b)

**True or False:** `terraform init` checks that the credentials configured for each provider are valid.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
What does `init` need from providers? Only their packages. It downloads and installs them, records them in the lock file, and stops there; it never configures a provider or calls its API. Invalid provider credentials surface at the first plan. A backend such as S3 does need valid credentials of its own during `init`, because `init` accesses the state storage.

#### Distractor Analysis
- **Why A (True) is incorrect**: Provider configurations are evaluated during plan and apply, not during `init`.
</details>

---

### Question 10 (Objective 3c)

A local value contains `lenght(var.subnets)`, a misspelling of `length`.

**Which command reports the mistake without contacting any provider API or backend?**

- **A.** `terraform fmt -check`
- **B.** `terraform init -backend=false`
- **C.** `terraform providers`
- **D.** `terraform validate`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Which command checks function calls? `terraform validate`. It reports `Call to unknown function` and even suggests `length`. The call is valid syntax, so formatting accepts it, and initialization does not evaluate expressions.

#### Distractor Analysis
- **Why A is incorrect**: `lenght(var.subnets)` is valid syntax, so `fmt -check` exits with status 0.
- **Why B is incorrect**: `init` installs providers and modules without evaluating expressions.
- **Why C is incorrect**: `terraform providers` lists provider requirements. It does not evaluate expressions.
</details>

---

### Question 11 (Objective 3d)

A pipeline runs `terraform plan -input=false`. The root module declares `variable "env" { type = string }` with no default, and no value is supplied.

**What happens?**

- **A.** The plan uses an empty string for `env` and continues
- **B.** The plan fails with `No value for required variable`
- **C.** The plan pauses and waits for the value on standard input
- **D.** The plan skips every resource that references `var.env`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What does `-input=false` change? It stops Terraform from prompting for missing input variables. Interactively, the plan would ask for `env`. With prompting disabled, a variable that has no default and no value from `-var`, a variable file or a `TF_VAR_env` environment variable is an immediate error: `No value for required variable`.

#### Distractor Analysis
- **Why A is incorrect**: A variable without a default has no fallback value, not even an empty string.
- **Why C is incorrect**: Waiting for input is exactly what `-input=false` prevents.
- **Why D is incorrect**: Terraform never skips resources because a value is missing. It stops.
</details>

---

### Question 12 (Objective 3e)

A new `output "vpc_id"` block is added to an applied configuration, and nothing else changes.

**Which TWO statements are true? (Select TWO)**

- **A.** `terraform plan` shows the new value under `Changes to Outputs`
- **B.** The output is written to state as soon as `terraform plan` runs
- **C.** `terraform output vpc_id` shows the value before any apply
- **D.** `terraform apply` saves the output to state without changing any infrastructure
- **E.** The output cannot be saved until a resource changes as well

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, D**

#### Explanation
Where do root module outputs live between runs? In state. A plan can calculate the new value and show it under `Changes to Outputs`, but only an apply records it, even when no resource changes. Until then, `terraform output` and any `terraform_remote_state` consumers cannot see it.

#### Distractor Analysis
- **Why B is incorrect**: A plan never writes state.
- **Why C is incorrect**: `terraform output` reads state, so before the apply it reports `Output "vpc_id" not found`.
- **Why E is incorrect**: An apply that changes only outputs is valid. Terraform says it will save the new output values without changing any real infrastructure.
</details>

---

### Question 13 (Objective 3f)

A development environment must be destroyed every night by a scheduled CI job, with nobody available to approve.

**Which command fits?**

- **A.** `terraform destroy -input=false`
- **B.** `terraform plan -destroy`
- **C.** `terraform destroy -target=all`
- **D.** `terraform destroy -auto-approve`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What does an unattended destroy need? Approval given in advance. `-auto-approve` skips the confirmation prompt, and `terraform apply -destroy -auto-approve` does the same. For production, prefer a saved and reviewed destroy plan: `terraform plan -destroy -out=FILE`, then `terraform apply FILE`.

#### Distractor Analysis
- **Why A is incorrect**: `-input=false` approves nothing, so the job fails when Terraform asks for approval.
- **Why B is incorrect**: `plan -destroy` only previews the destruction.
- **Why C is incorrect**: `-target` takes resource addresses, there is no `all` target, and destroying everything needs no targeting.
</details>

---

### Question 14 (Objective 3g)

From the repository root, an engineer must format the files in `modules/network`.

**Which TWO commands do this? (Select TWO)**

- **A.** `terraform fmt`
- **B.** `terraform fmt -recursive`
- **C.** `terraform fmt -check modules/network`
- **D.** `terraform fmt -write=false modules/network`
- **E.** `terraform fmt modules/network`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: B, E**

#### Explanation
Which files does `terraform fmt` format? Those in its target directory, which is the current directory by default, and not those in subdirectories. Naming the directory, as in `terraform fmt modules/network`, formats that directory, and `-recursive` formats the current directory and every subdirectory below it, including `modules/network`.

#### Distractor Analysis
- **Why A is incorrect**: Without a target or `-recursive`, only the files in the root directory are formatted.
- **Why C is incorrect**: `-check` reports unformatted files without changing them.
- **Why D is incorrect**: `-write=false` leaves the files unchanged.
</details>

---

### Question 15 (Objective 3a)

After an apply, an engineer wants confirmation that real infrastructure still matches the configuration.

**Which result gives that confirmation?**

- **A.** `terraform validate` prints `Success! The configuration is valid.`
- **B.** `terraform plan` prints `No changes. Your infrastructure matches the configuration.`
- **C.** `terraform show` prints the attributes recorded for every resource
- **D.** `terraform state list` prints an address for every resource block

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which command compares configuration with reality? Only a plan. It refreshes each object, compares it with the configuration, and reports `No changes.` when there is nothing to do. The other commands look at only one side: the code, or the stored state.

#### Distractor Analysis
- **Why A is incorrect**: `validate` checks only the code. It never looks at infrastructure.
- **Why C is incorrect**: `show` displays the state from the last run, which may be out of date.
- **Why D is incorrect**: `state list` lists the tracked addresses, not whether their real objects match.
</details>

---

### Question 16 (Objective 3b)

A build host has no internet access, but the required provider packages have been copied onto it.

**Which TWO approaches let `terraform init` install the providers? (Select TWO)**

- **A.** Run `terraform init -plugin-dir=PATH`, pointing at the directory of packages
- **B.** Run `terraform init -upgrade` so that Terraform searches local directories first
- **C.** Configure a filesystem mirror in the `provider_installation` block of the CLI configuration
- **D.** Run `terraform init -backend=false` so that Terraform skips the registry
- **E.** Run `terraform init -get=false` so that downloads are disabled

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, C**

#### Explanation
Where can `init` find providers besides the registry? In local directories that you tell it about. `-plugin-dir` makes `init` install providers only from the given directory for that run. A `filesystem_mirror` in the `provider_installation` block of the CLI configuration makes the local copy a permanent installation source. `terraform providers mirror` is the usual way to fill such a directory.

#### Distractor Analysis
- **Why B is incorrect**: `-upgrade` changes version selection, and it still queries the registry.
- **Why D is incorrect**: `-backend=false` affects only the backend.
- **Why E is incorrect**: `-get=false` skips module downloads. Providers are still fetched from their origin registry.
</details>

---

### Question 17 (Objective 3c)

**True or False:** `terraform validate` can report warnings and still succeed.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
Do warnings fail validation? No. Errors make `terraform validate` exit with status 1. Warnings, such as `Quoted references are deprecated` for `provider = "aws.west"`, are printed, and the command still ends with `Success! The configuration is valid, but there were some validation warnings` and exits with status 0.

#### Distractor Analysis
- **Why B (False) is incorrect**: Only errors make validation fail. Warnings are reported, and the command still succeeds.
</details>

---

### Question 18 (Objective 3d)

**Which TWO plan symbols mean that an existing object will be deleted? (Select TWO)**

- **A.** `+`
- **B.** `~`
- **C.** `<=`
- **D.** `-/+`
- **E.** `+/-`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: D, E**

#### Explanation
What do the two replacement symbols have in common? Both delete the existing object, and they differ only in order. `-/+` destroys it first and then creates the replacement, which is the default. `+/-` creates the replacement first and then destroys the old object, as `create_before_destroy` requires. A plain `-` is a destroy without replacement.

#### Distractor Analysis
- **Why A is incorrect**: `+` creates a new object.
- **Why B is incorrect**: `~` updates an object in place.
- **Why C is incorrect**: `<=` reads a data source.
</details>

---

### Question 19 (Objective 3e)

**True or False:** When `terraform apply` runs without a plan file, it applies the most recent plan saved in the working directory.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
Does `apply` look for plan files? No. Without a file argument, it always creates a fresh plan, shows it and asks for approval. A saved plan is applied only when you pass it explicitly, as in `terraform apply tfplan`.

#### Distractor Analysis
- **Why A (True) is incorrect**: Terraform never picks up a saved plan implicitly.
</details>

---

### Question 20 (Objective 3f)

`terraform destroy` has completed successfully, and the configuration has not changed.

**What does the next `terraform plan` propose?**

- **A.** No changes, because the destroy was recorded in the configuration
- **B.** Destroying the resources again, because destroyed resources stay listed in state until the next refresh
- **C.** Creating every resource again, because the configuration still declares them
- **D.** An error until the state is deleted and `terraform init` is run again

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
What does the configuration still say? That every resource should exist. `destroy` removes the objects and their entries in state, but it does not change your code, so the next plan compares a full configuration with an empty state and proposes creating everything. That is what makes destroy-and-rebuild cycles work for temporary environments.

#### Distractor Analysis
- **Why A is incorrect**: Terraform never edits your configuration.
- **Why B is incorrect**: Each object is removed from state as soon as it is destroyed.
- **Why D is incorrect**: The empty state is perfectly usable as it is.
</details>

---

### Question 21 (Objective 3g)

An editor plugin sends the contents of an unsaved buffer to Terraform and needs the formatted text back on standard output.

**Which command does this?**

- **A.** `terraform fmt -write=false`
- **B.** `terraform fmt -`
- **C.** `terraform fmt -diff -check`
- **D.** `terraform console`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
How do you format text that is not yet a file? Pass `-` as the target. `terraform fmt -` reads configuration from standard input and writes the canonical version to standard output, which is how editor integrations format a buffer before it is saved.

#### Distractor Analysis
- **Why A is incorrect**: `-write=false` lists the files in the directory that would change. It does not read standard input.
- **Why C is incorrect**: Those options report on files on disk.
- **Why D is incorrect**: `console` evaluates expressions. It does not format code.
</details>

---
