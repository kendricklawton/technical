# Domain 3 — Quiz 1: Core Terraform Workflow

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 21 exam-style questions (13 multiple choice · 4 multiple answer · 4 true/false) · about 1 minute each · answers hidden · full distractor analysis

---

### Question 1 (Objective 3a)

A CI pipeline starts on a fresh runner, and the configuration uses an S3 backend. The pipeline must fail fast on style or configuration errors and apply exactly the plan that reviewers approved. Commands omit the `terraform` prefix.

**Which job order meets these requirements?**

- **A.** `fmt -check` → `init` → `validate` → `plan -out=tfplan` → approval → `apply tfplan`
- **B.** `validate` → `init` → `fmt -check` → `plan -out=tfplan` → approval → `apply tfplan`
- **C.** `fmt -check` → `init` → `validate` → `plan` → approval → `apply -auto-approve`
- **D.** `fmt -check` → `init -backend=false` → `validate` → `plan -out=tfplan` → approval → `apply tfplan`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What does each step need from the one before it? `fmt -check` reads files only, so it can run first without initialization. `validate` needs installed providers and modules, so it must follow `init`. `plan -out=tfplan` reads state through the backend and saves the exact proposed actions for review. `apply tfplan` performs only those actions without prompting, and it refuses to run if the state changed after the plan was saved. This is Write, Plan, Apply, with the review in the middle.

#### Distractor Analysis
- **Why B is incorrect**: On a fresh runner `validate` fails before `init`, because no providers are installed yet.
- **Why C is incorrect**: `apply -auto-approve` without a plan file creates a new plan at apply time, which can differ from the reviewed one.
- **Why D is incorrect**: `init -backend=false` is fine for `validate`, but `plan` must read state, so it stops with "Backend initialization required".
</details>

---

### Question 2 (Objective 3b)

A working directory has a partial `backend "s3" {}` block and calls one registry module. The lock file records `hashicorp/aws` 6.14.0, although 6.22.0 also satisfies the version constraint.

**Which TWO actions does `terraform init -backend-config=prod.s3.tfbackend` perform? (Select TWO)**

- **A.** Refreshes every resource in state so the first plan starts from current data
- **B.** Creates the S3 bucket named in `prod.s3.tfbackend` if it does not exist yet
- **C.** Downloads the registry module into the `.terraform/modules` directory
- **D.** Prompts for every input variable that has no default and no supplied value
- **E.** Installs `hashicorp/aws` 6.14.0, the version recorded in the lock file

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: C, E**

#### Explanation
What is `init` responsible for? Preparing the working directory. It configures the backend by merging the partial block with `prod.s3.tfbackend`, installs child modules into `.terraform/modules`, and installs providers. An existing lock file entry wins, so Terraform installs the recorded 6.14.0 and selects a newer version only with `-upgrade`. `init` is safe to run repeatedly and never changes infrastructure.

#### Distractor Analysis
- **Why A is incorrect**: Refreshing happens during `plan` and `apply`, not during `init`.
- **Why B is incorrect**: A backend's storage must already exist. Terraform does not create the state bucket.
- **Why D is incorrect**: `init` does not evaluate input variables. `plan` or `apply` asks for missing values later.
</details>

---

### Question 3 (Objective 3b)

The lock file records `hashicorp/aws` 6.14.0, and the version constraint also allows 6.22.0. An engineer adds `hashicorp/random` to `required_providers`, and `terraform plan` fails with `Inconsistent dependency lock file`.

**Which command installs `hashicorp/random` without changing the AWS provider version?**

- **A.** `terraform init -upgrade`
- **B.** `terraform providers lock`
- **C.** `terraform get`
- **D.** `terraform init`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Does a plain `terraform init` ignore new providers? No. It installs every required provider that has no selection yet, records the new selection in `.terraform.lock.hcl`, and reuses every existing selection ("Reusing previous version of hashicorp/aws from the dependency lock file"). Only `-upgrade` reselects providers that are already locked. Commit the lock file afterwards; its diff adds only `hashicorp/random`.

#### Distractor Analysis
- **Why A is incorrect**: It fixes the error, but `-upgrade` also moves `hashicorp/aws` to 6.22.0, the newest version the constraint allows.
- **Why B is incorrect**: `terraform providers lock` updates the lock file but installs nothing, so the next plan still fails because the provider is not installed.
- **Why C is incorrect**: `terraform get` installs modules only, never providers.
</details>

---

### Question 4 (Objective 3c)

**Which problem does `terraform validate` report?**

- **A.** A required input variable has no value supplied anywhere
- **B.** An output references `aws_lb.public.dns_nam`, which `aws_lb` does not export
- **C.** `instance_type = "t3.mircro"`, which the EC2 API rejects at create time
- **D.** The deployment role lacks `s3:PutBucketPolicy`, so the apply fails with `AccessDenied`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What can `validate` check without variable values, state, or credentials? Syntax and internal consistency: block structure, argument names, types, and references, checked against the installed provider schemas. An attribute that the `aws_lb` schema does not define fails with `Unsupported attribute`. Anything that depends on real values or a real API is outside its reach.

#### Distractor Analysis
- **Why A is incorrect**: `validate` does not need variable values. A missing value is reported by `plan`.
- **Why C is incorrect**: The value is a valid string. Only the EC2 API knows that the instance type does not exist.
- **Why D is incorrect**: AWS checks permissions during apply. `validate` makes no remote calls.
</details>

---

### Question 5 (Objective 3c)

A module's CI runner has no cloud credentials and cannot reach the S3 backend declared in the configuration.

**Which commands check that the configuration is valid?**

- **A.** `terraform init -backend=false`, then `terraform validate`
- **B.** `terraform validate` alone, without running `init`
- **C.** `terraform init`, then `terraform validate`
- **D.** `terraform init -backend=false`, then `terraform plan -refresh=false`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Which parts of `init` does validation depend on? Provider schemas and module sources, but not the backend. `terraform init -backend=false` installs providers and modules and skips backend configuration, so `terraform validate` can check every block and reference without touching the S3 bucket. This is the documented pattern for validating reusable modules in CI.

#### Distractor Analysis
- **Why B is incorrect**: `validate` needs installed providers to check resource schemas, so it fails on a fresh runner.
- **Why C is incorrect**: A plain `init` always initializes the configured backend and fails without access to it.
- **Why D is incorrect**: `plan` must read state through the backend, and it needs provider credentials.
</details>

---

### Question 6 (Objective 3d)

A configuration has never been applied. `aws_lb_listener.https` references `aws_lb.api`, `aws_lb_target_group.api`, and `aws_acm_certificate.api`. `aws_route53_record.api` also references `aws_lb.api`.

**Which resources does `terraform plan -target=aws_lb_listener.https` include?**

- **A.** Only the listener
- **B.** All five resources in the configuration
- **C.** The listener, the load balancer, the target group, and the certificate
- **D.** The listener, the load balancer, and the Route 53 record

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Can Terraform create a listener without its load balancer? No, so targeting must include everything the target depends on. Terraform selects the given address and extends the selection to its direct and indirect dependencies: the load balancer, target group, and certificate. The Route 53 record depends on the load balancer but not on the listener, so it is left out. Because this leaves the configuration partly applied, `-target` is meant for exceptional situations such as recovering from mistakes.

#### Distractor Analysis
- **Why A is incorrect**: A listener cannot exist without its dependencies, so Terraform includes them automatically.
- **Why B is incorrect**: `-target` narrows the plan to the target and its dependencies.
- **Why D is incorrect**: Targeting follows the target's dependencies, not other resources that share an upstream object.
</details>

---

### Question 7 (Objective 3d)

`aws_instance.worker` uses `count = 4`. The instance at index 2 has a corrupted disk, but the configuration has not changed.

**Which TWO approaches make Terraform rebuild only that instance without leaving an unmanaged instance behind? (Select TWO)**

- **A.** `terraform apply -replace='aws_instance.worker[2]'`
- **B.** `terraform apply -target='aws_instance.worker[2]'`
- **C.** `terraform state rm 'aws_instance.worker[2]'`, then `terraform apply`
- **D.** `terraform taint 'aws_instance.worker[2]'`, then `terraform apply`
- **E.** `terraform apply -refresh-only`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, D**

#### Explanation
How do you force a replacement when the configuration has not changed? `-replace=ADDRESS` plans a destroy and a create for that one instance, and the plan shows both for review. `terraform taint` still works in Terraform 1.12. It marks the instance in state, and the next apply replaces it. It is deprecated in favour of `-replace` because it changes state before anyone has seen a plan.

#### Distractor Analysis
- **Why B is incorrect**: Nothing in the configuration changed, so a targeted plan for that instance shows no changes.
- **Why C is incorrect**: `terraform state rm` makes Terraform forget the instance, which keeps running unmanaged while the apply creates a new one.
- **Why E is incorrect**: Refresh-only mode updates state to match remote objects. It never creates or replaces anything.
</details>

---

### Question 8 (Objective 3d)

At 09:00 a pipeline ran `terraform plan -out=tfplan`. At 10:30 a colleague applied an unrelated hotfix against the same state. At 11:00 the pipeline runs `terraform apply tfplan`.

**What happens at 11:00?**

- **A.** Terraform re-plans against the new state and applies the result
- **B.** Terraform applies the saved plan and reverts the hotfix
- **C.** Terraform merges the hotfix into the plan and prompts for approval
- **D.** Terraform rejects the plan as stale, so a new plan is required

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What does a saved plan promise? That exactly the reviewed actions run against exactly the state they were computed from. The 10:30 apply wrote a new state snapshot, so the plan's assumptions no longer hold. Terraform stops with "Saved plan is stale", and the pipeline must create a new plan and get it reviewed.

#### Distractor Analysis
- **Why A is incorrect**: Applying a saved plan never re-plans. That safety property is the reason to save plans.
- **Why B is incorrect**: Terraform does not apply a plan against state it was not computed from.
- **Why C is incorrect**: There is no merge step. A plan file cannot change once it is written.
</details>

---

### Question 9 (Objective 3d)

One `apply` creates a Route 53 zone and 60 records that each reference only the zone. The Route 53 API returns `Throttling: Rate exceeded`, and the configuration cannot be changed.

**Which command reduces the number of concurrent API calls?**

- **A.** `terraform apply -parallelism=3`
- **B.** `terraform apply -refresh=false`
- **C.** `terraform apply -lock=false`
- **D.** `terraform apply -target=aws_route53_zone.main`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Why do 60 records hit the API at once? Terraform walks the dependency graph in parallel. As soon as the zone exists, every record is eligible, and by default up to 10 operations run at once. `-parallelism=3` lowers that limit for the run without touching the configuration, trading speed for fewer simultaneous requests.

#### Distractor Analysis
- **Why B is incorrect**: `-refresh=false` skips reading existing objects. It does not change how many creates run at once.
- **Why C is incorrect**: `-lock=false` disables state locking, which coordinates separate Terraform runs, not API calls within one run. It is also unsafe.
- **Why D is incorrect**: Targeting the zone plans only the zone, so the records are not created at all.
</details>

---

### Question 10 (Objective 3e)

`terraform apply` is creating five instances with `for_each`. Three are created, and then the API returns `InstanceLimitExceeded` for the other two. The quota is raised an hour later.

**What does the next `terraform apply` propose?**

- **A.** Create all five instances, because the failed run was rolled back
- **B.** Create only the two missing instances
- **C.** Replace the three created instances, because the run failed
- **D.** Import the three created instances, because they are not in state

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Is an apply a transaction? No. Terraform updates state as each object is created and saves that state even when the run ends with an error. The three instances are therefore in state, and the two failed ones were never created. The next plan compares the configuration (five instances) with state (three) and proposes two creates.

#### Distractor Analysis
- **Why A is incorrect**: Terraform does not undo completed operations when another operation fails.
- **Why C is incorrect**: An object is marked tainted only when its own creation partly fails, for example when a provisioner errors. A sibling's failure does not taint it.
- **Why D is incorrect**: A failed apply still saves the successful changes, so there is nothing to import.
</details>

---

### Question 11 (Objective 3f)

**True or False:** When one resource has `prevent_destroy = true`, `terraform destroy` deletes all the other resources and leaves the protected one in place.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
Can Terraform apply a destroy plan that violates a lifecycle rule? No. `prevent_destroy` turns any plan that would destroy that resource into a planning error. The plan fails as a whole, so nothing is destroyed, not even independent resources, and `-auto-approve` does not change that. To tear the environment down, you must first remove the setting.

#### Distractor Analysis
- **Why A (True) is incorrect**: Terraform does not skip the protected resource and continue. The error stops the entire destroy plan.
</details>

---

### Question 12 (Objective 3g)

**True or False:** By default, `terraform fmt -check` also checks the `.tf` files in subdirectories such as `modules/network/`.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
Which directories does `terraform fmt` examine? Only the current directory, unless you add `-recursive`. `terraform fmt -check -recursive` scans subdirectories too, lists every file that needs formatting without rewriting it, and exits with status 3 when any file needs changes. This is the usual CI gate.

#### Distractor Analysis
- **Why A (True) is incorrect**: Without `-recursive`, files under `modules/` are never examined, so the check can pass while they are badly formatted.
</details>

---

### Question 13 (Objective 3a)

While writing new resources, an engineer wants to see after each edit whether Terraform would create, update, or replace anything, without changing infrastructure.

**Which command provides that feedback?**

- **A.** `terraform validate`
- **B.** `terraform show`
- **C.** `terraform graph`
- **D.** `terraform plan`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Which command compares the edited configuration with real infrastructure? `terraform plan`. It refreshes the tracked objects, compares them with the configuration, and lists each proposed action (create, update in place, replace, destroy) without changing anything. Running it after each edit is the feedback loop of the Write stage.

#### Distractor Analysis
- **Why A is incorrect**: `validate` checks syntax and internal consistency, but it computes no resource actions.
- **Why B is incorrect**: Without a plan file, `terraform show` prints the current state, not the effect of your edits.
- **Why C is incorrect**: `terraform graph` outputs the dependency graph in DOT format. It does not show proposed changes.
</details>

---

### Question 14 (Objective 3e)

In an initialized working directory, an engineer runs `terraform apply` with no plan file and no options, then approves the plan.

**Which TWO things does Terraform do? (Select TWO)**

- **A.** Upgrades providers to the newest allowed versions before planning
- **B.** Creates a new plan, displays it, and waits for the engineer to type `yes`
- **C.** Skips refreshing, because `apply` trusts the state from the last run
- **D.** Rewrites the configuration files in canonical format before planning
- **E.** Records the results, including new resource IDs and root outputs, in state

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: B, E**

#### Explanation
What does `apply` do when you don't give it a plan? It plans first: it refreshes, computes the changes, prints them, and asks `Do you want to perform these actions?`, continuing only on `yes` (or with `-auto-approve`). After making the changes, it writes the new state, including the IDs and attributes of created objects and the root module's output values.

#### Distractor Analysis
- **Why A is incorrect**: `apply` never runs `init`, and only `init -upgrade` upgrades providers.
- **Why C is incorrect**: `apply` refreshes by default, just like `plan`. `-refresh=false` turns that off.
- **Why D is incorrect**: Formatting is a separate command, `terraform fmt`. `apply` never edits your files.
</details>

---

### Question 15 (Objective 3f)

A CI wrapper allows only the `plan` and `apply` subcommands.

**Which TWO approaches destroy every resource in the configuration, as `terraform destroy` would? (Select TWO)**

- **A.** `terraform apply -destroy`
- **B.** `terraform plan -destroy`
- **C.** `terraform plan -destroy -out=d.tfplan`, then `terraform apply d.tfplan`
- **D.** `terraform apply -refresh-only`
- **E.** Remove each resource with `terraform state rm`, then run `terraform apply`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, C**

#### Explanation
What is `terraform destroy`, really? The documentation calls it a convenience alias for `terraform apply -destroy`: it plans the destruction of every managed object, asks for confirmation, and destroys the objects in reverse dependency order. A destroy plan can also be saved with `plan -destroy -out` and applied later, which is the reviewed version of the same operation.

#### Distractor Analysis
- **Why B is incorrect**: `plan -destroy` only previews the destruction. Without applying it, nothing is destroyed.
- **Why D is incorrect**: A refresh-only apply updates state from real infrastructure and never destroys anything.
- **Why E is incorrect**: `state rm` is not allowed by the wrapper. It also only makes Terraform forget each object, and the next `apply` would create everything again while the originals keep running.
</details>

---

### Question 16 (Objective 3g)

**Which change does `terraform fmt` NOT make?**

- **A.** Renaming the resource `webServer` to `web_server`
- **B.** Converting tab or four-space indentation to two spaces
- **C.** Removing extra spaces around `=`, as in `ami   =   var.ami_id`
- **D.** Aligning the `=` signs of consecutive single-line arguments

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Does a formatter enforce naming conventions? No. `terraform fmt` rewrites indentation, spacing, and alignment, but it never renames identifiers. Renaming a resource changes its address, so you must do it yourself, together with a `moved` block, or Terraform plans to destroy `webServer` and create `web_server`.

#### Distractor Analysis
- **Why B is incorrect**: `fmt` converts indentation to two spaces per level.
- **Why C is incorrect**: `fmt` normalizes the spacing around `=`.
- **Why D is incorrect**: `fmt` aligns the `=` signs of consecutive single-line arguments.
</details>

---

### Question 17 (Objective 3a)

**True or False:** A successful `terraform plan` changes neither real infrastructure nor the state file.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
Which step of the workflow actually changes anything? Apply. `terraform plan` refreshes objects in memory and computes the proposed actions, but it writes nothing to state and calls no create, update, or delete APIs. If a pull request job runs a plan and the change is merged without an apply, nothing has been provisioned.

#### Distractor Analysis
- **Why B (False) is incorrect**: Refresh results inside a plan are not persisted. Only an apply, including a refresh-only apply, writes state.
</details>

---

### Question 18 (Objective 3c)

**True or False:** `terraform validate` reports a reference to an undeclared variable, such as `var.regoin`, even when no variable values are supplied.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
Does Terraform need a value to know that a name doesn't exist? No. The module's `variable` blocks define which names exist, so `validate` reports `Reference to undeclared input variable` without any values. It does not require values for declared variables either.

#### Distractor Analysis
- **Why B (False) is incorrect**: Name resolution is part of validation's internal consistency check, and it needs no variable values, state, or credentials.
</details>

---

### Question 19 (Objective 3e)

CI saved a plan that sets an argument to `"alpha"`. Before the release job runs `terraform apply reviewed.tfplan`, someone edits the configuration to `"beta"`. The state has not changed.

**What does the apply do?**

- **A.** Applies `"beta"` after re-planning from the edited files
- **B.** Prompts for approval because the configuration changed
- **C.** Applies `"alpha"`, the value recorded in the saved plan
- **D.** Fails because the edit made the saved plan stale

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
What does saved-plan mode execute? The decisions recorded in the plan file, including the original value `"alpha"`. Terraform does not re-read the edited files to build a new plan. The next normal plan will propose changing the value to `"beta"`.

#### Distractor Analysis
- **Why A is incorrect**: Applying a saved plan never builds a new plan from the edited files.
- **Why B is incorrect**: Applying a saved plan file skips the interactive approval.
- **Why D is incorrect**: A plan becomes stale when the state changes. Editing source files does not write state.
</details>

---

### Question 20 (Objective 3f)

A configuration manages a network, a service that references the network, and an independent cache.

**Which objects does `terraform destroy -target` on the network plan to destroy?**

- **A.** The network only
- **B.** The network and the service that depends on it
- **C.** The network, the service, and the cache
- **D.** The service only, leaving the network in place

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What must go before a network can be deleted? Everything that depends on it. When you target an object for destruction, Terraform includes the objects that depend on it, here the service. The cache has no dependency path to the network, so it stays.

#### Distractor Analysis
- **Why A is incorrect**: Destroy targeting also includes the dependents of the selected object.
- **Why C is incorrect**: The independent cache is outside the targeted destroy graph.
- **Why D is incorrect**: The targeted network itself is part of the destroy plan.
</details>

---

### Question 21 (Objective 3g)

**Which command prints the changes `terraform fmt` would make to `main.tf` as a diff, leaves the file unchanged, and exits with status 0?**

- **A.** `terraform fmt -diff main.tf`
- **B.** `terraform fmt -check -diff main.tf`
- **C.** `terraform fmt -list=false main.tf`
- **D.** `terraform fmt -write=false -diff main.tf`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Which flags control writing and showing changes independently? `-write=false` keeps the source file untouched, and `-diff` prints the changes. Without `-check`, the command exits with status 0 even when formatting would change.

#### Distractor Analysis
- **Why A is incorrect**: `-diff` alone still rewrites the file.
- **Why B is incorrect**: `-check` exits with status 3 when a file needs formatting.
- **Why C is incorrect**: `-list=false` only hides the list of file names. The file is still rewritten, and no diff is printed.
</details>

---
