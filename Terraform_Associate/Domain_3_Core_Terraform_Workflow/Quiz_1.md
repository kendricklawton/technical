# Domain 3 — Quiz 1: Core Terraform Workflow

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 21 scenario questions · answers hidden · full distractor analysis

---

### Question 1: Designing the pipeline (Objective 3a)

A team is building a CI/CD pipeline for its Terraform repository. Each pipeline starts on a fresh runner with no `.terraform` directory and uses that working directory throughout, and the root configuration uses an S3 backend that the runner's role can reach. The pipeline must stop early on style or configuration errors, show reviewers the exact changes, and, after a human approval, apply exactly the reviewed changes and nothing else.

Commands are shown without the `terraform` prefix.

**Which job sequence satisfies every requirement?**

- **A.** `validate` → `init` → `fmt -check` → `plan -out=tfplan` → approval → `apply tfplan`
- **B.** `fmt -check` → `init` → `validate` → `plan` → approval → `apply -auto-approve`
- **C.** `fmt -check` → `init` → `validate` → `plan -out=tfplan` → approval → `apply tfplan`
- **D.** `fmt -check` → `init -backend=false` → `validate` → `plan -out=tfplan` → approval → `apply tfplan`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
What does each step need from the one before it? `fmt -check` reads files only, so it can run first with no initialization. `validate` needs an initialized working directory (installed providers and modules), so it must follow `init`. `plan -out=tfplan` needs the backend to read state and saves the exact proposed actions, which reviewers approve. `apply tfplan` executes only those actions without prompting, and refuses to run if the state changed after the plan was saved. That is Write, then Plan, then Apply, with review in the middle.

#### Distractor Analysis
- **Why A is incorrect**: On a fresh runner `validate` fails before `init`, because no providers are installed yet.
- **Why B is incorrect**: `apply -auto-approve` creates a new plan at apply time, which can differ from the plan that was reviewed.
- **Why D is incorrect**: `init -backend=false` is fine for `validate`, but `plan` then stops with "Backend initialization required" because it must read state.
</details>

---

### Question 2: What `terraform init` does (Objective 3b)

A new engineer clones a repository and runs `terraform init -backend-config=prod.s3.tfbackend`. The configuration has a partial `backend "s3" {}` block, one registry module (`terraform-aws-modules/vpc/aws` with `version = "~> 6.0"`), and two providers. The committed `.terraform.lock.hcl` records `hashicorp/aws` 6.14.0, although 6.22.0 also satisfies the constraint.

**Which TWO actions does this `terraform init` perform? (Select TWO)**

- **A.** Refreshes every resource in state against AWS so that the first plan starts from current data
- **B.** Downloads the VPC module's source into `.terraform/modules` and records it in `modules.json`
- **C.** Creates the S3 bucket named in `prod.s3.tfbackend` when that bucket does not exist yet
- **D.** Prompts for each input variable that has no default and no value in any `.tfvars` file
- **E.** Installs `hashicorp/aws` 6.14.0 from the lock file even though 6.22.0 also matches the constraint

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: B, E**

#### Explanation
What is `init` responsible for? Preparing the working directory: it configures the backend (merging the partial block with `prod.s3.tfbackend`), installs child modules into `.terraform/modules`, and installs providers. For providers, an existing lock file entry wins, so Terraform reinstalls the recorded 6.14.0 and only selects a newer version with `-upgrade`. `init` is safe to run repeatedly and never changes infrastructure.

#### Distractor Analysis
- **Why A is incorrect**: Refreshing happens during `plan` and `apply` (or a refresh-only run), not during `init`.
- **Why C is incorrect**: Backends use storage that must already exist. Terraform does not create the state bucket for you.
- **Why D is incorrect**: `init` does not evaluate input variables. Missing values are requested later by `plan` or `apply`.
</details>

---

### Question 3: Adding a provider without upgrading others (Objective 3b)

A configuration's lock file records `hashicorp/aws` 6.14.0, and its constraints also allow the available 6.22.0 release. An engineer adds `hashicorp/random` to `required_providers` and writes a `random_id` resource. `terraform plan` stops with:

```text
Error: Inconsistent dependency lock file

The following dependency selections recorded in the lock file are
inconsistent with the current configuration:
  - provider registry.terraform.io/hashicorp/random: required by this configuration but no version is selected

To update the locked dependency selections to match a changed configuration,
run:
  terraform init -upgrade
```

The team's policy is that provider upgrades happen only in dedicated pull requests.

**Which command resolves the error without changing the AWS provider version?**

- **A.** `terraform init`, which installs `hashicorp/random`, adds it to the lock file, and reuses the locked AWS 6.14.0
- **B.** `terraform init -upgrade`, as the error text suggests, so every provider is reselected along with the new one
- **C.** `terraform providers lock`, which records `hashicorp/random` in the lock file so that the plan can continue
- **D.** `terraform get`, which downloads newly referenced dependencies into `.terraform` without touching the lock file

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Does a plain `terraform init` ignore new providers? No. It installs anything the configuration requires that has no selection yet, records the new choice in `.terraform.lock.hcl`, and reuses every existing selection ("Reusing previous version of hashicorp/aws from the dependency lock file"). Only `-upgrade` reselects the providers that are already locked. After the command, commit the lock file change, which now adds `hashicorp/random` only.

#### Distractor Analysis
- **Why B is incorrect**: It would fix the error, but `-upgrade` also moves `hashicorp/aws` to the newest version allowed by the constraint, which breaks the team's policy.
- **Why C is incorrect**: `providers lock` updates the lock file without installing anything, so the next `plan` fails with "Required plugins are not installed".
- **Why D is incorrect**: `terraform get` installs modules only. It never installs providers.
</details>

---

### Question 4: What `validate` can catch (Objective 3c)

A module's pull-request job runs `terraform init -backend=false` and then `terraform validate`. After a failed staging apply, reviewers evaluate four candidate defects.

**Which defect would `terraform validate` have reported?**

- **A.** `var.instance_type` has no default, and no value for it is supplied anywhere in the CI job's environment
- **B.** `instance_type = "t3.mircro"`, a typo that the EC2 API rejects only when the instance is actually created
- **C.** The deployment role lacks `s3:PutBucketPolicy`, so creating the bucket policy fails with `AccessDenied`
- **D.** An output references `aws_lb.public.dns_nam`, an attribute name that the `aws_lb` resource type does not export

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What can `validate` see without variables, state, or credentials? Syntax and internal consistency: block structure, argument names, types, and references, all checked against the installed provider schemas. An attribute that the `aws_lb` schema does not define fails with `Unsupported attribute`. Anything that depends on real values or real APIs is outside its reach.

#### Distractor Analysis
- **Why A is incorrect**: `validate` runs regardless of variable values, so a missing value is reported only when `plan` needs it.
- **Why B is incorrect**: The value is a well-formed string. Only the EC2 API knows that the instance type does not exist.
- **Why C is incorrect**: Permissions are checked by AWS during apply. `validate` makes no remote calls.
</details>

---

### Question 5: Validating without state access (Objective 3c)

An open-source module's pull-request pipeline must confirm that the configuration is syntactically valid and internally consistent. The runner has no cloud credentials and no access to the maintainers' S3 state bucket, and the root example configuration contains a `backend "s3"` block.

**Which command sequence validates the configuration without needing the backend?**

- **A.** `terraform init` and then `terraform validate`, because `init` skips the backend when no credentials are present
- **B.** `terraform init -backend=false` and then `terraform validate`, which installs providers and modules only
- **C.** `terraform validate` on its own, because validation only parses files and needs no providers or modules
- **D.** `terraform init -backend=false` and then `terraform plan -refresh=false`, which skips every remote call

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which parts of `init` does validation depend on? Provider schemas and module sources, but not the backend. `terraform init -backend=false` installs providers and modules and skips backend configuration, so `terraform validate` can check every block and reference without touching the S3 bucket. This is the documented pattern for validating reusable modules in CI.

#### Distractor Analysis
- **Why A is incorrect**: A plain `init` always initializes the configured backend and fails without access to the bucket.
- **Why C is incorrect**: `validate` needs installed providers to check resource schemas, so on a fresh runner it fails with "Missing required provider".
- **Why D is incorrect**: `plan` must read state through the backend, so it stops with "Backend initialization required"; it would also need credentials to configure the provider.
</details>

---

### Question 6: What `-target` pulls in (Objective 3d)

A configuration that has never been applied contains `aws_acm_certificate.api`, `aws_lb.api`, `aws_lb_target_group.api`, and `aws_lb_listener.https`. The listener references the load balancer, target group, and certificate ARNs. It also contains `aws_route53_record.api`, which references `aws_lb.api.dns_name`, and `aws_cloudwatch_metric_alarm.lb_5xx`, which references `aws_lb.api.arn_suffix`.

These are the only resources in the configuration. To work around a provider issue, an engineer runs `terraform plan -target=aws_lb_listener.https`.

**Which resources appear in the plan?**

- **A.** The listener plus the load balancer, target group, and certificate that the listener references
- **B.** Only the listener, because `-target` restricts the plan to exactly the address that was given
- **C.** The listener plus the Route 53 record and the alarm, because they share the same load balancer
- **D.** Every resource in the configuration, because `-target` only changes the order of the operations

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Can Terraform create a listener without its load balancer? No, so targeting must include what the target depends on. Terraform selects the given address and then extends the selection to everything it depends on, directly or indirectly: the load balancer, target group, and certificate. Objects that merely depend on the same load balancer, such as the record and the alarm, are left out. Because this leaves the configuration partially applied, `-target` is meant for exceptional situations such as recovering from mistakes.

#### Distractor Analysis
- **Why B is incorrect**: A listener cannot exist without its dependencies, so Terraform automatically includes them.
- **Why C is incorrect**: Targeting follows dependencies of the target, not sibling resources that share an upstream object.
- **Why D is incorrect**: `-target` narrows the plan. It does not merely reorder it.
</details>

---

### Question 7: Rebuilding one damaged instance (Objective 3d)

A worker fleet is defined as `aws_instance.worker` with `count = 4`. The instance at index 2 has a corrupted root volume, but the configuration is correct and the other three workers are healthy. The team wants Terraform to rebuild only that instance as part of a reviewed plan.

**Which command does this without leaving an unmanaged instance behind?**

- **A.** `terraform apply -target='aws_instance.worker[2]'`, which focuses the run on the damaged instance
- **B.** `terraform state rm 'aws_instance.worker[2]'`, then `terraform apply` to create a fresh worker
- **C.** `terraform apply -replace='aws_instance.worker[2]'`, which plans a replacement of that instance only
- **D.** `terraform apply -refresh-only`, which detects the damaged volume and plans to rebuild that instance

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
How do you replace something when the configuration has not changed? `-replace=ADDRESS` tells Terraform to plan a replace action for that instance even though it would otherwise need no change, and the plan shows exactly one destroy and one create for review. It replaces the deprecated `terraform taint` workflow, and you can repeat the flag to replace several instances.

#### Distractor Analysis
- **Why A is incorrect**: Nothing in the configuration changed, so a targeted plan for that instance reports no changes.
- **Why B is incorrect**: `state rm` only makes Terraform forget the instance. The damaged VM keeps running unmanaged while `apply` creates a new one.
- **Why D is incorrect**: Refresh-only mode only updates state to match remote objects. It never plans to create or replace infrastructure, and a corrupt disk is not a visible attribute.
</details>

---

### Question 8: Applying a plan that has aged (Objective 3d)

At 09:00 a pipeline ran `terraform plan -out=tfplan` for a change to `aws_autoscaling_group.web` and attached the plan to the change ticket. At 10:30 a colleague applied an unrelated hotfix from another branch against the same state. At 11:00, after approval, the pipeline runs `terraform apply tfplan`.

**What happens at 11:00?**

- **A.** Terraform re-plans against the new state automatically and applies the result without a prompt
- **B.** Terraform applies the 09:00 plan exactly as saved and then reverts the hotfix to match that plan
- **C.** Terraform merges the hotfix into the saved plan and asks for confirmation before applying both
- **D.** Terraform refuses with "Saved plan is stale", so the pipeline must create and review a new plan

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What does a saved plan promise? That exactly the reviewed actions run against exactly the state they were computed from. Because the 10:30 apply wrote a new state snapshot, the plan's assumptions no longer hold, so Terraform stops with "Saved plan is stale" and explains that the state changed after the plan was created. The pipeline has to plan again and get the new plan reviewed.

#### Distractor Analysis
- **Why A is incorrect**: Applying a saved plan never re-plans. That safety property is the reason to save plans.
- **Why B is incorrect**: Terraform does not apply a plan against state it was not computed from.
- **Why C is incorrect**: There is no merge step. A plan file is fixed once written.
</details>

---

### Question 9: Too many API calls at once (Objective 3d)

A configuration creates one `aws_route53_zone` and 60 `aws_route53_record` resources. Each record references the zone and nothing else. All records must be applied in one run. Applies fail intermittently with `Throttling: Rate exceeded` from the Route 53 API, and the team cannot change the configuration this sprint.

**Which change reduces the number of concurrent API calls during `terraform apply`?**

- **A.** Run `terraform apply -refresh=false`, which stops Terraform from creating the records in parallel
- **B.** Run `terraform apply -parallelism=3`, which lowers how many graph nodes Terraform walks at once
- **C.** Add `depends_on` between consecutive records so that Terraform must create them one after another
- **D.** Run `terraform apply -target` for each record in turn, which is the supported way to batch API calls

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Why do 60 records hit the API together? Terraform walks the dependency graph in parallel: as soon as the zone exists, every record is eligible, and by default up to 10 nodes are processed concurrently. `-parallelism=3` lowers that limit for this run without touching the configuration, which trades speed for fewer simultaneous requests.

#### Distractor Analysis
- **Why A is incorrect**: `-refresh=false` skips reading existing objects. It does not change how many creates run at once, and it can produce an incomplete plan.
- **Why C is incorrect**: A `depends_on` chain would serialize the records, but it is a configuration change, which the team cannot make this sprint.
- **Why D is incorrect**: Targeting is for exceptional recovery, not routine batching, and 60 targeted applies would leave the configuration partially applied between runs.
</details>

---

### Question 10: An apply that fails halfway (Objective 3e)

`terraform apply` is creating five new `aws_instance` resources through `for_each`. Three are created successfully; then the EC2 API returns `InstanceLimitExceeded` for the other two, and the command exits with an error. The account's quota increase is approved an hour later.

**Which statement describes the situation and the correct next step?**

- **A.** The three instances exist and are in state; after the quota increase, a new `terraform apply` creates only the missing two
- **B.** Terraform rolled back the three successful creates, so the next apply starts over and creates all five instances again
- **C.** The three instances exist but are not in state, because Terraform writes state only after an apply fully succeeds
- **D.** The three instances exist and are in state, but they are marked tainted, so the next apply replaces all three of them

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Is an apply a transaction? No. Terraform records each object in state when apply finishes, including when another operation returns an error; it does not roll back successful creates. When the run fails, the three successful instances are already in state and the two failed ones were never created. After the quota increase, the next plan compares the configuration (five instances) with state (three) and proposes two creates.

#### Distractor Analysis
- **Why B is incorrect**: Terraform does not undo completed operations when another operation fails.
- **Why C is incorrect**: A failed apply saves successful changes so the next plan can account for them.
- **Why D is incorrect**: An object is marked tainted only when its own creation partly fails, for example when a provisioner errors. A sibling's failure does not taint successful instances.
</details>

---

### Question 11: A protected object in a teardown plan (Objective 3f)

A local sandbox configuration manages a task queue and an independent test database. Both exist in state and in the cloud. The database block includes `lifecycle { prevent_destroy = true }`. An engineer runs `terraform destroy -auto-approve` against the complete configuration.

**What happens to the two objects during this command?**

- **A.** Terraform deletes the queue and reports a warning for the database
- **B.** Terraform deletes both because auto-approval overrides lifecycle protections
- **C.** Terraform deletes the queue and removes the database binding from state
- **D.** Terraform rejects the destroy plan and leaves both objects in place

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Can Terraform apply a destroy plan that violates the database lifecycle rule? The rule produces a planning error. Execution never reaches the apply step for the queue or the database.

#### Distractor Analysis
- **Why A is incorrect**: The error invalidates the whole plan, including operations on independent objects.
- **Why B is incorrect**: Auto-approval skips the confirmation prompt only after planning succeeds.
- **Why C is incorrect**: A failed destroy plan does not forget the database or apply any queue deletion.
</details>

---

### Question 12: Formatting checks that miss modules (Objective 3g)

A repository has its root configuration at the top level and reusable modules in `modules/network/` and `modules/compute/`. The CI job runs `terraform fmt -check` at the repository root and passes, yet a reviewer later finds badly indented blocks in `modules/network/main.tf`.

**Which CI command fails the build whenever any `.tf` file in the repository is not in canonical format?**

- **A.** `terraform fmt -diff`, which prints every difference it finds and returns a non-zero exit code when there are any
- **B.** `terraform validate`, which also enforces the canonical formatting of every module that the configuration calls
- **C.** `terraform fmt -check -recursive`, which also scans subdirectories and exits non-zero when a file needs changes
- **D.** `terraform fmt -write=false`, which checks every file without rewriting it and exits non-zero if changes are needed

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Why did the first check pass? By default `terraform fmt` processes only the current directory, so files under `modules/` were never examined. `-recursive` adds subdirectories, and `-check` turns the run into a test: nothing is rewritten, the offending file names are listed, and the exit status is non-zero (3) when any file needs formatting. Adding `-diff` would also print what would change.

#### Distractor Analysis
- **Why A is incorrect**: Without `-check`, `fmt -diff` rewrites the files and exits 0, so CI never fails; it also skips subdirectories.
- **Why B is incorrect**: `validate` checks syntax and internal consistency, not style.
- **Why D is incorrect**: `-write=false` only prevents rewriting. The exit status stays 0, and subdirectories are still skipped.
</details>

---

### Question 13: Writing a new configuration alone (Objective 3a)

An engineer is adding resources to an initialized configuration. Before submitting the branch, they need to see whether each edit proposes creation, update or replacement. The review must leave infrastructure unchanged.

**Which feedback loop meets the review requirement?**

- **A.** Run `terraform validate` after each edit and use that result as the change preview
- **B.** Run `terraform plan` after each edit and inspect the proposed resource actions
- **C.** Run `terraform apply` after each edit and inspect state to discover what changed
- **D.** Run `terraform show` after each edit and compare the displayed resource attributes

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which command previews resource actions before an apply? A normal plan refreshes the tracked objects, compares them with the edited configuration, and displays the proposed changes for review.

#### Distractor Analysis
- **Why A is incorrect**: Validation checks internal consistency. It does not calculate the resource actions for the current edit.
- **Why C is incorrect**: `plan` already validates the configuration and shows its effect without changing anything. Applying every edit creates real infrastructure too early.
- **Why D is incorrect**: With no path, `show` renders current state. It does not calculate a plan from the edited configuration.
</details>

---

### Question 14: What a bare `terraform apply` does (Objective 3e)

In a working directory that is already initialized, an engineer runs `terraform apply` with no plan file and no options. The plan includes a new resource and the engineer approves it.

**Which TWO things does Terraform do? (Select TWO)**

- **A.** Runs `terraform init` again, so that providers are upgraded to the newest allowed versions
- **B.** Creates a new execution plan, shows it, and waits for the engineer to type `yes`
- **C.** Skips refreshing, because `apply` trusts the state recorded by the last run
- **D.** Records the results, including new resource IDs and root output values, in the state
- **E.** Rewrites the configuration files in canonical format before planning

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: B, D**

#### Explanation
What does `apply` do when you don't give it a plan? It plans first: it refreshes, computes the changes, prints them, and asks `Do you want to perform these actions?`, continuing only on `yes` (or with `-auto-approve`). After making the changes it writes the new state, including IDs and attributes of created objects and the root output values, and then prints the outputs. HashiCorp's official sample questions test exactly this behavior.

#### Distractor Analysis
- **Why A is incorrect**: `apply` never runs `init`, and only `init -upgrade` upgrades providers.
- **Why C is incorrect**: `apply` refreshes by default, just like `plan`. `-refresh=false` turns that off.
- **Why E is incorrect**: Formatting is a separate command, `terraform fmt`, and `apply` never edits your files.
</details>

---

### Question 15: Tearing down through a restricted wrapper (Objective 3f)

A CI wrapper allows only the `plan` and `apply` subcommands. A short-lived test environment must be torn down completely, without editing its configuration, and with the same plan-and-confirm behavior as `terraform destroy`.

**Which command does the same thing as `terraform destroy`?**

- **A.** `terraform apply -destroy`
- **B.** `terraform plan -destroy`
- **C.** `terraform state rm` for each resource, followed by `terraform apply`
- **D.** `terraform apply -refresh-only`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What is `terraform destroy`, really? The documentation calls it "a convenience alias for `terraform apply -destroy`". It plans the destruction of every managed object, shows the plan, asks for confirmation, and then destroys the objects in reverse dependency order. Because it is an alias, `destroy` accepts most of the options that `apply` accepts.

#### Distractor Analysis
- **Why B is incorrect**: `plan -destroy` only previews the destruction. You could save it with `-out` and then run `apply` on that file, but the plan by itself destroys nothing.
- **Why C is incorrect**: `state rm` makes Terraform forget each object, which keeps running and costing money, and the following `apply` would then create everything again.
- **Why D is incorrect**: A refresh-only apply updates the state from reality and never destroys anything.
</details>

---

### Question 16: What `fmt` will not fix (Objective 3g)

A reviewer flags four style problems in one resource block of a pull request.

**Which problem does `terraform fmt` leave unchanged?**

- **A.** Arguments indented with tabs or four spaces instead of two spaces
- **B.** Extra spaces around an equals sign, as in `ami   =   var.ami_id`
- **C.** The resource name `webServer`, which the style guide says should be `web_server`
- **D.** Unaligned `=` signs across consecutive one-line arguments

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Does a formatter enforce resource naming conventions? No. `terraform fmt` rewrites indentation, spacing and alignment, but it never renames identifiers or reorders arguments. For example, it doesn't move `count` to the top of a block, although the style guide recommends that too. Renaming a resource changes its address, so you need to do it yourself, together with a `moved` block, or Terraform plans to destroy `webServer` and create `web_server`.

#### Distractor Analysis
- **Why A is incorrect**: `fmt` converts indentation to two spaces per level.
- **Why B is incorrect**: `fmt` normalizes the spaces around `=`.
- **Why D is incorrect**: `fmt` aligns the `=` signs of consecutive one-line arguments.
</details>

---

### Question 17: Reviewing a plan before deployment (Objective 3a)

A pull request job runs a successful speculative plan against the shared state. The plan proposes adding a queue. The team merges the change, but no deployment job runs. What has happened to the queue?

- **A.** The queue exists pending an update to the state file
- **B.** Creation is waiting for the next backend lock release
- **C.** The merge converts the speculative plan into an apply
- **D.** The queue exists only in the proposed changes

<details><summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Which workflow step calls the provider to create the queue? Apply does. A speculative plan previews the requested change and a merge alone runs no Terraform command.

#### Distractor Analysis
- **Why A is incorrect**: A successful plan does not provision the queue.
- **Why B is incorrect**: Releasing the plan lock does not schedule an apply.
- **Why C is incorrect**: Merging a commit has no execution effect without a deployment workflow.
</details>

---

### Question 18: Validating a typo with unknown input (Objective 3c)

A root module declares the required variable `region`. An output expression reads `var.regoin`. CI has the installed dependencies but supplies no variable values. What will `terraform validate` report?

- **A.** Success because the expression belongs to an output
- **B.** An undeclared variable reference in the output expression
- **C.** A missing value for the declared variable `region`
- **D.** An unknown provider region during API validation

<details><summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Can Terraform resolve the name without a concrete region? Yes. The module declarations are enough to establish that no variable named regoin exists.

#### Distractor Analysis
- **Why A is incorrect**: Output expressions are checked as part of the module.
- **Why C is incorrect**: Generic validation does not require values for all root inputs.
- **Why D is incorrect**: The error arises from name resolution within the module.
</details>

---

### Question 19: Editing a file after plan approval (Objective 3e)

CI saves a plan that sets a resource input to `"alpha"`. Before approval, a local edit changes the input to `"beta"`. The state and provider installation stay unchanged. The release job runs `terraform apply reviewed.tfplan`. Which value does it apply?

- **A.** Beta, after an automatic refresh of the root configuration
- **B.** Beta, after a prompt to approve the local change
- **C.** Alpha, from the configuration captured in the saved plan
- **D.** Neither, because a local edit invalidates the state serial

<details><summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Which input does saved-plan mode execute? It uses the saved decisions, including the original value alpha. A subsequent normal plan can propose beta.

#### Distractor Analysis
- **Why A is incorrect**: Saved-plan apply does not build a new plan from the edited files.
- **Why B is incorrect**: Passing the saved plan skips interactive approval.
- **Why D is incorrect**: Editing source code does not by itself write state.
</details>

---

### Question 20: Limiting a destroy plan (Objective 3f)

A disposable local environment contains a network, a service that references that network, and an independent build cache. A teardown job previews a destroy plan targeting the network. Which objects are planned for destruction?

- **A.** The network and its dependent service
- **B.** The network alone, leaving the service in place
- **C.** The network, service and independent cache
- **D.** The service alone, leaving the network in place

<details><summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What must be removed before a dependency can be destroyed? The destroy graph includes the service that depends on the targeted network. The unrelated cache has no dependency path to it.

#### Distractor Analysis
- **Why B is incorrect**: Destroy targeting also includes dependents of the selected object.
- **Why C is incorrect**: The independent cache lies outside the targeted destroy graph.
- **Why D is incorrect**: The named network itself is part of the destroy plan.
</details>

---

### Question 21: Printing a formatting preview (Objective 3g)

A maintainer needs the proposed layout changes to `main.tf` as a unified diff. A successful preview must exit zero even if layout would change, and the source file must stay byte-for-byte identical. Which invocation meets that requirement for valid HCL?

- **A.** `terraform fmt -diff main.tf`
- **B.** `terraform fmt -check -diff main.tf`
- **C.** `terraform fmt -list=false main.tf`
- **D.** `terraform fmt -write=false -diff main.tf`

<details><summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Which flags control writing and showing changes independently? Disabling writes preserves the source, and diff displays the change. Without check mode, a successful preview exits zero.

#### Distractor Analysis
- **Why A is incorrect**: Diff alone still allows the formatter to write the file.
- **Why B is incorrect**: Check mode reports a nonzero exit status for a formatting difference.
- **Why C is incorrect**: Disabling the filename list neither prevents writes nor requests a diff.
</details>

---
