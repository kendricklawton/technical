# Domain 8 — Quiz 3: HCP Terraform

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 13 exam-style questions (8 multiple choice · 3 multiple answer · 2 true/false) · about 1 minute each · answers hidden · full distractor analysis

---

### Question 1 (Objective 8a)

A VCS-connected workspace has Auto-apply disabled. A pull request is merged into the workspace's tracked branch.

**What happens?**

- **A.** HCP Terraform applies the changes as soon as the plan succeeds
- **B.** HCP Terraform runs a speculative plan of the merged commit instead of a normal run
- **C.** Nothing happens until someone starts a run manually in the UI
- **D.** A run starts and plans, then waits for a user to confirm the apply

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What does a merge to the tracked branch trigger? A normal run of the new commit. The plan and any policy checks complete, and then the run waits for a user with apply permission to choose Confirm & Apply. With Auto-apply enabled, a successful plan would be applied automatically.

#### Distractor Analysis
- **Why A is incorrect**: That describes a workspace with Auto-apply enabled.
- **Why B is incorrect**: A merge to the tracked branch starts a normal run of the new commit, which is applied once a user confirms it.
- **Why C is incorrect**: VCS-connected workspaces start runs automatically when the tracked branch changes.
</details>

---

### Question 2 (Objective 8b)

Before approving an apply, reviewers want to see how a run changes the monthly bill for supported AWS resources.

**Which feature shows this?**

- **A.** Cost estimation
- **B.** Explorer
- **C.** Health assessments
- **D.** Run triggers

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Which feature turns a plan into a cost estimate? Cost estimation. Once it is enabled, each run shows the estimated monthly cost before and after the change for supported AWS, Azure and Google Cloud resources, before anyone approves the apply.

#### Distractor Analysis
- **Why B is incorrect**: Explorer reports on workspaces, modules, providers and versions across the organization. It does not estimate costs.
- **Why C is incorrect**: Health assessments look for drift and failed checks between runs.
- **Why D is incorrect**: Run triggers queue runs in other workspaces after an apply.
</details>

---

### Question 3 (Objective 8b)

A security team must create, edit and delete the organization's Sentinel policies. It must not change workspace settings or variables, and it must not manage teams.

**What should the security team be given, with the least access?**

- **A.** Membership in the organization's owners team
- **B.** The Admin role on every project
- **C.** The organization-level Manage policies permission
- **D.** The organization-level Manage policy overrides permission

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Where are policies managed? At the organization level. The Manage policies permission lets members create, edit, read, list and delete the organization's Sentinel policies. It also implicitly lets them read runs on every workspace, which they need to set how policy sets are enforced. It grants nothing over workspace settings, variables or teams.

#### Distractor Analysis
- **Why A is incorrect**: The owners team has the maximum permissions in the organization, including managing teams and every workspace.
- **Why B is incorrect**: Project Admin gives full control of every workspace in those projects, including settings, variables and team access, which the security team must not have.
- **Why D is incorrect**: Manage policy overrides lets members override failed soft-mandatory evaluations. It does not let them create or edit policies.
</details>

---

### Question 4 (Objective 8c)

An apply wrote an incorrect state version to the workspace `orders-prod`. An engineer uses the HCP Terraform UI to roll back to the previous state version.

**What does HCP Terraform do?**

- **A.** It deletes every state version newer than the selected one
- **B.** It copies the selected version and makes the copy the current state
- **C.** It queues an apply that changes the infrastructure to match the older state
- **D.** It also restores the configuration version that produced the selected state

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What does a rollback change? Only the workspace's current state. HCP Terraform duplicates the state version you select and makes the duplicate the current state version. The newer versions stay in the history, so rolling back to the version that was the latest undoes the rollback. No infrastructure changes, and the next plan compares the configuration with the restored state.

#### Distractor Analysis
- **Why A is incorrect**: Older and newer versions all remain in the workspace's state history.
- **Why C is incorrect**: A rollback queues no run. Real infrastructure changes only when a later run is applied.
- **Why D is incorrect**: Configuration versions are separate from state versions. The rollback touches only the state.
</details>

---

### Question 5 (Objective 8c)

A global variable set and a project-scoped variable set both define `region`, and neither is a priority set. The workspace `orders-prod` belongs to that project and has no `region` variable of its own.

**Which value does a run in `orders-prod` use?**

- **A.** The project-scoped set's value, because that set is more specific
- **B.** The global set's value, because global sets apply to every workspace in the organization
- **C.** The value from whichever set's name comes first in lexical order
- **D.** Neither, because HCP Terraform reports a conflict and stops the run

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
How does a global set rank against narrower sets? Below all of them. When no priority set is involved, workspace-scoped and project-scoped variable sets always take precedence over global variable sets, whichever owner they have. The lexical order of set names only settles conflicts between sets that have the same scope and owner.

#### Distractor Analysis
- **Why B is incorrect**: Non-priority global sets reach every workspace, but they have the lowest precedence of all variable sets.
- **Why C is incorrect**: Lexical order applies only to conflicting sets with the same scope and owner. These two sets have different scopes.
- **Why D is incorrect**: Precedence resolves the conflict. The run continues with the project-scoped value.
</details>

---

### Question 6 (Objective 8c)

Developers create short-lived workspaces for feature testing and often forget about them. The team wants each workspace's resources destroyed automatically once its state has not changed for five days.

**What should the team configure?**

- **A.** A run trigger that queues a destroy run once the workspace has been idle for five days
- **B.** A notification configuration that queues a destroy run after five days
- **C.** A project variable set that defines `auto_destroy = "5d"` for its workspaces
- **D.** An auto-destroy setting based on five days of inactivity

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What can destroy a workspace's resources on its own? Auto-destroy, which makes a workspace ephemeral. It can run at a set date and time or after a period of inactivity. With the inactivity option, every run that updates the state pushes the scheduled destroy back by the chosen period. Workspaces can inherit auto-destroy settings from their project and override them, and notifications can warn the team 12 and 24 hours before an auto-destroy run.

#### Distractor Analysis
- **Why A is incorrect**: Run triggers start a run after a source workspace applies. They have no timer and no inactivity check.
- **Why B is incorrect**: Notification configurations send messages about events. They cannot start a run.
- **Why C is incorrect**: A variable set only supplies values to the configuration. HCP Terraform does not read workspace settings from variables.
</details>

---

### Question 7 (Objective 8d)

Before handing back a laptop, an engineer runs `terraform logout` on it.

**What happens to the HCP Terraform API token that `terraform login` stored there?**

- **A.** HCP Terraform revokes the token, so it can no longer be used anywhere
- **B.** The CLI deletes its local copy, but the token stays valid until it is revoked
- **C.** The CLI moves the token into the `TF_TOKEN_app_terraform_io` environment variable
- **D.** Nothing changes, because `terraform logout` only cancels the current remote run

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What does `terraform logout` touch? Only local storage. It removes the credentials stored for the hostname, `app.terraform.io` by default, from the local credentials file. The token is not destroyed on the server and remains valid until someone revokes it in HCP Terraform, so a token that may have been exposed should also be revoked there.

#### Distractor Analysis
- **Why A is incorrect**: `terraform logout` does not ask HCP Terraform to revoke anything. Revocation happens in HCP Terraform itself.
- **Why C is incorrect**: Nothing is moved. `TF_TOKEN_` variables are an alternative that users set on purpose.
- **Why D is incorrect**: `terraform logout` manages stored credentials only. It has no effect on runs.
</details>

---

### Question 8 (Objective 8d)

**Which configuration does HashiCorp recommend for connecting Terraform 1.12 to HCP Terraform?**

- **A.** A `backend "remote"` block
- **B.** A `provider "tfe"` block with an organization name
- **C.** A `cloud` block inside the `terraform` block
- **D.** A `backend "http"` block that points at the HCP Terraform API

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
How does a configuration connect to HCP Terraform? With a `cloud` block, added in Terraform 1.1, which sets the organization, the workspaces and optionally a hostname. `terraform init` then connects the working directory and offers to migrate any existing state.

#### Distractor Analysis
- **Why A is incorrect**: The `remote` backend still works, but it is the older integration. HashiCorp recommends the `cloud` block.
- **Why B is incorrect**: The `tfe` provider manages HCP Terraform objects, such as workspaces and teams. It does not store this configuration's state or run it.
- **Why D is incorrect**: The `http` backend is a generic REST state store. It does not run plans and applies in HCP Terraform.
</details>

---

### Question 9 (Objective 8b)

**True or False:** A failing Sentinel policy can modify the plan to fix the violation, for example by adding missing tags.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
What can a policy do? Only pass or fail. Policies read the plan, configuration and state and report a result. To resolve a failure, someone changes the configuration and starts a new run, or an authorized user overrides a failure that allows overrides.

#### Distractor Analysis
- **Why A (True) is incorrect**: Policies never edit plans or configuration.
</details>

---

### Question 10 (Objective 8a)

**True or False:** While a workspace is locked, HCP Terraform can still create new runs in it, but those runs do not start until the workspace is unlocked.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
What does a workspace lock stop? It stops runs from starting, not from being created. Runs created automatically, for example by a VCS push, or manually are queued and wait until someone unlocks the workspace. Users with the Write role or higher can lock a workspace for maintenance, and a run in progress also locks it.

#### Distractor Analysis
- **Why B (False) is incorrect**: A lock does not reject new runs. They are queued and start after the workspace is unlocked.
</details>

---

### Question 11 (Objective 8a)

**Which TWO statements about speculative plans are true? (Select TWO)**

- **A.** They lock the workspace until someone discards them
- **B.** They can never be applied
- **C.** They update the workspace's state
- **D.** A pull request against a VCS-connected workspace's tracked branch can start one
- **E.** They run only on self-hosted agents

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: B, D**

#### Explanation
What is a speculative plan for? Previewing a change. With automatic speculative plans enabled, a pull request against the tracked branch starts one and reports the result to the pull request as a status check. `terraform plan` in a CLI-driven workspace also starts one. Speculative plans cannot be applied, and they never change state.

#### Distractor Analysis
- **Why A is incorrect**: Speculative plans do not wait in the workspace's run queue, and they never block other runs.
- **Why C is incorrect**: Planning reads state but never writes it.
- **Why E is incorrect**: They run in the workspace's execution mode, usually on HCP Terraform's own workers.
</details>

---

### Question 12 (Objective 8b)

**Which TWO HCP Terraform features can stop a run before apply when a configuration breaks company rules? (Select TWO)**

- **A.** Explorer
- **B.** Notification configurations
- **C.** A mandatory run task at the post-plan stage
- **D.** Health assessments
- **E.** A Sentinel or OPA policy with a blocking enforcement level

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: C, E**

#### Explanation
Which features act inside a run? Policy sets and run tasks. Policies evaluate the plan and can stop the run at a blocking level, such as soft or hard mandatory in Sentinel or mandatory in OPA. A mandatory run task stops the run when the external service reports a failure.

#### Distractor Analysis
- **Why A is incorrect**: Explorer reports across the organization, but it never acts on a run.
- **Why B is incorrect**: Notifications report events. They cannot block anything.
- **Why D is incorrect**: Health assessments run between runs and report drift or failed checks. They do not gate applies.
</details>

---

### Question 13 (Objective 8d)

**Which TWO statements about a workspace in local execution mode are true? (Select TWO)**

- **A.** HCP Terraform stores the workspace's state and locks it during operations
- **B.** Sentinel policies are checked before each apply
- **C.** The workspace's environment variables are injected into each run
- **D.** Runs execute on HCP Terraform agents in your network
- **E.** Plans and applies run on the machine where the CLI is started

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, E**

#### Explanation
What does local execution keep from HCP Terraform? Only state storage and locking. Terraform runs on the local machine with that machine's credentials and variables, so run features such as policy checks, cost estimation, run tasks and workspace variables do not apply.

#### Distractor Analysis
- **Why B is incorrect**: Policy checks are part of remote runs, and local execution has none.
- **Why C is incorrect**: Workspace variables are used by remote runs. A local run uses the local environment.
- **Why D is incorrect**: That describes agent execution mode.
</details>

---
