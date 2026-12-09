# Terraform Associate (004) — Practice Exam 3: HCP Terraform & Cross-Domain Synthesis

**Difficulty:** Advanced practice for the 004 objectives. Use the scenario’s constraints to distinguish plausible answers.
**Format:** 25 questions · multiple choice, multiple answer ("Select TWO") and true/false
**Time Allowed:** 30 minutes
**Passing Target:** 20 / 25 (80%)
**Objectives:** 8a ×3 · 8b ×5 · 8c ×4 · 8d ×3 · synthesis ×10 (2a, 3d, 4e ×2, 4f, 4g, 4h ×2, 6d, 7a) (Terraform 1.12)

**How to use:** Answer all 25 questions before opening the answer key at the end. Mark every question you guessed, and read the explanation for it even if you got it right.

---

## Question 1 (Objective 8a)

A workspace uses the VCS-driven workflow. Speculative plans are enabled, and the pull request changes files that match the workspace trigger paths. It tracks the `main` branch of a GitHub repository, and auto-apply is disabled. A developer opens a pull request from `feature/rds-encryption` into `main`.

**What does HCP Terraform do?**

- A. Queues a normal run on the workspace, which applies as soon as a reviewer approves the pull request
- B. Nothing until the pull request is merged, because only commits on the tracked branch trigger runs
- C. Runs a speculative plan of the pull request's code and reports the result as a status check on the pull request
- D. Creates a temporary workspace for the feature branch, and runs a full plan and apply in it

---

## Question 2 (Objective 8a)

The `billing-prod` workspace uses remote execution and is connected to a VCS repository. An engineer's local clone has a `cloud` block that points at this workspace. The engineer edits a file, runs `terraform plan`, and then runs `terraform apply`.

**What happens?**

- A. The CLI queues a speculative remote plan of the local changes; the CLI apply is rejected
- B. Both commands run locally against the workspace's state, because CLI runs bypass the VCS connection
- C. The plan is rejected, because a VCS-connected workspace accepts runs only from its repository
- D. Both commands run remotely, and the apply first commits the local changes to the tracked branch

---

## Question 3 (Objective 8a)

In a CLI-driven workspace, each remote plan takes several minutes to start. The configuration directory contains a 2 GB `test-fixtures/` directory that the configuration never reads, and that directory must stay in the repository.

**Which change stops `test-fixtures/` from being uploaded?**

- A. Add `test-fixtures/` to `.gitignore`, which HCP Terraform reads when it archives the directory
- B. Add `test-fixtures/` to a `.terraformignore` file in the root of the configuration directory
- C. Plan with `-target` for each resource, so only the files those resources need are uploaded
- D. Set a Terraform working directory on the workspace, so only `.tf` files are uploaded

---

## Question 4 (Objective 8b)

A Sentinel policy must block every run that creates an unencrypted EBS volume. Nobody, including members of the organization's owners team, may allow a failing run to continue.

**Which configuration meets the requirement?**

- A. Soft mandatory, in a policy set where no team has the Manage Policy Overrides permission
- B. Hard mandatory, in a policy set with "This policy set can be overridden in the event of mandatory failures" enabled
- C. Advisory, with a workspace notification that alerts the security team to every failure
- D. Hard mandatory, in a policy set without "This policy set can be overridden in the event of mandatory failures" enabled

---

## Question 5 (Objective 8b)

A cost-control policy set must apply to every workspace in the `Payments` project, including workspaces that will be created next year, and to no workspace outside it.

**How should the policy set be scoped?**

- A. Apply it globally, and add an exception to the policy code for every workspace outside `Payments`
- B. Apply it to the `Payments` project
- C. Apply it to each workspace that currently exists in the `Payments` project
- D. Apply it to workspaces tagged `payments`, and ask teams to tag every new workspace

---

## Question 6 (Objective 8b)

A vulnerability scanner is registered as a run task. It must analyze the planned resource changes, and a critical finding must stop the run before anyone can apply it.

**Which stage and enforcement level should the workspace use?**

- A. Pre-plan, Mandatory
- B. Post-plan, Advisory
- C. Post-plan, Mandatory
- D. Post-apply, Mandatory

---

## Question 7 (Objective 8b)

A platform team is comparing Sentinel and OPA for a shared set of governance requirements.

**Which TWO statements about policy enforcement in HCP Terraform are true? (Select TWO)**

- A. Sentinel and OPA policies run before the plan, so a failing policy prevents the plan from being created
- B. OPA policies are written in Rego and use two enforcement levels, advisory and mandatory
- C. A failing policy check makes HCP Terraform edit the plan to remove the non-compliant resources
- D. OPA policy sets can only be applied globally, but Sentinel policy sets can also be scoped to projects
- E. Sentinel policies support three enforcement levels: advisory, soft mandatory and hard mandatory

---

## Question 8 (Objective 8b)

An administrator adds `db_password` to a workspace as a Terraform variable and marks it **Sensitive**. The configuration passes `var.db_password` to the `password` argument of an `aws_db_instance`.

**Which TWO statements are true? (Select TWO)**

- A. No user, including the administrator, can view the saved value in the UI or read it through the Variables API
- B. HCP Terraform removes the value from the workspace's state file at the end of every apply
- C. Users with permission to read variables can reveal the value once with a "Show value" button
- D. The value is stored in the workspace's state, which users with permission to read state can see
- E. Marking the variable Sensitive also makes it ephemeral, so the value never reaches the state

---

## Question 9 (Objective 8c)

The `ledger-api` workspace is used by both the Payments team and the Shared-Platform team.

**True or False:** The workspace can belong to both the `Payments` project and the `Shared-Platform` project at the same time, so that it inherits the team access and variable sets of both.

- A. True
- B. False

---

## Question 10 (Objective 8c)

```hcl
terraform {
  cloud {
    organization = "acme"

    workspaces {
      project = "Payments"
      tags    = ["billing"]
    }
  }
}
```

An engineer runs `terraform workspace new billing-qa` in this working directory.

**What happens?**

- A. Terraform creates a local CLI workspace, and stores its state in `terraform.tfstate.d/billing-qa`
- B. The command fails, because workspaces can be created only in the UI when the `cloud` block sets a project
- C. HCP Terraform creates `billing-qa` in the Default Project, and an administrator must move it into `Payments`
- D. HCP Terraform creates the `billing-qa` workspace in the `Payments` project, with the `billing` tag

---

## Question 11 (Objective 8c)

A team moving three deployment environments from CLI workspaces to HCP Terraform wants to delegate team access separately for each one.

**Which TWO statements describe how HCP Terraform workspaces differ from Terraform CLI workspaces? (Select TWO)**

- A. CLI workspaces each store their own provider credentials and variable values
- B. Each HCP Terraform workspace has its own variables, team access and run history
- C. Every HCP Terraform workspace in a project must use the same VCS repository and branch
- D. All CLI workspaces of a working directory share one configuration and one backend, and differ only in state
- E. `terraform workspace select` changes which backend type a working directory uses

---

## Question 12 (Objective 8c)

A company manages its networking, three databases and 12 applications from a single production workspace. Every run plans about 3,000 resources, and a failed change from any one team blocks all the others.

**Which restructuring follows HashiCorp's recommendations?**

- A. Split it into smaller workspaces per component and environment, group them in team projects, and share values with `tfe_outputs`
- B. Keep one workspace, and have each team plan and apply only its own resources with `-target`
- C. Keep one workspace, and give each team its own CLI workspace inside it with `terraform workspace new`
- D. Keep one workspace, and raise `-parallelism` so that the 3,000-resource runs finish faster

---

## Question 13 (Objective 8d)

One pipeline template deploys the same configuration to different HCP Terraform organizations and workspaces. The configuration contains an empty `cloud {}` block inside its `terraform` block.

**How does each pipeline select its organization and workspace?**

- A. It passes `-backend-config="organization=acme"` and `-backend-config="workspaces.name=billing-prod"` to `terraform init`
- B. It sets `TF_VAR_org` and `TF_VAR_workspace`, and the `cloud` block references `var.org` and `var.workspace`
- C. It sets `TF_CLOUD_ORGANIZATION` and `TF_WORKSPACE`, and the workspace named in `TF_WORKSPACE` must already exist
- D. It sets `TF_CLOUD_ORGANIZATION` and `TF_WORKSPACE`, and HCP Terraform creates the workspace if it doesn't exist

---

## Question 14 (Objective 8d)

A platform team must create 60 HCP Terraform workspaces with their variables and team access. Every change must be reviewed in a pull request, and the whole setup must be reproducible.

**Which approach meets these requirements?**

- A. Run `terraform workspace new` 60 times from a working directory whose `cloud` block uses tags
- B. Manage the workspaces, variables and team access with the `tfe` provider in a separate configuration
- C. Create the workspaces and a variable set for each in the UI, then export their settings into the repository
- D. List all 60 workspace names in the `workspaces` block of the `cloud` block in each configuration

---

## Question 15 (Objective 8d)

A GitHub Actions job runs `terraform init` on its own runner, not in HCP Terraform. The configuration uses a private registry module, `source = "app.terraform.io/acme/vpc/aws"`, and init fails with a 401 Unauthorized response from `app.terraform.io`.

**Assuming the token grants read access to this module, which TWO changes let the runner download it? (Select TWO)**

- A. Set the environment variable `TF_TOKEN_app_terraform_io` to an HCP Terraform API token
- B. Add `token = var.tfc_token` to the `module` block, next to `source` and `version`
- C. Pass `-backend-config="token=<API token>"` to `terraform init`, so module downloads use the token
- D. Set `TF_VAR_TFE_TOKEN` to an HCP Terraform API token before running `terraform init`
- E. Add a `credentials "app.terraform.io"` block containing the token to the CLI configuration file

---

## Question 16 (Objective 2a)

A reusable child module requires a provider argument first supported in version 5.12.0. Its consumers already choose their own upper bounds. The module author knows of no incompatible later release.

**Which provider constraint expresses the module’s actual requirement while allowing consumers to manage upgrades?**

- A. `version = "~> 5.12.0"`
- B. `version = "= 5.12.0"`
- C. `version = ">= 5.12.0"`
- D. `version = "~> 5.12"`

---

## Question 17 (Objective 3d)

A pipeline runs `terraform plan -out=tfplan -detailed-exitcode`. The pipeline must fail on errors, skip the apply stage when nothing would change, and run `terraform apply tfplan` when there are changes.

**Which exit-code handling is correct?**

- A. `0` → skip the apply · `1` → fail · `2` → run the apply
- B. `0` → run the apply · `1` → fail · `2` → skip the apply
- C. `0` → skip the apply · `1` → run the apply · `2` → fail
- D. `0` → run the apply · `1` → skip the apply · `2` → fail

---

## Question 18 (Objective 4e)

```hcl
variable "users" {
  default = [
    { name = "ana", team = "web" },
    { name = "bo", team = "db" },
    { name = "cy", team = "web" },
  ]
}

locals {
  by_team = { for u in var.users : u.team => u.name }
}
```

Planning fails with `Duplicate object key`. The result must be `{ db = ["bo"], web = ["ana", "cy"] }`.

**Which expression produces it?**

- A. `{ for u in var.users : u.team => u.name... }`
- B. `{ for u in var.users : u.team => [u.name] }`
- C. `merge([for u in var.users : { (u.team) = u.name }]...)`
- D. `{ for u in distinct(var.users) : u.team => u.name }`

---

## Question 19 (Objective 4e)

```hcl
resource "aws_instance" "web" {
  for_each      = toset(["blue", "green"])
  ami           = var.ami_id
  instance_type = "t3.micro"
}
```

An output must return a list containing both instance IDs.

**Which expression works?**

- A. `tolist([for k in keys(aws_instance.web) : k])`
- B. `tolist([for i in values(aws_instance.web) : i])`
- C. `tolist([for i in aws_instance.web : i.ami])`
- D. `tolist([for i in aws_instance.web : i.id])`

---

## Question 20 (Objective 4f)

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "app" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"
}

resource "aws_subnet" "db" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.2.0/24"
}

resource "aws_instance" "api" {
  subnet_id     = aws_subnet.app.id
  ami           = var.ami_id
  instance_type = "t3.micro"
}
```

**What does `terraform destroy` guarantee about the order of operations?**

- A. The VPC is destroyed first, then both subnets in parallel, and then the instance
- B. Resources are destroyed one at a time, in the reverse of the order their blocks appear in the file
- C. All four are destroyed in parallel, because a destroy doesn't use the dependency graph
- D. The instance precedes the app subnet, the VPC goes last, and the DB subnet may overlap the instance

---

## Question 21 (Objective 4g)

A resource has a postcondition that checks a provider-assigned attribute. The value is unknown in the plan. The provider creates the object, returns its attributes, and the postcondition fails. A second resource depends on that object.

**What happens to the new object and its dependent?**

- A. Terraform rolls back the new object and skips its dependent
- B. Terraform keeps the new object and creates the dependent after warning
- C. Terraform keeps the new object and blocks work on the dependent
- D. Terraform marks the new object for immediate replacement and retries the dependent

---

## Question 22 (Objective 4h)

```hcl
ephemeral "vault_kv_secret_v2" "db" {
  mount = "kv"
  name  = "prod/db"
}
```

**Which TWO places can use `ephemeral.vault_kv_secret_v2.db.data["password"]` without an error? (Select TWO)**

- A. The `password` argument of `aws_db_instance`, which the provider already treats as sensitive
- B. The `password_wo` argument of `aws_db_instance`, together with `password_wo_version`
- C. The `password` argument of a `provider "postgresql"` block that connects to the database
- D. A root module `output` block that sets `sensitive = true`
- E. A tag on the database whose value is the `sha256()` hash of the password

---

## Question 23 (Objective 4h)

```hcl
variable "db_password" {
  type      = string
  ephemeral = true
}
```

In CI, one job runs `terraform plan -out=tfplan` with `TF_VAR_db_password` set. A later job runs `terraform apply tfplan` without that environment variable, and the apply fails.

**Why?**

- A. Terraform can't apply a saved plan when the configuration declares any ephemeral variable
- B. Ephemeral values are not saved in the plan file, so the apply job must supply the value again
- C. The apply job must refresh the workspace state to recover the variable value
- D. Ephemeral variables can be set only with `-var`, not with `TF_VAR_` environment variables

---

## Question 24 (Objective 6d)

Someone added the tag `Backup = "daily"` to `aws_instance.app` in the AWS console. The configuration doesn't declare that tag, so the next `terraform plan` proposes removing it. The team wants the tag to survive future applies.

**Which TWO changes achieve that? (Select TWO)**

- A. Run `terraform apply -refresh-only`, so that the tag is recorded in the state
- B. Add `lifecycle { prevent_destroy = true }` to `aws_instance.app`
- C. Add `Backup = "daily"` to the resource's `tags` argument
- D. Run `terraform state rm aws_instance.app`, and then import the instance again
- E. Add `lifecycle { ignore_changes = [tags] }` to `aws_instance.app`

---

## Question 25 (Objective 7a)

An `import` block imported an existing S3 bucket into `aws_s3_bucket.logs`, and the apply succeeded.

**True or False:** The `import` block can stay in the configuration, and later plans will skip that import while the same bucket remains bound to that address.

- A. True
- B. False

---

## Answer Key & Detailed Explanations

| Q | Answer | Objective | | Q | Answer | Objective |
|---|---|---|---|---|---|---|
| 1 | C | 8a | | 14 | B | 8d |
| 2 | A | 8a | | 15 | A, E | 8d |
| 3 | B | 8a | | 16 | C | 2a |
| 4 | D | 8b | | 17 | A | 3d |
| 5 | B | 8b | | 18 | A | 4e |
| 6 | C | 8b | | 19 | D | 4e |
| 7 | B, E | 8b | | 20 | D | 4f |
| 8 | A, D | 8b | | 21 | C | 4g |
| 9 | B (False) | 8c | | 22 | B, C | 4h |
| 10 | D | 8c | | 23 | B | 4h |
| 11 | B, D | 8c | | 24 | C, E | 6d |
| 12 | A | 8c | | 25 | A (True) | 7a |
| 13 | C | 8d | | | | |

---

### Question 1 — Answer: C

**Why C is correct:** What can reviewers see before they merge? A speculative plan. When a pull request targets the workspace's tracked branch, HCP Terraform runs a plan of the pull request's code and posts the result as a status check. A speculative plan can never be applied. After the merge, the new commit on `main` starts a normal run, and because auto-apply is disabled, that run waits for someone with apply permission to confirm it.

**Why the others are wrong:**
- **A.** Approving a pull request doesn't start an apply. Only the run that the merge commit starts can be applied, and here it needs a confirmation.
- **B.** Pull requests against the tracked branch do trigger speculative plans; only applies wait for the merge.
- **D.** HCP Terraform doesn't create temporary workspaces for branches.

---

### Question 2 — Answer: A

**Why A is correct:** What may the CLI do in a VCS-connected workspace? It may run speculative plans: the local configuration is uploaded and planned remotely, using the workspace's variables. Remote applies from the CLI are not allowed there, because the repository must stay the single source of truth for what gets applied.

**Why the others are wrong:**
- **B.** The workspace's execution mode, not the command, decides where runs happen, and a CLI run never bypasses the VCS rule.
- **C.** Speculative plans from the CLI are allowed for anyone with permission to queue plans.
- **D.** Terraform never commits to version control.

---

### Question 3 — Answer: B

**Why B is correct:** What decides which files a CLI-driven run uploads? A `.terraformignore` file in the root of the configuration directory. The CLI archives that directory and skips every path the file lists, so `test-fixtures/` stays in the repository but is never uploaded.

**Why the others are wrong:**
- **A.** The CLI's upload doesn't read `.gitignore`; `.terraformignore` is the dedicated file.
- **C.** `-target` limits which resources are planned, not which files are uploaded, and HashiCorp reserves it for exceptional situations.
- **D.** The working directory setting tells HCP Terraform where to run inside the uploaded archive. It doesn't filter which files are uploaded.

---

### Question 4 — Answer: D

**Why D is correct:** Who can get past a failed Sentinel policy? Advisory never stops a run. Soft mandatory stops it, but any user with override permission can let it continue, and the owners team has every permission. Hard mandatory stops the run with no override, *unless* its policy set enables "This policy set can be overridden in the event of mandatory failures", which takes precedence over the policy's enforcement level. Zero exceptions therefore requires hard mandatory in a set that leaves that option disabled.

**Why the others are wrong:**
- **A.** Owners can always override soft-mandatory failures, whatever other teams are granted.
- **B.** That option lets authorized users override even hard-mandatory failures.
- **C.** Advisory policies only warn, and a notification doesn't stop the run.

---

### Question 5 — Answer: B

**Why B is correct:** What scopes are available? Policy sets can apply globally, to specific projects, to specific workspaces, or to workspaces with specific tags. A project scope covers every workspace in the project, including ones created later, and none outside it, which matches the requirement exactly.

**Why the others are wrong:**
- **A.** It can work, but it needs code changes for every new workspace outside `Payments`, so it's fragile and the opposite of least effort.
- **C.** Workspace-level scoping misses every workspace created next year.
- **D.** Tags depend on people remembering to add them, and a workspace in another project could carry the same tag.

---

### Question 6 — Answer: C

**Why C is correct:** When is there a plan to analyze, and who can stop the run? The Post-plan stage runs after Terraform creates the plan, so the task receives the planned changes. The Mandatory enforcement level means a failed task (including a timeout or an error) stops the run before it can be applied.

**Why the others are wrong:**
- **A.** At the Pre-plan stage no plan exists yet, so the scanner has no planned changes to analyze.
- **B.** An Advisory task can't block anything. Its failure is only a warning.
- **D.** Post-apply runs after the changes are already made.

---

### Question 7 — Answers: B, E

**Why B and E are correct:** What does each framework offer? OPA policies are written in Rego and use two levels: advisory (warn) and mandatory (stop, with overrides possible for users who have the Manage Policy Overrides permission). Sentinel policies use three levels: advisory, soft mandatory and hard mandatory.

**Why the others are wrong:**
- **A.** Both engines evaluate the plan before apply. OPA checks precede cost estimation; Sentinel policy checks follow it when enabled.
- **C.** Policies only pass or fail. HCP Terraform never edits a plan.
- **D.** Policy sets of either kind can be scoped globally, to projects, or to workspaces.

---

### Question 8 — Answers: A, D

**Why A and D are correct:** What does the Sensitive checkbox protect? The variable value in HCP Terraform: it becomes write-only, so nobody can view it in the UI or read it through the Variables API, though authorized users can still replace it. It doesn't protect the value after Terraform uses it. The `password` argument of `aws_db_instance` is stored in state, so anyone who can read the workspace's state can read the password.

**Why the others are wrong:**
- **B.** HCP Terraform never edits state values. The state records whatever the provider returns.
- **C.** There is no "Show value" button. Sensitive variable values are write-only.
- **E.** Ephemeral is a property of a `variable` block in the configuration, not a UI setting. To keep the secret out of state, the configuration needs an ephemeral value and a write-only argument (`password_wo`).

---

### Question 9 — Answer: B (False)

**Why B is correct:** How many projects can a workspace belong to? Exactly one. Every workspace starts in the organization's Default Project unless another project is chosen, and it can be moved to a different project later. Grant the second team workspace access separately. If its values are needed, assign the appropriate variable set to the workspace.

**Why the others are wrong:**
- **A.** Project membership is exclusive. Granting workspace access to another team or assigning a variable set does not add a second project.

---

### Question 10 — Answer: D

**Why D is correct:** What do `project` and `tags` do in the `cloud` block? `project` puts every workspace that the working directory creates into that project, and limits `terraform workspace list` to workspaces in it. `tags` links the directory to workspaces that have all the listed tags, and new workspaces created from the directory get those tags. `terraform workspace new billing-qa` therefore creates an HCP Terraform workspace in `Payments` with the `billing` tag.

**Why the others are wrong:**
- **A.** With a `cloud` block, workspace commands act on HCP Terraform workspaces, not local state directories.
- **B.** Creating workspaces from the CLI is supported when the `cloud` block uses tags (the CLI can't manage workspaces when the block uses `name`).
- **C.** The `project` argument decides where new workspaces are created, so they don't fall back to the Default Project.

---

### Question 11 — Answers: B, D

**Why B and D are correct:** What makes a workspace a workspace? In HCP Terraform, a workspace is a full unit of management: its own configuration source, variables, team access, state and run history. A CLI workspace is much thinner: every workspace in a working directory shares the same configuration and the same backend, and only selects a different state.

**Why the others are wrong:**
- **A.** CLI workspaces share credentials and variable inputs. The only thing that changes is which state is used.
- **C.** Workspaces in one project can use different repositories, branches and working directories.
- **E.** Selecting a workspace never changes the backend. Only the `backend` or `cloud` block does.

---

### Question 12 — Answer: A

**Why A is correct:** What does HashiCorp recommend instead of one large workspace? Smaller workspaces, each owned by one team and scoped to one component and one environment. Smaller states mean faster runs, a narrower blast radius, and teams that no longer block each other. Projects group the workspaces for permissions, and `tfe_outputs` (or run triggers) connects the ones that depend on each other.

**Why the others are wrong:**
- **B.** `-target` is meant for exceptional situations, and everyday targeted applies let the configuration and the state drift apart.
- **C.** An HCP Terraform workspace maps to one state. There are no CLI workspaces inside it, and `workspace new` would only create more workspaces from the same monolithic configuration.
- **D.** Higher parallelism might shorten runs, but it fixes neither the blast radius nor the teams blocking each other.

---

### Question 13 — Answer: C

**Why C is correct:** How can an empty `cloud {}` block be filled in at run time? With environment variables. Terraform reads `TF_CLOUD_ORGANIZATION` when the block omits `organization`, and `TF_WORKSPACE` when it omits `workspaces`. The docs add one condition: HCP Terraform won't create a workspace from `TF_WORKSPACE`, so the workspace must already exist.

**Why the others are wrong:**
- **A.** `terraform init` rejects `-backend-config` for a `cloud` block: the option "is only for state backends, and is not applicable to HCP Terraform-based configurations."
- **B.** Like a `backend` block, the `cloud` block can't reference variables (`Variables not allowed`).
- **D.** The workspace is not created automatically. The docs state that it must already exist.

---

### Question 14 — Answer: B

**Why B is correct:** How do you manage HCP Terraform itself as code? With the `tfe` provider. Resources such as `tfe_workspace`, `tfe_variable` and `tfe_team_access` describe the workspaces, their variables and their permissions in a normal configuration, which is reviewed in pull requests and can be re-applied to recreate everything.

**Why the others are wrong:**
- **A.** It creates the workspaces but neither their variables nor their team access, and running commands leaves nothing to review.
- **C.** Changes made in the UI aren't reviewed in pull requests, and an exported file doesn't re-create anything.
- **D.** The `workspaces` block takes one `name` or a set of `tags`, not a list of names, and it only links a working directory to workspaces.

---

### Question 15 — Answers: A, E

**Why A and E are correct:** Where does Terraform look for credentials for a host? In a `credentials "<hostname>"` block in the CLI configuration file (which `terraform login` writes to `credentials.tfrc.json`), and, since Terraform 1.2, in host-specific environment variables named `TF_TOKEN_` plus the hostname with periods replaced by underscores. `TF_TOKEN_app_terraform_io` is the non-interactive option that suits CI.

**Why the others are wrong:**
- **B.** `module` blocks have no `token` argument. Terraform would treat it as an input variable that the module doesn't declare.
- **C.** `-backend-config` configures the state backend. It has nothing to do with downloading modules.
- **D.** `TF_VAR_` sets input variables, and no part of the module download reads an input variable.

---

### Question 16 — Answer: C

**Why C is correct:** Which part of the version range comes from this module’s code? Only the minimum release. Terraform combines that lower bound with constraints in each caller.

**Why the others are wrong:**
- **A.** This excludes later minor versions even though the module requires no upper bound.
- **B.** Pinning the exact release forbids even a compatible patch upgrade.
- **D.** This allows later 5.x releases but excludes 6.x on the module author’s behalf.

---

### Question 17 — Answer: A

**Why A is correct:** What does `-detailed-exitcode` change? It splits "success" into two exit codes. `0` means the plan succeeded with no changes (so the pipeline skips the apply), `1` means an error, and `2` means the plan succeeded and contains changes (so the pipeline applies `tfplan`). Watch out for `set -e` in shell scripts: it treats `2` as a failure unless you handle it.

**Why the others are wrong:**
- **B.** It reverses `0` and `2`, so it would apply empty plans and skip real changes.
- **C.** `1` is the error code, and `2` means changes.
- **D.** That mapping gets all three codes wrong.

---

### Question 18 — Answer: A

**Why A is correct:** How does a `for` expression handle several items with the same key? By default it fails with `Duplicate object key`. Adding `...` after the value expression turns on grouping mode, which collects every value for a key into a list. The result is `{ db = ["bo"], web = ["ana", "cy"] }`.

**Why the others are wrong:**
- **B.** Wrapping each value in a list doesn't make keys unique, so `web` is still produced twice.
- **C.** `merge` lets later keys win, so it returns `{ db = "bo", web = "cy" }`. The values are strings, not lists, and `ana` is lost.
- **D.** All three objects are different, so `distinct` removes nothing and the keys still collide.

---

### Question 19 — Answer: D

**Why D is correct:** What is `aws_instance.web` when the resource uses `for_each`? A map of instances keyed by `"blue"` and `"green"`. A `for` expression over a map iterates over its values, so the bracketed expression produces a tuple of IDs. `tolist` converts that result to the required list.

**Why the others are wrong:**
- **A.** The instance keys are the deployment names, not the EC2-assigned instance IDs.
- **B.** This returns complete instance objects. The caller needs their ID strings.
- **C.** The expression selects the AMI IDs used to launch the instances, rather than the IDs of the instances themselves.

---

### Question 20 — Answer: D

**Why D is correct:** What does a destroy guarantee? Only that each object is destroyed before the objects it depends on, which is the dependency graph in reverse. The instance references `aws_subnet.app`, so it goes before that subnet, and both subnets reference the VPC, so the VPC goes last. Nothing relates `aws_subnet.db` to the instance, so Terraform can destroy them at the same time (up to 10 operations by default, set with `-parallelism`).

**Why the others are wrong:**
- **A.** That order is reversed. Deleting the VPC first would fail, because its subnets still exist.
- **B.** The order of blocks in the files doesn't matter. Independent objects are destroyed in parallel.
- **C.** A destroy uses the dependency graph, which is the reason the VPC goes last.

---

### Question 21 — Answer: C

**Why C is correct:** When can Terraform first evaluate the guarantee? The attribute is known after creation. A failed postcondition stops downstream work and returns an error. It does not undo the completed creation.

**Why the others are wrong:**
- **A.** Terraform has already created the object. The condition does not roll it back.
- **B.** A failed postcondition raises an error, and the dependent cannot proceed.
- **D.** A postcondition does not request replacement or start an automatic retry.

---

### Question 22 — Answers: B, C

**Why B and C are correct:** Where may an ephemeral value go? Only in contexts that permit ephemeral values, including write-only arguments (such as `password_wo`, with `password_wo_version` to signal when to send a new value), provider configuration blocks, provisioner and connection blocks, locals, ephemeral variables and outputs, and other ephemeral resources. The `aws_db_instance` receives the password through `password_wo` without storing it, and the `postgresql` provider uses it only to connect.

**Why the others are wrong:**
- **A.** `password` is a normal argument stored in state. Terraform rejects it with `Invalid use of ephemeral value`, whether or not the value is sensitive.
- **D.** A root output with an ephemeral value fails with `Ephemeral value not allowed`, because root outputs are saved in state. `sensitive = true` doesn't change that.
- **E.** Any value derived from an ephemeral value is also ephemeral, so the hash is rejected for a normal argument too.

---

### Question 23 — Answer: B

**Why B is correct:** What does a plan file leave out? Ephemeral values. Terraform doesn't write them into the plan, so the apply job gets the error `No value for required variable`, which explains that the ephemeral variable "was set during the plan phase, and so must also be set during the apply phase." Setting the same `TF_VAR_db_password` in the apply job fixes it. This is the reverse of normal variables, whose values are saved in the plan, and which Terraform refuses to change when you apply that plan.

**Why the others are wrong:**
- **A.** Saved plans work with ephemeral variables, as long as the apply supplies their values again.
- **C.** Refreshing state cannot recover an ephemeral value. Supply it again to the apply job.
- **D.** Ephemeral variables can be set in every usual way, including `TF_VAR_` environment variables.

---

### Question 24 — Answers: C, E

**Why C and E are correct:** What decides the desired state? The configuration. A plan compares the configuration with reality, so the tag survives only if the configuration says so (C), or if Terraform is told to stop managing changes to that argument (E). Option E has a cost: later changes to `tags` in the configuration are ignored for this resource too.

**Why the others are wrong:**
- **A.** A refresh-only apply updates the state, but the configuration still lacks the tag, so the next normal apply removes it.
- **B.** `prevent_destroy` blocks only destroying the instance. Removing a tag is an in-place update.
- **D.** Importing the instance again records the tag in the state, but the configuration still doesn't declare it, so the next apply removes it.

---

### Question 25 — Answer: A (True)

**Why A is correct:** What does an `import` block do once its object is in the state? Nothing. Terraform imports into an address only if that address isn't already managed, so later plans show no import action, and importing into the same address again has no effect. HashiCorp says you can either remove `import` blocks after the import or keep them as a record of where the resource came from, and it recommends keeping them as a historical artifact.

**Why the others are wrong:**
- **B.** Keeping the block records the import decision. An existing binding at the target address satisfies that decision.
