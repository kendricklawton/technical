# Domain 8: HCP Terraform — Study Guide (004)

> **Official 004 Blueprint Focus:** Objective 8 — HCP Terraform (`8a`, `8b`, `8c`, `8d`).  
> **Tested Version:** Terraform 1.12 (Includes the **new 004 objective `8c`: organizing workspaces and projects** — projects, project-scoped variable sets and run triggers)

---

## 1. Use HCP Terraform to Create Infrastructure (`8a`) & Configure Integration (`8d`)

**HCP Terraform** (formerly *Terraform Cloud*) is HashiCorp's managed cloud platform that runs Terraform in secure, disposable remote execution environments, manages encrypted state with automatic locking, and enforces enterprise governance.

### 1.1 Connecting Terraform CLI to HCP Terraform (`cloud` Block & `terraform login`)
1. **Authenticate via CLI:** Run `terraform login` to generate an API user token and store it locally in `~/.terraform.d/credentials.tfrc.json` (in CI/CD, set the `TF_TOKEN_app_terraform_io` environment variable instead).
2. **Configure the `cloud` Block in HCL:**
   ```hcl
   terraform {
     cloud {
       organization = "acme-enterprise" # Can instead come from the TF_CLOUD_ORGANIZATION environment variable

       workspaces {
         # Use EITHER 'name' (one workspace) OR 'tags' (every workspace with matching tags), never both.
         # 'project' is optional with either: it scopes the workspaces to one project.
         name    = "payments-prod-us-east"
         project = "Payments Platform"
       }
     }
   }
   ```
3. **Initialize & Migrate:** Run `terraform init`. If the directory previously used local state or another backend, `init` offers to **migrate the existing state** into the HCP Terraform workspace. After a successful migration, delete the old local `terraform.tfstate` so nobody uses it by mistake.
4. **Run as usual:** `terraform plan` starts a **speculative plan** in HCP Terraform, and `terraform apply` starts a normal run. The output streams back to your terminal, and Ctrl-C stops streaming a remote plan. For an apply, it cancels a pending apply but only stops streaming once the remote apply has started.

### 1.1.1 What Changes When Runs Execute Remotely (`8a`, `8d`)
- **Variables come from the workspace.** Workspace variables and variable sets supply values for remote runs, and **environment variables are taken only from the workspace**, not from your laptop's shell (except `TF_VAR_` values in the CLI workflow — see the precedence list in 2.2).
- **The Terraform version is a workspace setting.** Remote runs use the version chosen in the workspace's settings, independently of the CLI that submitted the run. To upgrade, change that setting (review the plan for state upgrades), and keep `required_version` constraints compatible.
- **One run at a time per workspace.** Each workspace processes its run queue in order and locks itself during a run. Plan-only runs and the planning phase of saved-plan runs can proceed outside this queue.
- **`terraform import` (CLI) never runs remotely.** It executes locally against the workspace's state, so workspace environment variables (such as provider credentials) are not available. HashiCorp recommends `import` blocks instead, because they run in a normal remote plan/apply.
- Saved plans (`terraform plan -out`) are supported with HCP Terraform from Terraform CLI v1.6.
- **Run stages:** An ordinary apply run proceeds through plan, any enabled governance stages, approval if required, and apply. The OPA stage precedes cost estimation; the Sentinel policy check follows cost estimation. Each remote run uses a configuration version and the variable values associated with that run. The workspace keeps its own state and run history.

### 1.2 The Three HCP Terraform Workflow Types (`8a`, `8d`)
- **VCS-Driven Workflow:** Linked directly to GitHub, GitLab, Bitbucket, or Azure DevOps.
  - With automatic speculative plans enabled, opening a pull request that meets the workspace trigger conditions starts a **Speculative Plan** (evaluates diff, cost estimation, and Sentinel/OPA checks without allowing `apply`).
  - Merging to the tracked branch queues a normal run. Its apply waits for someone with permission to **Confirm & Apply**, unless the workspace has **Auto-apply** enabled.
- **CLI-Driven Workflow:** Engineers run `terraform plan` and `terraform apply` from their terminal (using the `cloud` block). The terminal streams real-time console output, while the actual plan/apply executes remotely inside HCP Terraform's runners.
- **API-Driven Workflow:** External CI/CD orchestrators upload configuration `.tar.gz` archives and trigger runs programmatically via the HCP Terraform REST API.

### 1.3 Execution Modes (`8d`)
Each HCP Terraform workspace can be configured with one of three execution modes:
1. **Remote Execution (Default):** Plans and applies run on HashiCorp-managed cloud infrastructure.
2. **Agent Execution (HCP Terraform Agents):** Plans and applies run on lightweight `tfc-agent` containers deployed inside your private VPC or on-premises data center (pull-based over outbound HTTPS `443`—no inbound firewall holes required!).
3. **Local Execution:** HCP Terraform is used **solely for remote state storage and locking**; `plan` and `apply` execute on the local machine running the CLI (policy checks, cost estimation, and run tasks do not run in Local mode).

### 1.4 HCP Terraform vs. Terraform Enterprise (`8a`, `8b`)
| Architectural Dimension | HCP Terraform (Hosted SaaS) | Terraform Enterprise (Self-Hosted Private Instance) |
| :--- | :--- | :--- |
| **Deployment Model** | Fully managed SaaS hosted by HashiCorp | Customer-hosted (runs on private AWS/Azure/GCP VPCs, VMware, or bare metal) |
| **Maintenance & Upgrades** | Automatic, zero-touch maintenance by HashiCorp | Managed and upgraded by customer sysadmins |
| **Network Isolation** | Public internet; connects to private networks via **HCP Terraform Agents** | Runs natively inside private corporate network; supports **fully air-gapped / offline** operations |
| **Features** | Sentinel, OPA, private registry, variable sets, projects, SSO, audit trails | The same core platform features, deployed and operated by the customer, typically for data-residency, compliance or air-gap requirements |
| **Feature availability** | New features ship to HCP Terraform first; some (for example, self-hosted agents and larger policy limits) depend on the paid edition | Features arrive with Terraform Enterprise releases, after HCP Terraform |

---

## 2. Organize and Use HCP Terraform Workspaces and Projects (`8c` — NEW IN 004!)

```mermaid
flowchart TD
    Org["HCP Terraform Organization<br/>(Teams, Private Registry, Policy Sets, Variable Sets)"]
    
    Org --> P1["Project: Core Networking<br/>(Project-Level RBAC & Scoped Variable Sets)"]
    Org --> P2["Project: E-Commerce Checkout<br/>(Project-Level RBAC & Scoped Variable Sets)"]

    P1 --> W1["Workspace: net-vpc-prod"]
    P1 --> W2["Workspace: net-vpc-stage"]
    P2 --> W3["Workspace: checkout-api-prod"]
    P2 --> W4["Workspace: checkout-api-stage"]

    W1 -.->|"Run Trigger"| W3
```

### 2.1 Projects (Workspace Organization & RBAC Boundaries)
- **What Projects Are:** Logical containers inside an HCP Terraform **Organization** used to group related **Workspaces** by business unit, application team, or environment (every Organization starts with a `Default Project`).
- **Why Projects Matter on the 004 Exam:**
  1. **Project-Level RBAC (Permissions):** Administrators grant a team a project role — **Read, Write, Maintain, Admin**, or a **Custom** set — that applies to **every workspace in the project**, including workspaces created later. Teams get access without organization-wide permissions and without configuring permissions workspace by workspace. (Workspace-level roles are Read, Plan, Write, Admin and Custom.)
  2. **Project-Scoped Variable Sets:** Credentials and variables can be attached directly to a **Project**, automatically propagating to every workspace currently in (or later added to) that Project.
  3. **Project-scoped policy sets** and the ability to move a workspace between projects (which changes who can access it) round out the model.
- **Workspace naming and tags:** workspace names must be unique within the organization. Tags (key-value) group workspaces across projects, and the `cloud` block's `workspaces { tags = ["billing"] }` selects workspaces by tag.

### 2.2 Variable Sets & Precedence in HCP Terraform (`8c`)
Instead of duplicating cloud credentials or shared variables across 50 workspaces, administrators create **variable sets** owned by an organization or a project. Organization-owned sets can apply to:
- **Global (All Workspaces in the Organization)**
- **Specific Projects**
- **Specific Workspaces**

**HCP Terraform Variable Precedence (highest wins):**
1. **Priority variable sets** — a set marked *priority* overrides every other source with the same key (global first, then organization-owned project and workspace sets, then project-owned project and workspace sets). Use priority sets to enforce values that workspace users must not override.
2. Command-line `-var` / `-var-file` values (CLI-driven workflow)
3. Local `TF_VAR_` environment variables (CLI-driven workflow)
4. **Workspace-specific variables**
5. Project-owned sets: workspace scope, then project scope
6. Organization-owned sets: workspace scope, then project scope
7. Global variable sets
8. `*.auto.tfvars` files in the configuration
9. `terraform.tfvars` file in the configuration

When two non-priority variable sets with the **same scope and ownership level** define the same key, HCP Terraform uses the set whose **name sorts first lexically** (for example, `A_Variable_Set` beats `B_Variable_Set`), regardless of which was edited most recently.

- Each variable is either a **Terraform variable** (fills a `variable` block) or an **environment variable** (e.g., `AWS_REGION`, provider credentials). Either kind can be marked **Sensitive**, which makes it write-only in the UI and API.

### 2.3 Cross-Workspace Orchestration: Run Triggers & `tfe_outputs` (`8c`)
- **Run Triggers:** Connect an upstream **Source Workspace** (e.g., `net-vpc-prod`) to a downstream **Target Workspace** (e.g., `checkout-api-prod`). Whenever an `apply` succeeds in `net-vpc-prod`, HCP Terraform automatically queues a new run in `checkout-api-prod`. You configure run triggers on the **downstream** workspace, which can have several source workspaces. Runs queued by a run trigger are not auto-applied by the workspace's normal auto-apply setting; someone confirms them unless the separate auto-apply-for-run-triggers option is enabled.
- **Sharing State Outputs Across Workspaces:** Prefer the `tfe_outputs` data source (which exposes **only** the upstream workspace's root outputs) over `terraform_remote_state` (which requires granting access to the entire upstream state file including sensitive resource attributes).

---

## 3. Collaboration, Security & Governance Features (`8b`)

| HCP Terraform Feature | Purpose & 004 Exam Key Points |
| :--- | :--- |
| **Dynamic Provider Credentials** | Uses **OIDC Workload Identity Federation** to mint ephemeral, single-run tokens for AWS, Azure, GCP, and Vault—eliminating long-lived static IAM keys in workspaces |
| **Sentinel & OPA Policy-as-Code** | Policy sets (applied globally, to projects, or to workspaces) are evaluated **after `plan` and before `apply`**. **Sentinel** levels: *Advisory* (warn only), *Soft mandatory* (fails the run, but a user with Manage Policy Overrides permission can override), *Hard mandatory* (fails the run; cannot be overridden unless the policy set itself is configured to allow overrides). **OPA (Rego)** levels: *advisory* and *mandatory* (mandatory failures can be overridden by users with Manage Policy Overrides) |
| **Teams & Permissions** | Users belong to **teams**; teams receive organization-level permissions, project roles and workspace roles. The **owners** team has full control of the organization and cannot be removed |
| **Explorer** | Organization-wide views (and saved queries) of workspaces, modules, providers and Terraform versions — e.g., "which workspaces still use an old module version or have drifted?" |
| **Change Requests** | Action items that administrators attach to workspaces (often straight from an Explorer query) to tell the owning team that something must be fixed, such as a deprecated module version; the team archives the request when done |
| **Run Tasks** | Third-party webhook integrations (e.g., Snyk, Prisma Cloud, ServiceNow, Infracost) invoked at `Pre-plan`, `Post-plan`, `Pre-apply`, or `Post-apply` stages |
| **Private Registry** | Internal organization catalog for sharing private modules and custom providers (supports no-code module provisioning) |
| **Cost Estimation** | Uses the plan to estimate monthly cost changes for supported AWS, Azure, and GCP resources before `apply` |
| **Health Assessments (Drift Detection & Continuous Validation)** | Automatically runs background **Drift Detection** (`-refresh-only` checks) and **Continuous Validation** (`check` blocks and `precondition`/`postcondition` assertions) on a schedule, alerting teams when live infrastructure drifts or fails health checks between runs |

---

## 4. Exam-Critical Details (Verified Against the HCP Terraform Docs)

### 4.1 Connecting the CLI (`8a`, `8d`)

```hcl
terraform {
  cloud {
    hostname     = "app.terraform.io" # use your Terraform Enterprise hostname instead, if you have one
    organization = "acme"

    workspaces {
      project = "Payments"  # new workspaces are created in this project
      tags    = ["billing"] # links to every workspace that has all these tags
    }
  }
}
```

- `workspaces` takes either one `name` or a set of `tags`, never both, plus an optional `project`.
  - With `tags`, `terraform workspace new billing-qa` creates an HCP Terraform workspace in `Payments` with the `billing` tag, and `terraform workspace list` shows only matching workspaces.
  - With `name`, you can't create or switch workspaces from the CLI.
- **Environment variables** can fill in an empty `cloud {}` block:
  - `TF_CLOUD_ORGANIZATION`
  - `TF_CLOUD_HOSTNAME`
  - `TF_CLOUD_PROJECT`
  - `TF_WORKSPACE`. HCP Terraform does **not** create a workspace from `TF_WORKSPACE`, so it must already exist.

  Values written in the block take precedence over these variables. The `cloud` block can't reference variables (`Variables not allowed`), and `init` rejects `-backend-config` with it.
- **Credentials:**
  - Interactive use: `terraform login` (for `app.terraform.io`), or `terraform login tfe.acme.internal` for Terraform Enterprise. Either one saves the token in `credentials.tfrc.json`.
  - CI: set `TF_TOKEN_app_terraform_io` (the hostname with periods replaced by underscores), or add a `credentials "app.terraform.io"` block to the CLI configuration file.
  - The same token lets `init` download modules from the private registry. `TF_VAR_` variables and `-backend-config` have nothing to do with these credentials.
- **Uploads:** CLI-driven runs upload the whole configuration directory. Exclude large or unneeded paths with a `.terraformignore` file in that directory; `.gitignore` isn't used for this.
- **VCS-connected workspaces:**
  - `terraform plan` from the CLI runs a *speculative* plan of your local files with the workspace's variables. `terraform apply` from the CLI is rejected.
  - Pull requests against the tracked branch get speculative plans, reported as status checks; these can never be applied.
  - A merge to the tracked branch starts a normal run, which applies automatically only if **Auto-apply** is enabled.
- **One run at a time:** normal runs queue in a workspace and use its updated state. Plan-only runs and planning for saved plans can proceed independently.
- **HCP Terraform as code:** the `tfe` provider manages workspaces, variables, variable sets, projects and team access through reviewed pull requests. Its resources include `tfe_workspace`, `tfe_variable`, `tfe_variable_set`, `tfe_project` and `tfe_team_access`.

### 4.2 Projects, Roles and Variables (`8b`, `8c`)

- **Projects:** every workspace belongs to **exactly one** project. New workspaces go to the organization's **Default Project**, which can be renamed but not deleted. Workspaces can be moved to another project later.
- **Structure:** HashiCorp recommends small workspaces, one per component and environment, owned by one team. Group them into projects, and connect them with `tfe_outputs` or run triggers. The same repository can feed several workspaces, each tracking its selected branch or working directory, with its own variables.
- **Workspace roles:**

  | Role | Read runs, variables, state | Queue plans | Apply runs, edit variables and state, lock | Settings, team access, delete |
  |---|---|---|---|---|
  | Read | ✅ | ❌ | ❌ | ❌ |
  | Plan | ✅ | ✅ | ❌ | ❌ |
  | Write | ✅ | ✅ | ✅ | ❌ |
  | Admin | ✅ | ✅ | ✅ | ✅ |

- **Sensitive variables** are write-only: nobody, including administrators, can view them in the UI or read them through the API. If the configuration assigns one to a normal resource argument, the value is still stored in that workspace's state.
- **Variable precedence:** see section 2.2. A workspace variable beats a project-scoped variable set unless that set is a *priority* set.

### 4.3 Governance Rules to Remember (`8b`)

| Feature | Rule |
|---|---|
| Sentinel enforcement levels | **Advisory** only warns. **Soft mandatory** stops the run, but users with the Manage Policy Overrides permission can override it, and the owners team always can. **Hard mandatory** stops the run with no override, *unless* the policy set enables "This policy set can be overridden in the event of mandatory failures", which takes precedence over each policy's level |
| OPA enforcement levels | **Advisory**, or **mandatory**, which users with the Manage Policy Overrides permission can override |
| Policy set scope | Global, specific projects (including future workspaces in them), specific workspaces, or workspaces with given tags |
| Order of a run | Plan → OPA evaluation (if enabled) → cost estimation (if enabled) → Sentinel policy check (if enabled) → approval and apply. Run tasks can hook in at pre-plan, post-plan, pre-apply and post-apply |
| Run task enforcement | Advisory never blocks. Mandatory stops the run when the task fails, errors or times out. Only post-plan and later stages can analyze the plan |
| Cost-based policies | Sentinel **policy checks** run after cost estimation. If a cost estimate exists, `tfrun.cost_estimate` exposes `prior_monthly_cost`, `proposed_monthly_cost` and `delta_monthly_cost` as decimal strings. Sentinel and OPA **policy evaluations** run before cost estimation |
| Policies never edit plans | They only pass or fail. Fixing a failure means changing the configuration, or an authorized override |
