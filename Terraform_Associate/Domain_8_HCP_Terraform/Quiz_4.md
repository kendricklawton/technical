# Domain 8 — Quiz 4: HCP Terraform

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 13 exam-style questions (8 multiple choice · 3 multiple answer · 2 true/false) · about 1 minute each · answers hidden · full distractor analysis

---

### Question 1 (Objective 8a)

A team must remove every resource managed by the workspace `legacy-app` and then delete the workspace.

**What should it do?**

- **A.** Delete the workspace, because HCP Terraform destroys a deleted workspace's resources
- **B.** Queue a destroy plan from the workspace settings, apply it, then delete the workspace
- **C.** Run `terraform state rm` for each resource in the workspace's state, then delete the workspace
- **D.** Switch the workspace to local execution mode, then delete the workspace

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Does deleting a workspace remove its infrastructure? No. Deleting a workspace never triggers a destroy run. By default, workspace admins can delete only a workspace that manages no infrastructure. If an organization owner force-deletes one that does, its resources keep running with nothing managing them. HashiCorp recommends destroying first: queue a destroy plan from the workspace's settings, apply it, and then delete the workspace.

#### Distractor Analysis
- **Why A is incorrect**: Deleting a workspace never destroys infrastructure. A forced deletion would leave the resources running, unmanaged.
- **Why C is incorrect**: `terraform state rm` makes Terraform forget each resource. Nothing is destroyed.
- **Why D is incorrect**: The execution mode only changes where runs execute. Deleting the workspace afterward still destroys nothing.
</details>

---

### Question 2 (Objective 8b)

A policy set is applied globally. The workspace `sandbox-dev` must be skipped, while every other workspace, including workspaces created later, must still be checked.

**What should be configured?**

- **A.** Exclude `sandbox-dev` from the policy set
- **B.** Scope the policy set to every other workspace, one at a time
- **C.** Move `sandbox-dev` into a project that has no policy sets
- **D.** Set the policies to advisory in `sandbox-dev` only

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
How do you carve one workspace out of a broad scope? With an exclusion. A policy set can apply globally, to projects, to workspaces or Stacks, or to workspaces with specific tags, and any project, workspace, Stack or tag that should not be checked can be excluded from the set. The global scope still reaches workspaces created later.

#### Distractor Analysis
- **Why B is incorrect**: Workspace-by-workspace scoping covers only the workspaces that exist today. New workspaces would go unchecked until someone added them.
- **Why C is incorrect**: A global policy set applies to every workspace in the organization, whichever project it is in.
- **Why D is incorrect**: Enforcement levels belong to the policies in the set, so they apply wherever the set applies. They cannot be changed for one workspace.
</details>

---

### Question 3 (Objective 8b)

A team wants a Slack message whenever a run in its workspace is waiting for approval.

**Which feature does this?**

- **A.** A run task at the pre-apply stage
- **B.** A run trigger that targets the workspace
- **C.** Explorer, filtered to runs that need approval
- **D.** A notification configuration on the workspace

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
How does a workspace send run events to people? Through notification configurations. They deliver chosen run events, such as a run needing attention, completing or failing, to Slack, Microsoft Teams, email or a generic webhook.

#### Distractor Analysis
- **Why A is incorrect**: Run tasks send run data to an external service for a pass or fail result, and they can block runs. They are not a messaging channel.
- **Why B is incorrect**: Run triggers queue runs after another workspace's apply.
- **Why C is incorrect**: Explorer is a reporting view. It does not send messages.
</details>

---

### Question 4 (Objective 8c)

Engineers want detailed Terraform logs in the output of remote runs in the workspace `orders-prod`.

**What should they configure?**

- **A.** A Terraform variable named `TF_LOG` with the value `DEBUG` in the workspace
- **B.** An environment variable `TF_LOG=DEBUG` in the workspace
- **C.** `export TF_LOG=DEBUG` on the laptop before running `terraform apply`
- **D.** A `-debug` option added to the run's command line

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which variable category reaches the Terraform process? Environment variables. Workspace variables are either Terraform variables, which fill `variable` blocks, or environment variables, which are set in the run's shell. `TF_LOG` is read from the environment, so it must be an environment variable in the workspace.

#### Distractor Analysis
- **Why A is incorrect**: A Terraform variable would set an input variable named `TF_LOG`, which the configuration does not declare.
- **Why C is incorrect**: `TF_LOG` on the laptop affects only the local CLI process, not the remote run.
- **Why D is incorrect**: Terraform has no `-debug` option. Logging is configured with environment variables.
</details>

---

### Question 5 (Objective 8c)

One repository holds two configurations in the directories `network/` and `app/`, and each has its own VCS-driven workspace. Each workspace must run only its own directory, and a commit that changes only `app/` must not queue a run in the network workspace.

**What should be configured?**

- **A.** One workspace for the whole repository that passes `-chdir` to each run
- **B.** Workspace tags `network` and `app`, so each workspace runs only the matching directory
- **C.** A working directory for each workspace, with runs triggered only by changes in it
- **D.** A `cloud` block in each directory that names a different organization

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
How can two workspaces share a repository? Each workspace's Terraform working directory setting tells HCP Terraform where to run. Its automatic run triggering can then be limited to changes in specified paths, using trigger patterns or prefixes, so a commit to `app/` queues a run only in the app workspace.

#### Distractor Analysis
- **Why A is incorrect**: A VCS-driven run is not started from a command line, so there is nowhere to pass `-chdir`, and one workspace would mix both configurations in one state.
- **Why B is incorrect**: Workspace tags group and select workspaces. They do not tell HCP Terraform which directory to run or which commits to react to.
- **Why D is incorrect**: The organization is irrelevant here, and a `cloud` block does not decide where a VCS-driven workspace runs or which commits trigger it.
</details>

---

### Question 6 (Objective 8b)

The platform team needs a list of every workspace in the organization that still uses a version of its VPC module older than 3.0.

**Which feature answers this most directly?**

- **A.** Explorer
- **B.** An advisory Sentinel policy that fails when an old module version is used
- **C.** Health assessments on every workspace
- **D.** A post-plan run task that reports the module versions in each plan

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Which feature gives an organization-wide inventory? Explorer. It lists workspaces, modules, providers and Terraform versions across the organization and can filter by version, so the team can find every workspace on an old module without waiting for runs.

#### Distractor Analysis
- **Why B is incorrect**: A policy reports only when a workspace runs, so idle workspaces would never appear.
- **Why C is incorrect**: Health assessments look for drift and failed checks. They do not report module versions.
- **Why D is incorrect**: A run task also reports only when a workspace runs, so idle workspaces would never appear.
</details>

---

### Question 7 (Objective 8d)

On a Linux laptop with no custom CLI configuration, an engineer runs `terraform login`.

**Where does Terraform save the API token it obtains?**

- **A.** In the `cloud` block of the configuration in the current directory
- **B.** In `.terraform/terraform.tfstate` inside the working directory
- **C.** In a `TF_TOKEN_app_terraform_io` line that it adds to the shell profile
- **D.** In `~/.terraform.d/credentials.tfrc.json`, as plain text

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Where do CLI credentials live? Unless a credentials helper is configured in the CLI configuration, `terraform login` saves the token in plain text in `credentials.tfrc.json` under `~/.terraform.d/`. Every configuration on the machine then uses it for that hostname, so the file needs the same protection as a password.

#### Distractor Analysis
- **Why A is incorrect**: `terraform login` never edits configuration files. A token written into a `cloud` block would also end up in version control.
- **Why B is incorrect**: `.terraform/terraform.tfstate` records the working directory's backend or HCP Terraform settings. Login does not store tokens there.
- **Why C is incorrect**: `terraform login` does not edit shell profiles. `TF_TOKEN_` variables are an alternative that users set themselves.
</details>

---

### Question 8 (Objective 8d)

A configuration already uses a `cloud` block. After editing the block, an engineer runs `terraform init -reconfigure`, as they would after changing a backend.

**What happens?**

- **A.** Init forgets the old settings and starts the workspace with empty state
- **B.** Init copies the existing state into the newly configured workspace
- **C.** Init fails, because `-reconfigure` applies only to state backends
- **D.** Init succeeds, but the new settings take effect only after `terraform login`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Does HCP Terraform need `-reconfigure`? No. Terraform 1.12 stops with `Invalid command-line option`, explaining that `-reconfigure` is for in-place reconfiguration of state backends only and is not needed when changing HCP Terraform settings. A plain `terraform init` activates new `cloud` settings automatically. `-migrate-state` and `-backend-config` are rejected the same way.

#### Distractor Analysis
- **Why A is incorrect**: That describes `-reconfigure` with a backend. With a `cloud` block, the option is rejected before anything changes.
- **Why B is incorrect**: That describes `-migrate-state` with a backend, and that option is also rejected when a `cloud` block is used.
- **Why D is incorrect**: The command fails. `terraform login` only stores an API token, and it does not activate configuration settings.
</details>

---

### Question 9 (Objective 8c)

**True or False:** Moving a workspace to another project changes which project-level team roles apply to it.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
Where do project roles apply? To every workspace that is currently in the project. After a move, the old project's team roles, variable sets and policy sets stop applying, and the new project's start applying. Review access before moving a workspace.

#### Distractor Analysis
- **Why B (False) is incorrect**: Access granted through projects follows the workspace's current project.
</details>

---

### Question 10 (Objective 8d)

**True or False:** With the HCP Terraform `cloud` integration, setting `TF_WORKSPACE` to a name that does not exist creates a new workspace with that name.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
What does `TF_WORKSPACE` do with the `cloud` block? It selects an existing workspace. HCP Terraform does not create a workspace from the variable, so the workspace must exist first.

#### Distractor Analysis
- **Why A (True) is incorrect**: The variable only selects a workspace. Create workspaces in the UI, with the API, with the `tfe` provider, or with `terraform workspace new` when the `cloud` block uses tags.
</details>

---

### Question 11 (Objective 8a)

In a CLI-driven workspace with remote execution, an engineer runs `terraform apply`.

**Which TWO statements are true? (Select TWO)**

- **A.** The plan runs on the laptop, and only the apply runs in HCP Terraform
- **B.** The CLI uploads the configuration directory to HCP Terraform
- **C.** The plan and apply run remotely, and their output streams to the terminal
- **D.** The new state is written to `terraform.tfstate` on the laptop
- **E.** Workspace variables are ignored, because the run was started from the CLI

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: B, C**

#### Explanation
What happens during a remote apply? The CLI uploads the configuration, and HCP Terraform plans and applies it with the workspace's variables, credentials and Terraform version while the output streams to the terminal. The new state is stored in the workspace.

#### Distractor Analysis
- **Why A is incorrect**: Both the plan and the apply run remotely.
- **Why D is incorrect**: State is stored in HCP Terraform, not on the laptop.
- **Why E is incorrect**: Workspace variables and variable sets apply to every remote run, including runs started from the CLI.
</details>

---

### Question 12 (Objective 8b)

**A team has the Read role on the workspace `payments-prod`. Which TWO actions can its members perform? (Select TWO)**

- **A.** Queue a plan to preview a change
- **B.** Lock the workspace for a maintenance window
- **C.** Read the workspace's complete state
- **D.** View the workspace's runs and the log output of each stage
- **E.** Edit the value of a workspace variable

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: C, D**

#### Explanation
What does the Read role include? It is meant for people who need to see the status and configuration of the infrastructure without maintaining it. Members can read runs, including the run history, run status and the log output of each stage, read the variables the workspace has access to, and read the workspace's complete state.

#### Distractor Analysis
- **Why A is incorrect**: Queuing plans needs the Plan role or higher.
- **Why B is incorrect**: Locking and unlocking the workspace needs the Write role or higher.
- **Why E is incorrect**: Editing variables needs read and write variable access, which comes with the Write role or higher.
</details>

---

### Question 13 (Objective 8c)

A global variable set, which is not a priority set, defines `instance_type = "t3.small"`.

**Which TWO sources override it for a CLI-driven run? (Select TWO)**

- **A.** A workspace variable named `instance_type`
- **B.** `-var="instance_type=t3.large"` on the `terraform plan` command line
- **C.** `instance_type` in a `terraform.tfvars` file in the configuration
- **D.** `instance_type` in a `prod.auto.tfvars` file in the configuration
- **E.** The `default` in the `variable "instance_type"` block

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, B**

#### Explanation
How does precedence work in HCP Terraform? From highest to lowest: priority variable sets, command-line `-var` and `-var-file` values in CLI-driven runs, local `TF_VAR_` variables in CLI-driven runs, workspace variables, variable sets scoped to workspaces or projects, global variable sets, `*.auto.tfvars` files, and finally `terraform.tfvars`.

#### Distractor Analysis
- **Why C is incorrect**: `terraform.tfvars` ranks below `*.auto.tfvars` files and every variable set.
- **Why D is incorrect**: `*.auto.tfvars` files rank below every variable set.
- **Why E is incorrect**: A default applies only when no source sets the variable.
</details>

---
