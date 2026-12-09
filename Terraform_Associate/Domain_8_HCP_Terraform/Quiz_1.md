# Domain 8 — Quiz 1: HCP Terraform

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 13 scenario questions · answers hidden · full distractor analysis

---

### Question 1: Moving from S3 to HCP Terraform (Objective 8d)

A configuration with 60 managed resources stores its state with `backend "s3"`. The team is moving it to the CLI-driven HCP Terraform workspace `orders-prod` in the organization `acme-platform`. Terraform must keep managing the same 60 resources.

**Which procedure completes the move?**

- **A.** Keep the `backend "s3"` block, add a `cloud` block beside it, and run `terraform init` so state is mirrored to both
- **B.** Replace the `backend` block with a `cloud` block, run `terraform login`, then run `terraform init` and accept the migration
- **C.** Start a fresh checkout, configure only the empty HCP workspace, and run `terraform init` there
- **D.** Delete the `backend` block, upload the S3 state file through the workspace UI, then run `terraform plan` locally

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What connects a working directory to HCP Terraform? The `cloud` block (`organization`, plus `workspaces { name = "orders-prod" }`), which takes the place of a `backend` block. `terraform login` stores an API token in `credentials.tfrc.json`, and `terraform init` detects the backend change and offers to migrate the existing state into the workspace. After a clean `terraform plan` (no changes), retire the old S3 state so nobody applies against it.

#### Distractor Analysis
- **Why A is incorrect**: A configuration can have either a `backend` block or a `cloud` block, never both, and Terraform rejects the combination.
- **Why C is incorrect**: The fresh checkout has no initialized S3 backend to migrate. The empty workspace has no bindings for the 60 objects.
- **Why D is incorrect**: Without a `cloud` block the configuration falls back to the local backend, so the plan runs against an empty local state and ignores the workspace.
</details>

---

### Question 2: A remote plan without credentials (Objective 8a)

After the move to HCP Terraform, the workspace uses the default remote execution mode. On an engineer's laptop, `aws sts get-caller-identity` succeeds with `AWS_PROFILE=prod`, yet `terraform plan` fails with the AWS provider error `No valid credential sources found`. Runs must stay in remote execution.

**Which change fixes the plan?**

- **A.** Export `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` in the shell, because remote runs copy the caller's environment
- **B.** Run `terraform login` again, because the API token it stores also carries the laptop's cloud credentials
- **C.** Switch the workspace to local execution mode, so plans use the credentials already on the engineer's laptop
- **D.** Give the workspace its own credentials, as sensitive environment variables or dynamic provider credentials

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Where does a remote plan actually run? On an HCP Terraform worker, not on the laptop. The CLI uploads the configuration and streams the output back, but the remote worker does not inherit the laptop's AWS profile. The laptop's profile never leaves the laptop. Configure credentials on the workspace, ideally with dynamic provider credentials so that no long-lived keys are stored.

#### Distractor Analysis
- **Why A is incorrect**: Shell environment variables are not sent to remote runs. (Only Terraform input values you pass explicitly, such as `-var` or `TF_VAR_` values in CLI-driven runs, take part in the run.)
- **Why B is incorrect**: The API token authenticates you to HCP Terraform. It has nothing to do with AWS credentials.
- **Why C is incorrect**: It would work, but local execution moves the runs onto laptops, which breaks the requirement to stay remote.
</details>

---

### Question 3: Reaching a private vSphere (Objective 8d)

HCP Terraform must manage a VMware vSphere cluster whose API is reachable only inside the company data center. The data center firewall forbids any inbound connection from the internet. Runs must still go through HCP Terraform's run pipeline, including policy checks, and the state must stay in HCP Terraform.

**Which configuration meets every requirement?**

- **A.** Agent execution mode, with HCP Terraform agents inside the data center polling HCP Terraform over outbound HTTPS
- **B.** Remote execution mode, plus an inbound firewall rule that allows HCP Terraform's published IP ranges
- **C.** Local execution mode, with plans and applies started from an administrator workstation in the data center
- **D.** Remote execution mode, with the vSphere provider set to `allow_unverified_ssl = true` for the private endpoint

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Who opens the connection? With agent execution, a pool of `tfc-agent` processes runs on your own infrastructure. The agents connect *outbound* to HCP Terraform, pick up plan and apply jobs, and reach the private vSphere API locally. The run still flows through HCP Terraform's pipeline (plan, applicable policy and cost checks, apply), and state stays in the workspace.

#### Distractor Analysis
- **Why B is incorrect**: It would work technically, but it requires the inbound access that the firewall policy forbids.
- **Why C is incorrect**: In local execution mode HCP Terraform only stores state. Plans run on the workstation, so the workspace's policy checks never run.
- **Why D is incorrect**: TLS verification is irrelevant here. HashiCorp-managed workers still cannot reach a private, inbound-blocked endpoint.
</details>

---

### Question 4: The version that runs remotely (Objective 8d)

A configuration declares `required_version = ">= 1.10.0"` because it uses ephemeral resources. Every engineer has Terraform 1.12.2 installed locally. Remote runs in the workspace `orders-prod` fail with `Unsupported Terraform Core version`, stating that "This configuration does not support Terraform version 1.9.8."

**Which change makes the remote runs succeed?**

- **A.** Upgrade each engineer's CLI again, because remote runs use the version of the CLI that started the run
- **B.** Run `terraform init -upgrade`, which records the required Terraform version in `.terraform.lock.hcl`
- **C.** Change the workspace's Terraform version setting to a 1.12.x release that satisfies the constraint
- **D.** Lower `required_version` to `">= 1.9.0"`, so that the workspace's current version satisfies it

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Which binary performs a remote run? The one selected in the workspace's settings, whatever version the engineer runs locally. Here the workspace is pinned to 1.9.8, which fails the `required_version` check. Selecting a 1.12.x release in the workspace settings fixes the run. Review the next plan, because a newer version may upgrade the state format.

#### Distractor Analysis
- **Why A is incorrect**: The local CLI only uploads the configuration and streams output; it doesn't execute the remote run.
- **Why B is incorrect**: The lock file records provider selections only, never Terraform versions.
- **Why D is incorrect**: The version check would pass, but Terraform 1.9.8 does not support ephemeral resources, so the run would fail on the configuration itself.
</details>

---

### Question 5: Access for a group of workspaces (Objective 8c)

An organization has 120 workspaces. The Payments team needs to plan, apply, and edit variables in its 20 workspaces and in any Payments workspace created later, but must not touch any other workspace. A set of AWS role variables must apply to exactly those workspaces. Nobody should have to configure workspaces one by one.

**Which design meets every requirement?**

- **A.** Grant the team the organization-level "Manage all workspaces" permission, and add the AWS variables to a global variable set
- **B.** Put the workspaces in a `Payments` project, grant the team the Write project role, and scope a variable set to that project
- **C.** Tag the 20 workspaces `team:payments`, then attach the team's access and a variable set to that tag
- **D.** Grant Write on each workspace with a script, and attach a workspace-scoped variable set to each of the 20 workspaces

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which object scopes both permissions and variables to a changing group of workspaces? A project. A team's project role (Read, Write, Maintain, Admin, or Custom) applies to every workspace in the project, including workspaces created later. A variable set scoped to the project applies to the same workspaces automatically. Everything is configured once, at the project level.

#### Distractor Analysis
- **Why A is incorrect**: Organization-wide permissions and a global variable set reach all 120 workspaces, which breaks the "must not touch any other workspace" requirement.
- **Why C is incorrect**: Tags help you find and select workspaces, but team access and variable sets cannot be scoped to a tag.
- **Why D is incorrect**: It works for today's 20 workspaces, but it is per-workspace configuration that someone must repeat for every new Payments workspace.
</details>

---

### Question 6: A value nobody can override (Objective 8c)

The security team requires every run in the organization to receive the Terraform variable `allowed_regions = ["us-east-1", "us-west-2"]`. Workspace administrators often set their own workspace variables, and CLI-driven runs sometimes pass `-var`. The security team's value must be supplied to every run automatically and must win over both.

**Which configuration meets the requirement?**

- **A.** A global variable set that contains `allowed_regions`
- **B.** A project-scoped variable set in every project, which outranks workspace variables
- **C.** A soft-mandatory Sentinel policy that fails any run with a different `allowed_regions`
- **D.** A global variable set marked as a priority variable set

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What normally beats a variable set? Workspace variables, CLI `-var` values, and local `TF_VAR_` values all outrank ordinary variable sets. A global priority variable set wins even against command-line values. For ordinary sets with the same owner, the order from highest to lowest is priority sets → CLI `-var`/`-var-file` → local `TF_VAR_` → workspace variables → workspace-scoped sets → project-scoped sets → global sets → `*.auto.tfvars` → `terraform.tfvars`.

#### Distractor Analysis
- **Why A is incorrect**: A normal global set has almost the lowest precedence, so workspace variables and `-var` override it.
- **Why B is incorrect**: Project-scoped sets rank *below* workspace variables, so the premise is wrong.
- **Why C is incorrect**: A policy can block runs that carry a different value, but it never supplies the value. Runs still need it from somewhere.
</details>

---

### Question 7: Two variable sets, one key (Objective 8c)

The workspace `checkout-api` belongs to the project `Retail`. Two organization-owned, non-priority variable sets are scoped to `Retail`: `network-defaults` sets `aws_region = "us-west-2"`, and `retail-shared` sets `aws_region = "us-east-1"`. `retail-shared` was edited most recently. No workspace variable or other set defines `aws_region`.

**Which value does a run in `checkout-api` use?**

- **A.** `us-west-2`, because `network-defaults` sorts lexically before `retail-shared`
- **B.** `us-east-1`, because the most recently edited variable set takes precedence
- **C.** Neither; the run fails with a conflict until one set is removed from the project
- **D.** `us-east-1`, because a variable set created later overrides an older one

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
How does HCP Terraform break a tie between two sets at the same priority, ownership tier and scope? By name. It uses the value from the set whose name comes first in lexical order, no matter which set was edited or created most recently. `network-defaults` sorts before `retail-shared`, so `us-west-2` wins. Rename a set or narrow its scope if you need the other value.

#### Distractor Analysis
- **Why B is incorrect**: HashiCorp's documentation says explicitly that edit time doesn't matter.
- **Why C is incorrect**: Same-scope overlaps are resolved silently by name, without an error.
- **Why D is incorrect**: Creation order plays no part either.
</details>

---

### Question 8: Chaining two workspaces (Objective 8c)

The workspace `checkout-api-prod` reads the VPC and subnet IDs that the workspace `net-vpc-prod` exposes as outputs, using the `tfe_outputs` data source. The team wants `checkout-api-prod` to queue a run automatically whenever an apply in `net-vpc-prod` succeeds.

**Which configuration does this?**

- **A.** On `net-vpc-prod`, add a run trigger that names `checkout-api-prod` as its target workspace
- **B.** Connect both workspaces to the same repository, so that a push to the network code queues both runs
- **C.** On `checkout-api-prod`, add `net-vpc-prod` as a run trigger source workspace
- **D.** Add `depends_on = [data.tfe_outputs.network]` to the resources in the checkout configuration

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Which workspace owns a run trigger? The downstream one. In `checkout-api-prod`'s settings you list one or more *source* workspaces; each successful apply in a source queues a run in the downstream workspace, which then reads the new outputs. Runs queued by a trigger wait for confirmation unless the workspace's separate auto-apply setting for run-trigger runs is enabled.

#### Distractor Analysis
- **Why A is incorrect**: Run triggers are configured on the downstream workspace, which lists its sources; the upstream workspace doesn't name targets.
- **Why B is incorrect**: VCS triggers fire on commits, not after a successful apply, and both runs would start together instead of in sequence.
- **Why D is incorrect**: `depends_on` orders operations inside one run. It can't start a run in another workspace.
</details>

---

### Question 9: A policy with controlled exceptions (Objective 8b)

A Sentinel policy runs as a policy check and requires every `aws_ebs_volume` to be encrypted. Non-compliant runs must be blocked, but members of the `security-leads` team may approve an exception for a specific run after review. Other non-owner teams must stay blocked, and the policy must stay in force for all other runs.

**Which enforcement setup meets these requirements?**

- **A.** Advisory, with the `security-leads` team reviewing every policy warning in the run log before the apply proceeds
- **B.** Soft mandatory, with `security-leads` the only non-owner team granted permission to override policy failures
- **C.** Hard mandatory, because organization owners and policy authors can always override hard-mandatory failures
- **D.** Hard mandatory, with `security-leads` removing the policy set from the workspace while the exception run goes through

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Who may approve an exception to this Sentinel check? A soft-mandatory failure blocks the run until an authorized user approves an override. Granting the workspace permission to the designated non-owner team meets the requirement. Organization owners retain their administrative permissions.

#### Distractor Analysis
- **Why A is incorrect**: Advisory failures never block, so a non-compliant run would proceed unless a human happened to stop it.
- **Why C is incorrect**: The stem specifies a Sentinel policy check. A hard-mandatory check blocks the run. The policy-set option for hard-mandatory overrides applies to Sentinel policy evaluations.
- **Why D is incorrect**: Removing the policy set unblocks *every* run in that workspace while it is detached, which breaks "the policy must stay in force."
</details>

---

### Question 10: When policies run (Objective 8b)

An OPA policy set must inspect the planned `instance_type` of every `aws_instance` and stop non-compliant changes. A new engineer believes that the policy will prevent a non-compliant plan from ever being produced.

**Which statement correctly describes where policy evaluation sits in an HCP Terraform run?**

- **A.** After pre-plan tasks and before Terraform generates the plan
- **B.** After cost estimation, when the evaluator can consume the estimated monthly change
- **C.** After apply confirmation, immediately before resource changes begin
- **D.** After successful planning, before cost estimation and apply

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What does a policy need in order to judge `instance_type`? The plan. OPA evaluates a successful plan before cost estimation. A mandatory OPA failure blocks apply until someone with Manage Policy Overrides grants an exception or a later run satisfies the policy. Sentinel policy checks follow cost estimation when it is enabled. Speculative plans on pull requests show the policy results too, which gives authors early feedback.

#### Distractor Analysis
- **Why A is incorrect**: Policies evaluate the plan (and can see configuration and state as well), so planned values are available.
- **Why B is incorrect**: Cost estimation follows the OPA stage. The OPA evaluation cannot consume cost estimation data.
- **Why C is incorrect**: The run must clear policy enforcement before proceeding to apply confirmation.
</details>

---

### Question 11: Catching drift between runs (Objective 8b)

A workspace is applied rarely, sometimes only once a month. The team wants to be alerted when anyone changes a managed security group outside Terraform, and when the `check` block that tests the service's health endpoint starts failing, even if no run is queued for weeks. They want the least operational effort.

**Which solution meets this requirement?**

- **A.** Enable health assessments on the workspace (drift detection and continuous validation) and configure notifications
- **B.** Schedule a nightly API-triggered `apply -refresh-only` run, and review its output each morning
- **C.** Add a post-plan run task that calls an external drift scanner and fails the run when drift is found
- **D.** Add a Sentinel policy that fails whenever the plan shows a difference between state and real resources

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What runs when no run is queued? Health assessments. HCP Terraform runs them on a schedule in the background. Drift detection performs a refresh-only comparison and reports resources that changed outside Terraform. Continuous validation re-evaluates `check` blocks and resource and output conditions. Results appear on the workspace's Health page and can trigger notifications, with no pipeline to maintain.

#### Distractor Analysis
- **Why B is incorrect**: It can surface drift, but it is a custom pipeline plus a daily human review, and approving it overwrites state. That is far from the least effort.
- **Why C is incorrect**: Run tasks execute only during runs, and the problem is the weeks with no runs.
- **Why D is incorrect**: Policies are also evaluated only inside runs.
</details>

---

### Question 12: No long-lived cloud keys (Objective 8b)

Security bans storing long-lived AWS access keys anywhere in HCP Terraform. Each run must receive short-lived credentials for an IAM role, and only workspaces in the project `Payments` may assume the payments role. The organization uses remote execution and runs no self-hosted infrastructure.

**Which approach meets every requirement?**

- **A.** Store access keys as sensitive environment variables in a project-scoped variable set, and rotate them daily with a Lambda function
- **B.** Read access keys from a Vault KV secret with a data source during each plan, so no key is stored in HCP Terraform variables
- **C.** Dynamic provider credentials: trust HCP Terraform's OIDC tokens on the role for subjects in project `Payments`, and enable them on the workspaces
- **D.** Agent execution mode, using agents on EC2 instances whose instance profile can assume the payments role

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Can a run prove its identity without a stored secret? Yes. With dynamic provider credentials, HCP Terraform signs a workload identity token for each plan and apply phase. Its subject identifies the organization, project, workspace, and run phase. AWS IAM trusts HCP Terraform as an OIDC provider, and the role's trust policy accepts only subjects from the `Payments` project. The workspaces set `TFC_AWS_PROVIDER_AUTH = true` and `TFC_AWS_RUN_ROLE_ARN`, and each run exchanges its token for temporary credentials. The team does not need to provision a long-lived AWS access key.

#### Distractor Analysis
- **Why A is incorrect**: Rotating keys daily still means storing long-lived keys in HCP Terraform, which the ban forbids.
- **Why B is incorrect**: Static keys in Vault KV are still long-lived keys, Vault access itself needs a credential, and a data source writes the values into state.
- **Why D is incorrect**: Instance profiles avoid stored keys, but agents are self-hosted infrastructure, which the organization doesn't run.
</details>

---

### Question 13: Plans without applies (Objective 8b)

Contractors must be able to start plans in the workspace `checkout-api-prod` to test their changes, and to see the results. They must never be able to apply a run or edit the workspace's variables.

**Which workspace role meets this requirement with the least access?**

- **A.** Read
- **B.** Plan
- **C.** Write
- **D.** Maintain

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What are the fixed workspace roles? Read (view only), Plan (Read plus queueing plans), Write (Plan plus applying runs, editing variables, and locking), and Admin (Write plus settings, team access, and deletion), plus Custom roles built from individual permissions. Plan is the smallest role that can start plans, and it cannot approve applies or change variables.

#### Distractor Analysis
- **Why A is incorrect**: Read can view runs but cannot queue plans.
- **Why C is incorrect**: Write can apply runs and edit variables, which the contractors must not do.
- **Why D is incorrect**: Maintain is a *project* role (managing workspaces within a project), not a workspace role, and it grants far more than needed.
</details>

---
