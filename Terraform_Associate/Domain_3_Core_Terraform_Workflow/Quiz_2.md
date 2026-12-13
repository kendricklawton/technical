# Domain 3 — Quiz 2: Core Terraform Workflow

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 21 exam-style questions (13 multiple choice · 4 multiple answer · 4 true/false) · about 1 minute each · answers hidden · full distractor analysis

---

### Question 1 (Objective 3a)

While writing a configuration, an engineer wants to see what `cidrsubnet(var.vpc_cidr, 8, 2)` returns with the configuration's real variable values, without planning or changing anything.

**Which command should they use?**

- **A.** `terraform validate`
- **B.** `terraform console`
- **C.** `terraform plan -refresh=false`
- **D.** `terraform output`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Where can you try out an expression while writing? In `terraform console`, an interactive prompt that evaluates expressions against the configuration's variables, locals and state. Entering `cidrsubnet(var.vpc_cidr, 8, 2)` prints the result, for example `"10.0.2.0/24"` when `vpc_cidr` is `10.0.0.0/16`, and nothing is planned or changed.

#### Distractor Analysis
- **Why A is incorrect**: `validate` checks that expressions are valid, but it never prints their values.
- **Why C is incorrect**: A plan shows resource changes, not the value of an arbitrary expression.
- **Why D is incorrect**: `terraform output` prints root module outputs recorded in state. It does not evaluate new expressions.
</details>

---

### Question 2 (Objective 3b)

A CI job runs `terraform init` in a repository that commits `.terraform.lock.hcl`. The job must fail if `init` would add or change any provider selection in that file.

**Which command does this?**

- **A.** `terraform init -upgrade=false`
- **B.** `terraform init -input=false`
- **C.** `terraform providers lock -platform=linux_amd64`
- **D.** `terraform init -lockfile=readonly`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
How do you stop `init` from editing the lock file? With `-lockfile=readonly`. Terraform still installs and verifies the providers recorded in the file, but when the configuration needs a new or different selection, `init` fails with `Provider dependency changes detected` instead of writing it. CI then uses exactly the selections that were reviewed.

#### Distractor Analysis
- **Why A is incorrect**: `-upgrade=false` is the default. `init` still records providers that are new to the configuration.
- **Why B is incorrect**: `-input=false` disables prompts. It does not protect the lock file.
- **Why C is incorrect**: `providers lock` writes selections and checksums into the lock file, the opposite of what is needed.
</details>

---

### Question 3 (Objective 3c)

An engineer typed `instanse_type = "t3.micro"` in an `aws_instance` block. The CI job that checks pull requests has no AWS credentials.

**Which command reports the mistake in that job?**

- **A.** `terraform validate`, which reports `Unsupported argument`
- **B.** `terraform fmt -check`, which reports the line as unformatted
- **C.** `terraform init`, which compares arguments with the provider schema
- **D.** Only `terraform plan`, because argument names are checked by the AWS API

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Where does Terraform learn which arguments `aws_instance` accepts? From the provider's schema, which is available as soon as the provider is installed. `terraform validate` checks every block against those schemas without reading state or calling AWS, so it reports `Unsupported argument` for `instanse_type` and suggests `instance_type`. In a job without credentials, run `terraform init -backend=false` first to install the providers.

#### Distractor Analysis
- **Why B is incorrect**: `fmt` checks layout only. A misspelled argument can be perfectly formatted.
- **Why C is incorrect**: `init` installs providers and modules. It succeeds even when a resource block contains an unknown argument.
- **Why D is incorrect**: Argument names are checked locally against the provider schema. The AWS API is never asked.
</details>

---

### Question 4 (Objective 3d)

`variable "db_password"` is declared with `sensitive = true` and is passed to an `aws_db_instance`. CI runs `terraform plan -var-file=secrets.tfvars -out=tfplan` and uploads `tfplan` as a build artifact that every developer can download.

**What is the risk?**

- **A.** None, because Terraform encrypts every saved plan file with a key from the state backend
- **B.** None, because a saved plan records only resource addresses and planned actions
- **C.** The file holds variable and attribute values, sensitive ones included, unencrypted
- **D.** Only a hash of each sensitive value is saved, so the password cannot be recovered

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
What must a saved plan contain? Everything needed to apply it later: the configuration, the input variable values, a snapshot of the prior state and the planned values. Sensitive values are stored unencrypted, just as they are in state, so the artifact must be protected like the state itself. Ephemeral variables are the exception, because Terraform never writes them to a plan.

#### Distractor Analysis
- **Why A is incorrect**: Terraform does not encrypt plan files. Protection at rest depends on where you store them.
- **Why B is incorrect**: A saved plan must hold the exact values it will apply, so it includes variable values and planned attributes.
- **Why D is incorrect**: Terraform stores the actual values, not hashes, because it needs them to apply the plan exactly.
</details>

---

### Question 5 (Objective 3e)

**True or False:** At the `terraform apply` approval prompt, typing `y` approves the plan.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
How strict is the prompt? Terraform states "Only 'yes' will be accepted to approve." Any other answer, including `y`, ends with `Apply cancelled.` and nothing changes. Automation should not type at the prompt at all; it should apply a saved plan or use `-auto-approve`.

#### Distractor Analysis
- **Why A (True) is incorrect**: Only the exact word `yes` approves the plan.
</details>

---

### Question 6 (Objective 3f)

A configuration manages `aws_subnet.app` and `aws_instance.web`, which sets `subnet_id = aws_subnet.app.id`.

**In what order does `terraform destroy` remove them?**

- **A.** The subnet first, because it was created first
- **B.** The instance first, then the subnet
- **C.** Both at the same time, because destroy ignores dependencies
- **D.** In alphabetical order of their resource addresses

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Why does order matter when tearing down? A subnet cannot be deleted while an instance still uses it. Terraform destroys in reverse dependency order: the instance depends on the subnet, so the instance is destroyed first and the subnet only after that finishes. Resources with no dependency between them are still destroyed in parallel.

#### Distractor Analysis
- **Why A is incorrect**: Destruction reverses the creation order. Deleting the subnet first would fail while the instance uses it.
- **Why C is incorrect**: Destroy uses the same dependency graph as create, reversed. Only independent resources run at the same time.
- **Why D is incorrect**: Addresses and names never decide the order.
</details>

---

### Question 7 (Objective 3g)

A CI job must fail when any `.tf` file in the working directory is not in canonical format, and it must not modify the files.

**Which command does this?**

- **A.** `terraform fmt`
- **B.** `terraform fmt -diff`
- **C.** `terraform validate -json`
- **D.** `terraform fmt -check`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What does `-check` change about `fmt`? It turns the command into a test. Terraform lists the files that are not canonically formatted, changes nothing, and exits with status `3`, so the CI job fails. Without `-check`, `fmt` rewrites the files and exits `0`.

#### Distractor Analysis
- **Why A is incorrect**: Plain `fmt` rewrites the files and succeeds, so the job passes and the files change.
- **Why B is incorrect**: `-diff` displays the changes, but the files are still rewritten.
- **Why C is incorrect**: `validate` checks whether the configuration is correct and ignores formatting.
</details>

---

### Question 8 (Objective 3a)

**Which TWO commands can change real infrastructure? (Select TWO)**

- **A.** `terraform plan`
- **B.** `terraform apply`
- **C.** `terraform validate`
- **D.** `terraform init`
- **E.** `terraform destroy`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: B, E**

#### Explanation
Which commands act on remote objects? Only those that execute a plan: `terraform apply`, with or without a saved plan file, and `terraform destroy`, which is `terraform apply -destroy` under another name. Everything else in the core workflow prepares, checks or previews.

#### Distractor Analysis
- **Why A is incorrect**: `plan` reads remote objects during the refresh but never changes them or the state file.
- **Why C is incorrect**: `validate` works only with the configuration files and the provider schemas.
- **Why D is incorrect**: `init` installs providers and modules and configures the backend. It plans and applies nothing.
</details>

---

### Question 9 (Objective 3b)

**True or False:** Running `terraform init` again in an initialized directory upgrades each provider to the newest version that its constraint allows.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
What does a repeated `init` do with providers that are already locked? It reuses the versions recorded in `.terraform.lock.hcl`, as long as they still satisfy the constraints. Running `init` again is safe and common, because it picks up new modules, new providers and backend changes. Moving to newer provider versions takes `terraform init -upgrade`.

#### Distractor Analysis
- **Why A (True) is incorrect**: Without `-upgrade`, `init` keeps the locked selections even when newer matching releases exist.
</details>

---

### Question 10 (Objective 3c)

**Which TWO problems does `terraform validate` report? (Select TWO)**

- **A.** A required argument is missing from a resource block
- **B.** The AMI ID in an `aws_instance` block does not exist in the region
- **C.** An expression refers to a resource that is not declared anywhere
- **D.** The S3 bucket name in a resource block is already taken by another account
- **E.** The pipeline's IAM role lacks permission to create the resources

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, C**

#### Explanation
What can be checked without contacting a cloud API? Anything the configuration files and provider schemas can answer: syntax, missing required arguments, unknown arguments, type errors and references to things that are not declared. Whether an image exists, a name is free or a role has permission can be answered only by the remote API, so those errors appear during plan or apply.

#### Distractor Analysis
- **Why B is incorrect**: Only the EC2 API knows whether the AMI exists, and `validate` never calls it.
- **Why D is incorrect**: S3 checks bucket names only when the bucket is created.
- **Why E is incorrect**: The API checks permissions on each request during plan or apply.
</details>

---

### Question 11 (Objective 3d)

A plan contains the line `<= data "aws_ami" "app" {`.

**What does `<=` mean?**

- **A.** Terraform will read the data source during apply, because its arguments depend on values not yet known
- **B.** Terraform will delete the object that the data source describes
- **C.** Terraform will import the object that the data source describes into state during apply
- **D.** Terraform will replace the data source during apply, because one of its arguments changed since the last run

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
When does Terraform normally read a data source? During planning. It postpones the read to the apply step only when the data source's arguments depend on values that are unknown until then, such as an attribute of a resource that has not been created yet. The plan marks this with `<=` and the note `(config refers to values not yet known)`, and the data source's attributes show `(known after apply)`.

#### Distractor Analysis
- **Why B is incorrect**: Data sources only read; they never delete anything. A destroy is shown with `-`.
- **Why C is incorrect**: Imports appear as import actions in the plan, not as `<=`.
- **Why D is incorrect**: Data sources are read again, never replaced. Replacement (`-/+`) applies to managed resources.
</details>

---

### Question 12 (Objective 3e)

CI saved a plan with `terraform plan -var="instance_count=3" -out=tfplan`. The release job then runs `terraform apply -var="instance_count=4" tfplan`.

**What happens?**

- **A.** Terraform applies 4 instances, because command-line values take precedence
- **B.** Terraform applies 3 instances and ignores the new value with a warning
- **C.** Terraform refuses, because the value differs from the one saved in the plan
- **D.** Terraform discards the saved plan and creates a new one that uses the new value

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
What does a saved plan already contain? The values of its input variables. Changing one at apply time would mean applying something other than what was reviewed, so Terraform stops with `Can't change variable when applying a saved plan`. Passing the same value again is accepted, but a different value never is. To use 4 instances, create and review a new plan.

#### Distractor Analysis
- **Why A is incorrect**: A saved plan is fixed. Command-line precedence matters only while a plan is being created.
- **Why B is incorrect**: Terraform does not silently ignore the value. It refuses to continue.
- **Why D is incorrect**: `apply` never plans again when it is given a plan file.
</details>

---

### Question 13 (Objective 3f)

A configuration manages an instance and a bucket, reads an existing VPC with a `data "aws_vpc"` block, and calls a child module that creates a queue. A security group in the same account was created by hand.

**Which TWO objects does `terraform destroy` leave in place? (Select TWO)**

- **A.** The instance, whose block has `lifecycle { ignore_changes = all }`
- **B.** The queue created by the child module
- **C.** The VPC read by the data source
- **D.** The security group created by hand
- **E.** The bucket, which another resource references

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: C, D**

#### Explanation
What does destroy operate on? Exactly the managed resource instances recorded in this state, including those inside child modules. A data source only reads an existing object, so the VPC is not managed and survives. The hand-made security group was never in this state, so Terraform does not know it exists.

#### Distractor Analysis
- **Why A is incorrect**: `ignore_changes` only stops Terraform from updating attributes. The instance is still destroyed; `prevent_destroy` is the setting that blocks destruction.
- **Why B is incorrect**: Resources in child modules are part of the configuration's state, so they are destroyed too.
- **Why E is incorrect**: References only affect the order. The bucket is destroyed after the resources that depend on it.
</details>

---

### Question 14 (Objective 3g)

**True or False:** `terraform fmt` can run in a directory where `terraform init` has never been run.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
What does `fmt` need? Only the files. It parses each `.tf` and `.tfvars` file in the directory and rewrites its layout, without loading providers, modules or the backend. That makes it a good first CI step or pre-commit hook.

#### Distractor Analysis
- **Why B (False) is incorrect**: `fmt` never uses `.terraform`, providers or state, so it does not depend on `init`.
</details>

---

### Question 15 (Objective 3a)

An engineer creates `network/vpc.tf`, inside a subdirectory of the working directory, with a new resource. They run `terraform plan` from the working directory, and the plan shows `No changes.`

**Why does the plan ignore the new resource?**

- **A.** New files are loaded only after `terraform init -upgrade` registers them
- **B.** Resource blocks must be declared in `main.tf`
- **C.** The new resource needs a `depends_on` argument before Terraform will plan it
- **D.** Terraform loads only the `.tf` files in the working directory itself, not those in subdirectories

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What is the root module? All `.tf` files directly in the working directory, merged together, whatever their names. A subdirectory is a separate module that Terraform uses only when a `module` block calls it, for example with `source = "./network"`. Move the file up a level, or call the directory as a module.

#### Distractor Analysis
- **Why A is incorrect**: Terraform reads the configuration files on every command. `init` does not register files.
- **Why B is incorrect**: Any `.tf` file in the working directory can hold resources. `main.tf` is only a naming convention.
- **Why C is incorrect**: `depends_on` only orders resources that Terraform has already loaded.
</details>

---

### Question 16 (Objective 3b)

**What does the `.terraform` directory in a working directory contain after `terraform init`?**

- **A.** The state file and its backup, when the local backend is used
- **B.** Installed provider plugins, downloaded modules and the backend initialization data
- **C.** The dependency lock file, together with copies of the plan files saved by earlier `plan -out` runs
- **D.** A cached copy of every `.tf` file, used when the originals are edited

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What does `init` put in `.terraform`? The things it can always recreate: provider packages under `.terraform/providers`, modules under `.terraform/modules`, and data about the initialized backend. That is why the directory is never committed. The lock file and the local state file live next to the configuration, not inside `.terraform`.

#### Distractor Analysis
- **Why A is incorrect**: The local backend stores `terraform.tfstate` and its backup in the working directory itself (and under `terraform.tfstate.d` for other workspaces).
- **Why C is incorrect**: `.terraform.lock.hcl` lives in the working directory and is committed. Plan files go wherever `-out` puts them.
- **Why D is incorrect**: Terraform always reads the `.tf` files directly and keeps no copies.
</details>

---

### Question 17 (Objective 3c)

**True or False:** `terraform plan` validates the configuration as part of planning, so an invalid configuration fails the plan even if `terraform validate` was never run.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
Is `validate` a required step? No. Every plan starts by loading and validating the configuration, so syntax, reference and type errors stop it. `validate` exists so that you can run the same check earlier and more cheaply, without state, credentials or a backend, which suits editors and CI jobs.

#### Distractor Analysis
- **Why B (False) is incorrect**: `plan` performs the same validation itself before it plans anything.
</details>

---

### Question 18 (Objective 3d)

A working directory contains `main.tf`, `terraform.tfvars`, `prod.tfvars`, `dev.auto.tfvars`, `terraform.tfvars.example`, and a `vars/` subdirectory with its own `terraform.tfvars`.

**Which TWO files does `terraform plan` load automatically? (Select TWO)**

- **A.** `terraform.tfvars`
- **B.** `prod.tfvars`
- **C.** `vars/terraform.tfvars`
- **D.** `terraform.tfvars.example`
- **E.** `dev.auto.tfvars`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, E**

#### Explanation
Which variable files need no flag? `terraform.tfvars` (or `terraform.tfvars.json`) and any file ending in `.auto.tfvars` (or `.auto.tfvars.json`) in the working directory. Every other file must be passed explicitly, for example `-var-file=prod.tfvars`.

#### Distractor Analysis
- **Why B is incorrect**: A file with any other name, such as `prod.tfvars`, loads only with `-var-file`.
- **Why C is incorrect**: Files in subdirectories are never loaded automatically.
- **Why D is incorrect**: The name must end exactly in `.tfvars` or `.tfvars.json`, so `.example` files are ignored.
</details>

---

### Question 19 (Objective 3e)

During `terraform apply`, an instance is created, but its `remote-exec` provisioner fails with a timeout.

**What does the next `terraform plan` propose for the instance?**

- **A.** Replacing it, because Terraform marked the instance as tainted
- **B.** No change, because the instance itself was created successfully
- **C.** Running only the provisioner again, on the existing instance
- **D.** An error until the instance is removed with `terraform state rm`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Can an instance whose setup failed be trusted? Terraform assumes not. When a creation-time provisioner fails, the resource is recorded in state but marked as tainted, so the next plan shows it with `-/+` and the note that it is tainted and must be replaced. The replacement runs the provisioner again on a fresh instance. A provisioner with `on_failure = continue` would leave the resource untainted.

#### Distractor Analysis
- **Why B is incorrect**: The instance exists, but the failed provisioner tainted it, and tainted resources are replaced.
- **Why C is incorrect**: Provisioners run as part of creating a resource. Terraform cannot run one again by itself against an existing object.
- **Why D is incorrect**: A tainted resource is a normal situation that the next plan resolves by replacing it.
</details>

---

### Question 20 (Objective 3f)

A team no longer needs `aws_s3_bucket.reports` and wants it gone for good, while every other resource stays.

**What is the correct way to do this?**

- **A.** Run `terraform destroy -target=aws_s3_bucket.reports` and leave the block in the configuration
- **B.** Run `terraform state rm aws_s3_bucket.reports`, then delete the block
- **C.** Delete the bucket's block from the configuration, then run `terraform apply`
- **D.** Add `lifecycle { prevent_destroy = false }` to the block, then run `terraform apply`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
What makes a removal permanent? A change to the configuration. With the block gone, the plan proposes destroying the bucket because it is no longer declared, and every later plan agrees. A targeted destroy removes the bucket once, but the block still declares it, so the next apply creates it again.

#### Distractor Analysis
- **Why A is incorrect**: The block still declares the bucket, so the next ordinary apply recreates it.
- **Why B is incorrect**: `state rm` only makes Terraform forget the bucket. The bucket keeps existing, unmanaged.
- **Why D is incorrect**: `prevent_destroy = false` is already the default, and it destroys nothing by itself.
</details>

---

### Question 21 (Objective 3g)

A Git pre-commit hook must rewrite every unformatted `.tf` file in the directory and print nothing.

**Which command does this?**

- **A.** `terraform fmt -check`
- **B.** `terraform fmt -list=false`
- **C.** `terraform fmt -write=false`
- **D.** `terraform fmt -diff`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What does a plain `terraform fmt` print? The name of each file it rewrites. `-list=false` turns that list off, so the hook rewrites the files silently and exits with status 0.

#### Distractor Analysis
- **Why A is incorrect**: `-check` changes nothing. It reports unformatted files and exits with status 3.
- **Why C is incorrect**: `-write=false` leaves every file unchanged.
- **Why D is incorrect**: `-diff` rewrites the files, but it also prints a diff for each one.
</details>

---
