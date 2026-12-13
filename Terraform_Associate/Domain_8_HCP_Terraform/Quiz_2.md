# Domain 8 — Quiz 2: HCP Terraform

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 13 exam-style questions (8 multiple choice · 3 multiple answer · 2 true/false) · about 1 minute each · answers hidden · full distractor analysis

---

### Question 1 (Objective 8a)

A company's own deployment orchestrator, not a VCS provider, must send configuration to HCP Terraform and start runs programmatically.

**Which workflow fits?**

- **A.** The API-driven workflow
- **B.** The VCS-driven workflow
- **C.** The CLI-driven workflow, with engineers running `terraform apply` by hand
- **D.** Local execution mode, with the orchestrator running Terraform itself

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
How does a tool without a VCS connection start runs? Through the HCP Terraform API. The orchestrator creates a configuration version, uploads the configuration as a `.tar.gz` archive, and the workspace queues a run, with the same variables, policies and approvals as any other run.

#### Distractor Analysis
- **Why B is incorrect**: The VCS-driven workflow starts runs from commits and pull requests in a connected repository.
- **Why C is incorrect**: Engineers running commands by hand do not meet the requirement for programmatic runs.
- **Why D is incorrect**: In local execution, HCP Terraform only stores state. Plans and applies would not run in HCP Terraform at all.
</details>

---

### Question 2 (Objective 8b)

The platform team has found 30 workspaces that still pin an outdated AWS provider version. It wants to leave an action item on each of those workspaces that the owning team is notified about and can archive once the work is done.

**Which HCP Terraform feature fits?**

- **A.** A policy set that fails every run in those workspaces
- **B.** A run task that adds a comment to each workspace's next run
- **C.** A change request created for the 30 workspaces
- **D.** A health assessment enabled on each workspace

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Where can an administrator record a to-do on a workspace? In a change request, which is an action item stored on the workspace itself. Administrators usually create one straight from an Explorer query, select the affected workspaces and describe the task. A team notification can alert the owning team, and a team member archives the request once the task is done. Change requests need the HCP Terraform Standard or Premium edition.

#### Distractor Analysis
- **Why A is incorrect**: A policy set evaluates runs. It leaves no action item to track or archive, and failing every run would block the team's other work.
- **Why B is incorrect**: A run task sends run data to an external service during a run. It creates no standing task, and nothing appears until the next run starts.
- **Why D is incorrect**: A health assessment checks for drift and failing checks. It cannot carry the platform team's request.
</details>

---

### Question 3 (Objective 8b)

A CI pipeline must start plans and applies in the workspaces that the `payments` team can access. Its credential must keep working when people join or leave the team.

**Which type of API token should the pipeline use?**

- **A.** An organization API token
- **B.** A team API token for the `payments` team
- **C.** A user API token created by the pipeline's maintainer
- **D.** An agent token from the organization's agent pool

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which token acts for a team instead of a person? A team API token. It allows access to the workspaces that the team can access, without being tied to any specific user, so it survives staff changes and reaches nothing outside the team's workspaces. A team can hold several valid tokens at once, which makes rotation easier.

#### Distractor Analysis
- **Why A is incorrect**: Organization tokens manage organization-level settings and resources, such as creating workspaces and teams. They cannot start runs or create configuration versions.
- **Why C is incorrect**: A user token inherits the permissions of the person who created it. It is tied to that person, so it has to be replaced when they leave.
- **Why D is incorrect**: Agent tokens let the HCP Terraform agents in an agent pool communicate with HCP Terraform. A pipeline does not use them to start runs.
</details>

---

### Question 4 (Objective 8b)

Platform engineers want to share approved, versioned internal modules with every team in the organization, without publishing them publicly.

**Which feature provides this?**

- **A.** Run triggers between the platform workspace and each team's workspaces
- **B.** A global variable set that holds the modules' Git URLs
- **C.** Explorer, filtered to show the platform team's modules
- **D.** The HCP Terraform private registry

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Where do teams find internal modules? In the organization's private registry, which publishes modules from VCS repositories with versions, documentation and inputs, much like the public registry. Teams consume them with sources such as `app.terraform.io/acme/vpc/aws` and a `version` constraint. The registry can also host private providers.

#### Distractor Analysis
- **Why A is incorrect**: Run triggers queue runs after another workspace's apply. They do not distribute code.
- **Why B is incorrect**: Variables cannot be used in a module `source`, and a list of URLs provides no versions or documentation.
- **Why C is incorrect**: Explorer reports on what workspaces use. It does not publish modules.
</details>

---

### Question 5 (Objective 8c)

The variable `aws_region` must reach every workspace in the `Networking` and `Payments` projects, including workspaces created there later, and no other workspace.

**Which configuration does this?**

- **A.** A global variable set
- **B.** One variable set scoped to the `Networking` and `Payments` projects
- **C.** A workspace variable in each existing workspace of the two projects
- **D.** A priority global variable set

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
How do you target several projects at once? An organization-owned variable set can be scoped to specific projects. It then applies to every workspace in those projects, including workspaces created or moved there later.

#### Distractor Analysis
- **Why A is incorrect**: A global set applies to every workspace in the organization.
- **Why C is incorrect**: That misses workspaces created later, and every copy must be maintained separately.
- **Why D is incorrect**: A global set reaches every workspace, whether or not it is a priority set. Priority affects only which value wins.
</details>

---

### Question 6 (Objective 8c)

The `data-platform` team must create and delete workspaces in the `Analytics` project and fully manage those workspaces. It must not manage team access to the project or delete the project.

**Which project role fits?**

- **A.** Read
- **B.** Write
- **C.** Maintain
- **D.** Admin

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
What separates the project roles? Write gives write access to every workspace in the project. Maintain adds full control of those workspaces, including creating and deleting them. Admin also controls the project itself, including team access and deleting the project. Maintain is the least access that meets the requirement.

#### Distractor Analysis
- **Why A is incorrect**: Read only allows viewing.
- **Why B is incorrect**: Write allows runs and variable changes, but not creating or deleting workspaces.
- **Why D is incorrect**: Admin also allows managing team access and deleting the project, which the team must not do.
</details>

---

### Question 7 (Objective 8d)

The workspace `orders-prod` is set to Terraform 1.11. Before moving it to 1.12, the team wants to confirm that the configuration plans cleanly with 1.12, without changing any workspace setting.

**What should the team do?**

- **A.** Change the workspace's Terraform version to 1.12, then queue a normal run
- **B.** Add `required_version = "1.12.2"` to the configuration, then queue a run
- **C.** Run `terraform init -upgrade` against the workspace from a laptop
- **D.** Queue a plan-only run that uses Terraform 1.12

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
How do you test a new Terraform version without touching the workspace? With a speculative plan. A plan-only run can use a different Terraform version than the one selected for the workspace, which shows whether the configuration is compatible before anyone changes the setting. A speculative plan is never applied, so the state and the infrastructure stay as they are.

#### Distractor Analysis
- **Why A is incorrect**: It changes the workspace setting, which the team wants to avoid, and a normal run can go on to apply.
- **Why B is incorrect**: `required_version` only limits which Terraform versions may run the configuration. The workspace would still run 1.11, and the run would fail the constraint.
- **Why C is incorrect**: `-upgrade` installs newer providers and modules within their constraints. Remote runs keep using the Terraform version selected for the workspace.
</details>

---

### Question 8 (Objective 8d)

A CLI-driven workspace uses remote execution, and its AWS credentials are stored as workspace environment variables. An engineer's laptop has no AWS credentials. The engineer runs `terraform import aws_s3_bucket.logs acme-logs` from the laptop.

**What happens?**

- **A.** It runs on the laptop without the workspace's environment variables, and AWS authentication fails
- **B.** It runs remotely in HCP Terraform, using the workspace's environment variables
- **C.** The CLI rejects the command, because a workspace that uses remote execution can't import resources
- **D.** It runs on the laptop, and HCP Terraform passes the workspace's environment variables to it

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Where does `terraform import` run? HCP Terraform does not support remote execution for the `terraform import` command. The workspace acts only as the state backend, and the command runs on the engineer's machine, where the workspace's environment variables are not available. The AWS provider therefore finds no credentials. HashiCorp recommends `import` blocks instead, because they are planned and applied in normal remote runs.

#### Distractor Analysis
- **Why B is incorrect**: Remote execution covers plans and applies, not the `terraform import` command.
- **Why C is incorrect**: The command is allowed. It simply runs locally, against the workspace's remote state.
- **Why D is incorrect**: HCP Terraform does not send workspace environment variables to local commands. Provider credentials must be set where the command runs.
</details>

---

### Question 9 (Objective 8a)

**True or False:** With Terraform CLI 1.6 or later, `terraform plan -out=tfplan` works with an HCP Terraform workspace, and `terraform apply tfplan` applies that saved plan.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
Do saved plans work with remote runs? Yes, since Terraform CLI 1.6. The plan runs in HCP Terraform, the local file refers to that run, and `terraform apply tfplan` confirms and applies exactly that plan, as long as the workspace has not changed since.

#### Distractor Analysis
- **Why B (False) is incorrect**: Older CLI versions could not save remote plans, but saved plans have been supported since 1.6.
</details>

---

### Question 10 (Objective 8c)

**True or False:** To read another workspace's outputs, the `tfe_outputs` data source needs access to that workspace's full state.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
Why does HashiCorp recommend `tfe_outputs` for sharing data between HCP Terraform workspaces? Because it reads only the source workspace's outputs. The `terraform_remote_state` data source needs access to the full state, which contains every resource attribute, so it exposes far more than the consumer needs.

#### Distractor Analysis
- **Why A (True) is incorrect**: `tfe_outputs` needs only permission to read the workspace's state outputs. It is `terraform_remote_state` that needs full state access.
</details>

---

### Question 11 (Objective 8b)

**Which TWO policy-as-code frameworks can HCP Terraform enforce in policy sets? (Select TWO)**

- **A.** Sentinel
- **B.** Kyverno
- **C.** Open Policy Agent (OPA)
- **D.** AWS Config rules
- **E.** Checkov

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, C**

#### Explanation
Which frameworks do policy sets support? Sentinel, HashiCorp's policy language, and OPA, whose policies are written in Rego. Both evaluate the plan before anything is applied. Other scanners can be connected through run tasks.

#### Distractor Analysis
- **Why B is incorrect**: Kyverno is a Kubernetes admission controller, not an HCP Terraform policy framework.
- **Why D is incorrect**: AWS Config evaluates resources inside AWS after they exist, not Terraform plans.
- **Why E is incorrect**: Checkov is a third-party scanner. It can run in a pipeline or as a run task, but not in a policy set.
</details>

---

### Question 12 (Objective 8c)

**Which TWO statements about HCP Terraform projects are true? (Select TWO)**

- **A.** A workspace created without choosing a project stays outside every project
- **B.** A project can be deleted only when it contains no workspaces or Stacks
- **C.** Moving a workspace to another project copies it, and the original stays in the old project
- **D.** The Default Project can be deleted once all of its workspaces are moved out
- **E.** A project's name must be unique within its organization

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: B, E**

#### Explanation
What rules govern projects? A project must be empty, with no workspaces or Stacks left in it, before it can be deleted, and its name must be unique within the organization. Workspaces that are not placed in another project belong to the organization's Default Project, which can be renamed but never deleted.

#### Distractor Analysis
- **Why A is incorrect**: By default, workspaces belong to the organization's Default Project.
- **Why C is incorrect**: Moving a workspace changes the project it belongs to. No copy is made.
- **Why D is incorrect**: The Default Project can be renamed, but it cannot be deleted, even when it is empty.
</details>

---

### Question 13 (Objective 8d)

**Which TWO statements about the `cloud` block are true? (Select TWO)**

- **A.** Its arguments can't refer to input variables or local values
- **B.** It must be placed in a file named `cloud.tf` in the root module
- **C.** A `cloud` block in a child module stores that module's resources in their own workspace
- **D.** When `hostname` is omitted, it connects to `app.terraform.io`
- **E.** It is declared as `backend "cloud"` inside the `terraform` block

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, D**

#### Explanation
How does Terraform read the `cloud` block? Like a backend, it is processed during `terraform init`, before the configuration is evaluated, so its arguments accept only literal values. `organization = var.org` or `organization = local.org` fails with `Variables not allowed`; environment variables such as `TF_CLOUD_HOSTNAME` exist for values that must vary. `hostname` defaults to `app.terraform.io`, so only Terraform Enterprise users need to set it.

#### Distractor Analysis
- **Why B is incorrect**: Terraform loads every `.tf` file in the root module, so the block can sit in any of them, inside the `terraform` block.
- **Why C is incorrect**: Only the root module's `cloud` block is used. Terraform 1.12 ignores one in a child module, and every resource stays in the root configuration's state.
- **Why E is incorrect**: There is no backend type named `cloud`. `terraform init` fails with `Unsupported backend type` and asks for a `cloud` block instead.
</details>

---
