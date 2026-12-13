# Domain 8 — Quiz 1: HCP Terraform

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 13 exam-style questions (8 multiple choice · 3 multiple answer · 2 true/false) · about 1 minute each · answers hidden · full distractor analysis

---

### Question 1 (Objective 8d)

A configuration's 60 resources are tracked in an S3 backend. The team is moving the configuration to the CLI-driven HCP Terraform workspace `orders-prod`.

**Which procedure keeps Terraform managing the same 60 resources?**

- **A.** Replace `backend "s3"` with a `cloud` block, then run `terraform login` and `terraform init`
- **B.** Add a `cloud` block next to `backend "s3"`, then run `terraform init`
- **C.** Run `terraform init` in a fresh checkout that contains only the `cloud` block
- **D.** Delete the `backend` block and upload the state file in the workspace UI

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What connects a working directory to HCP Terraform? The `cloud` block (`organization`, plus `workspaces { name = "orders-prod" }`), which takes the place of a `backend` block. `terraform login` stores an API token in `credentials.tfrc.json`. `terraform init` then detects the backend change and offers to migrate the existing state into the workspace. After a clean `terraform plan` with no changes, retire the old S3 state so that nobody applies against it.

#### Distractor Analysis
- **Why B is incorrect**: A configuration can have a `backend` block or a `cloud` block, never both, and Terraform rejects the combination.
- **Why C is incorrect**: A fresh checkout has no initialized S3 backend to migrate from, so the workspace starts empty and the next plan proposes creating all 60 resources.
- **Why D is incorrect**: Without a `cloud` block, the configuration falls back to the local backend, so local plans ignore the workspace.
</details>

---

### Question 2 (Objective 8a)

A workspace uses the default remote execution mode. On an engineer's laptop, the AWS CLI works with `AWS_PROFILE=prod`, but `terraform plan` fails with `No valid credential sources found`.

**Which TWO statements are true? (Select TWO)**

- **A.** The laptop's `AWS_PROFILE` and AWS credentials are available to the remote run
- **B.** Running `terraform login` again passes the laptop's AWS credentials to the workspace
- **C.** Remote execution mode requires an agent pool inside your own network
- **D.** The plan runs on an HCP Terraform worker, not on the laptop that started it
- **E.** The workspace needs its own credentials, such as dynamic provider credentials

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: D, E**

#### Explanation
Where does a remote plan actually run? On an HCP Terraform worker. The CLI uploads the configuration and streams the output back, but the worker never sees the laptop's AWS profile. Configure credentials on the workspace instead, ideally dynamic provider credentials so that no long-lived keys are stored, or sensitive environment variables.

#### Distractor Analysis
- **Why A is incorrect**: The laptop's AWS environment and profile files never leave the laptop.
- **Why B is incorrect**: The API token from `terraform login` authenticates you to HCP Terraform. It has nothing to do with AWS credentials.
- **Why C is incorrect**: Remote execution uses HashiCorp-managed workers. Agents are needed only for agent execution mode.
</details>

---

### Question 3 (Objective 8d)

HCP Terraform must manage a vSphere cluster whose API is reachable only inside the company data center, and the firewall forbids inbound connections from the internet. Runs must still go through HCP Terraform's run pipeline, including policy checks.

**Which configuration meets the requirements?**

- **A.** Remote execution, with an inbound firewall rule for HCP Terraform's IP ranges
- **B.** Local execution, with runs started from a workstation in the data center
- **C.** Agent execution, with agents in the data center polling HCP Terraform over outbound HTTPS
- **D.** Remote execution, with `allow_unverified_ssl = true` in the vSphere provider

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Who opens the connection? With agent execution, `tfc-agent` processes run on your own infrastructure. They connect *outbound* to HCP Terraform, pick up plan and apply jobs, and reach the private vSphere API locally. The run still goes through HCP Terraform's pipeline (plan, policy checks, apply), and state stays in the workspace.

#### Distractor Analysis
- **Why A is incorrect**: It requires the inbound access that the firewall policy forbids.
- **Why B is incorrect**: In local execution mode, HCP Terraform only stores state. Plans run on the workstation, so the workspace's policy checks never run.
- **Why D is incorrect**: TLS verification is irrelevant. HashiCorp-managed workers still cannot reach an endpoint that blocks inbound traffic.
</details>

---

### Question 4 (Objective 8d)

**True or False:** In remote execution mode, a run uses the Terraform version installed on the machine of the engineer who started it.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
Which binary performs a remote run? The version selected in the workspace's settings. If a configuration declares `required_version = ">= 1.10.0"` and the workspace is pinned to 1.9.8, remote runs fail with `Unsupported Terraform Core version`, even though every engineer has 1.12.2 installed. The fix is to change the workspace's Terraform version setting.

#### Distractor Analysis
- **Why A (True) is incorrect**: The local CLI only uploads the configuration and streams the output. It does not run the remote plan or apply.
</details>

---

### Question 5 (Objective 8c)

An organization has 120 workspaces. The Payments team must plan, apply, and edit variables in its 20 workspaces, including any created later, and nowhere else. A set of AWS variables must apply to exactly those workspaces.

**Which design meets the requirements without per-workspace setup?**

- **A.** Grant the organization-wide "Manage all workspaces" permission and use a global variable set
- **B.** Tag the workspaces `team:payments`, and scope team access and a variable set to the tag
- **C.** Grant Write on each workspace with a script and attach a variable set to each one
- **D.** Use a `Payments` project with a Write project role and a project-scoped variable set

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Which object scopes both permissions and variables to a changing group of workspaces? A project. A team's project role (Read, Write, Maintain, Admin, or Custom) applies to every workspace in the project, including workspaces created later. A variable set scoped to the project applies to the same workspaces automatically.

#### Distractor Analysis
- **Why A is incorrect**: Organization-wide permissions and a global variable set reach all 120 workspaces.
- **Why B is incorrect**: Tags help you find and filter workspaces, but team access and variable sets cannot be scoped to a tag.
- **Why C is incorrect**: It works for today's 20 workspaces, but someone must repeat it for every new Payments workspace.
</details>

---

### Question 6 (Objective 8c)

Every run in the organization must receive the Terraform variable `allowed_regions = ["us-east-1", "us-west-2"]`, and that value must win over workspace variables and CLI `-var` values.

**Which configuration meets the requirement?**

- **A.** A global variable set that contains `allowed_regions`
- **B.** A global variable set marked as a priority variable set
- **C.** A project-scoped variable set in every project
- **D.** A soft-mandatory Sentinel policy that checks `allowed_regions`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What normally beats a variable set? Workspace variables, CLI `-var` values, and local `TF_VAR_` values all outrank ordinary variable sets. A priority variable set wins even against command-line values. From highest to lowest, the order is: priority sets, then CLI `-var`/`-var-file`, local `TF_VAR_` values, workspace variables, workspace-scoped sets, project-scoped sets, global sets, `*.auto.tfvars`, and finally `terraform.tfvars`.

#### Distractor Analysis
- **Why A is incorrect**: An ordinary global set has almost the lowest precedence, so workspace variables and `-var` override it.
- **Why C is incorrect**: Project-scoped sets rank below workspace variables.
- **Why D is incorrect**: A policy can block runs that use a different value, but it never supplies the value.
</details>

---

### Question 7 (Objective 8c)

**True or False:** When two non-priority variable sets with the same owner and scope define the same variable for a workspace, HCP Terraform uses the value from the set whose name comes first in lexical order.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
How does HCP Terraform break a tie between two sets at the same level? By name. If `network-defaults` sets `aws_region = "us-west-2"` and `retail-shared` sets `"us-east-1"`, the run uses `us-west-2`, because `network-defaults` sorts first. Which set was edited or created most recently does not matter, and there is no conflict error. Rename a set or narrow its scope if you need the other value.

#### Distractor Analysis
- **Why B (False) is incorrect**: HashiCorp documents lexical order as the tie-breaker and says edit time is not considered.
</details>

---

### Question 8 (Objective 8c)

The workspace `checkout-api-prod` reads outputs from `net-vpc-prod` with the `tfe_outputs` data source. It must queue a run automatically whenever an apply in `net-vpc-prod` succeeds.

**Which configuration does this?**

- **A.** In `checkout-api-prod`, add `net-vpc-prod` as a run trigger source workspace
- **B.** In `net-vpc-prod`, add a run trigger that names `checkout-api-prod` as its target
- **C.** Connect both workspaces to the same VCS repository
- **D.** Add `depends_on = [data.tfe_outputs.network]` to the checkout resources

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Which workspace owns a run trigger? The downstream one. In `checkout-api-prod`'s settings you list one or more *source* workspaces. Each successful apply in a source queues a run in the downstream workspace, which then reads the new outputs. Runs queued by a trigger wait for confirmation unless auto-apply for run-trigger runs is enabled.

#### Distractor Analysis
- **Why B is incorrect**: The upstream workspace does not name targets. The downstream workspace lists its sources.
- **Why C is incorrect**: VCS triggers fire on commits, not after a successful apply, so both runs would start together instead of in sequence.
- **Why D is incorrect**: `depends_on` orders operations inside one run. It cannot start a run in another workspace.
</details>

---

### Question 9 (Objective 8b)

A Sentinel policy check requires every `aws_ebs_volume` to be encrypted. Non-compliant runs must be blocked, but the `security-leads` team may approve an exception for a specific run. Other non-owner teams must stay blocked.

**Which setup meets the requirements?**

- **A.** Advisory enforcement, with `security-leads` reviewing each warning
- **B.** Hard-mandatory enforcement, because owners can override any failure
- **C.** Soft-mandatory enforcement, with only `security-leads` allowed to override policy failures
- **D.** Hard-mandatory enforcement, with `security-leads` detaching the policy set for each exception

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Which Sentinel enforcement level allows an approved exception? Soft-mandatory. A failure blocks the run until a user with permission to override policies approves it. Granting that permission only to `security-leads` keeps every other non-owner team blocked. Advisory never blocks, and hard-mandatory never allows an override.

#### Distractor Analysis
- **Why A is incorrect**: An advisory failure is only a warning, so non-compliant runs proceed.
- **Why B is incorrect**: In a Sentinel policy check, a hard-mandatory failure cannot be overridden, not even by organization owners.
- **Why D is incorrect**: Detaching the policy set unblocks *every* run in the workspace while it is detached, so the policy is no longer enforced.
</details>

---

### Question 10 (Objective 8b)

**Which TWO statements about OPA policy enforcement in HCP Terraform are true? (Select TWO)**

- **A.** Policies are evaluated before Terraform generates the plan
- **B.** Policies evaluate the plan, so they can check planned values such as `instance_type`
- **C.** A failed `mandatory` policy can be overridden by a user with permission to manage policy overrides
- **D.** OPA policy sets support the `hard-mandatory` enforcement level
- **E.** Policies are evaluated only after the apply, as an audit of completed changes

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: B, C**

#### Explanation
What does a policy need in order to judge `instance_type`? The plan. HCP Terraform evaluates OPA policies after a successful plan and before the apply. OPA has two enforcement levels: `advisory`, which only warns, and `mandatory`, which blocks the apply until a user with the Manage Policy Overrides permission overrides it or a later run complies. Speculative plans on pull requests show the policy results too.

#### Distractor Analysis
- **Why A is incorrect**: Without a plan, there would be no planned values to evaluate.
- **Why D is incorrect**: `hard-mandatory` is a Sentinel level. OPA uses `advisory` and `mandatory`.
- **Why E is incorrect**: Policies gate the apply. They are not an after-the-fact audit.
</details>

---

### Question 11 (Objective 8b)

A workspace is applied only about once a month.

**Which TWO does an HCP Terraform health assessment check between runs? (Select TWO)**

- **A.** Drift: managed resources that changed outside Terraform
- **B.** Continuous validation: `check` blocks and other custom conditions
- **C.** Newer provider versions that satisfy the configuration's constraints
- **D.** Policy compliance of the most recent plan
- **E.** Changes in the estimated monthly cost since the last run

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, B**

#### Explanation
What runs when no run is queued? Health assessments, which HCP Terraform runs on a schedule in the background. Drift detection performs a refresh-only comparison and reports resources that changed outside Terraform. Continuous validation re-evaluates `check` blocks and resource and output conditions. Results appear on the workspace's Health page and can trigger notifications, with no pipeline to maintain.

#### Distractor Analysis
- **Why C is incorrect**: Health assessments consist of drift detection and continuous validation only. They do not look for provider updates.
- **Why D is incorrect**: Policies are evaluated only during runs.
- **Why E is incorrect**: Cost estimation also runs only during runs.
</details>

---

### Question 12 (Objective 8b)

Security bans storing long-lived AWS access keys in HCP Terraform. Each run must receive short-lived credentials, and only workspaces in the `Payments` project may assume the payments role. The organization runs no self-hosted infrastructure.

**Which approach meets every requirement?**

- **A.** Sensitive environment variables in a project-scoped variable set, rotated daily
- **B.** Access keys read from a Vault KV secret by a data source at the start of each plan
- **C.** Agent execution mode on EC2 instances whose instance profile can assume the role
- **D.** Dynamic provider credentials, trusted only for the `Payments` project

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Can a run prove its identity without a stored secret? Yes. With dynamic provider credentials, HCP Terraform signs a workload identity token for each plan and apply phase. The token's subject identifies the organization, project, workspace, and run phase. AWS IAM trusts HCP Terraform as an OIDC provider, and the role's trust policy accepts only subjects from the `Payments` project. The workspaces set `TFC_AWS_PROVIDER_AUTH = true` and `TFC_AWS_RUN_ROLE_ARN`, and each run exchanges its token for temporary credentials.

#### Distractor Analysis
- **Why A is incorrect**: Rotated keys are still long-lived keys stored in HCP Terraform.
- **Why B is incorrect**: Static keys in Vault KV are still long-lived keys, Vault access needs its own credential, and a data source writes the values into state.
- **Why C is incorrect**: Instance profiles avoid stored keys, but agents are self-hosted infrastructure.
</details>

---

### Question 13 (Objective 8b)

Contractors must be able to start plans in the workspace `checkout-api-prod` and see the results, but they must never apply a run or edit variables.

**Which workspace role grants this with the least access?**

- **A.** Read
- **B.** Plan
- **C.** Write
- **D.** Maintain

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What are the fixed workspace roles? Read (view only), Plan (Read plus queueing plans), Write (Plan plus applying runs, editing variables, and locking), and Admin (Write plus settings, team access, and deletion). Custom roles can also be built from individual permissions. Plan is the smallest role that can start plans, and it cannot approve applies or change variables.

#### Distractor Analysis
- **Why A is incorrect**: Read can view runs but cannot queue plans.
- **Why C is incorrect**: Write can apply runs and edit variables.
- **Why D is incorrect**: Maintain is a *project* role, not a workspace role, and it grants far more access than needed.
</details>

---
