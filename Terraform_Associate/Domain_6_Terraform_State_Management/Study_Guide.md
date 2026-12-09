# Domain 6: Terraform State Management — Study Guide (004)

> **Official 004 Blueprint Focus:** Objective 6 — Terraform State Management (`6a`, `6b`, `6c`, `6d`).  
> **Tested Version:** Terraform 1.12

---

## 1. Describe the Local Backend & CLI Workspaces (`6a`)

By default, if no `backend` or `cloud` block is declared in the root configuration, Terraform uses the **`local` backend**:
- Stores the default workspace state in a plaintext JSON file named `terraform.tfstate` in the current working directory.
- Whenever `terraform apply` modifies state, it writes the previous state snapshot to `terraform.tfstate.backup`.
- **Why Local Backend Is Unsafe for Teams:** No remote access, no centralized audit trail, and high risk of developers committing `terraform.tfstate` (which contains plaintext secrets) to Git.
- The local backend **does** lock state (using the operating system's file locking), which protects against two processes on the same machine — not against teammates on other machines.
- You can declare it explicitly to change the file location:
  ```hcl
  terraform {
    backend "local" {
      path = "state/network.tfstate"
    }
  }
  ```

### 1.1 CLI Workspaces with the Local Backend
- Every directory begins with a single workspace named `default` (which uses `./terraform.tfstate`).
- Creating additional CLI workspaces stores separate state files under `./terraform.tfstate.d/<WORKSPACE_NAME>/terraform.tfstate`.
- Referenced in HCL via `${terraform.workspace}` (e.g., `count = terraform.workspace == "prod" ? 3 : 1`).

### 1.2 CLI Workspace Command Suite
```
Command                                     Operational Effect & 004 Exam Rules
──────────────────────────────────────────────────────────────────────────────────────────────────────────────────
terraform workspace list                    Lists all existing CLI workspaces in the working directory (* marks active).
terraform workspace show                    Displays the name of the currently active workspace.
terraform workspace new <NAME>              Creates a new workspace and automatically switches to it.
terraform workspace select <NAME>           Switches context to an existing workspace.
terraform workspace delete <NAME>           Deletes a workspace.
                                            RULES:
                                            1. Cannot delete the 'default' workspace!
                                            2. Cannot delete the workspace you are currently in (switch out first)!
                                            3. Workspace state must be empty, or use -force to force deletion.
```

### 1.3 CLI Workspaces vs. Separate Directories vs. HCP Workspaces
- **CLI Workspaces:** Use the **exact same code and backend** for multiple states. Ideal for ephemeral feature branches or testing slight configuration variants. **Not recommended** for completely separate environments (`dev` vs. `prod`) that require different IAM access controls, variable definitions, and distinct backend credentials.
- **Separate Directories:** Use distinct directories with separate backend configurations and variable sets. This allows separate credentials and independently controlled state storage.
- **HCP Terraform Workspaces:** Independently configured workspaces with state, optional VCS connections, environment/Terraform variables, RBAC, speculative plans, and run histories.

---

## 2. Describe State Locking (`6b`)

**State locking**, when enabled, coordinates Terraform operations on the same state. Even `plan`, which normally only reads state, can request the lock.
- **Automatic Acquisition:** Before executing an operation that could write state, Terraform automatically requests a lock from the backend. With the default lock timeout, a competing lock can produce `Error acquiring the state lock`. The diagnostic can show the **Lock ID**, **Who** holds it, and **When** it was created.
- **`-lock=false` (Dangerous):** Disables state locking for a command; never recommended in collaborative environments.
- **`-lock-timeout=<DURATION>` (e.g., `-lock-timeout=5m`):** Instructs Terraform to wait and retry acquiring the lock for the specified duration instead of failing immediately.
- **Releasing an Orphaned Lock (`terraform force-unlock <LOCK_ID>`):**
  - If a CI runner crashes or network connectivity drops mid-apply, the state lock may remain orphaned in the backend.
  - After verifying that no other Terraform process is genuinely running, an administrator clears the lock using:
    ```bash
    terraform force-unlock 8f9d2a1b-3c4e-5f6a-7b8c-9d0e1f2a3b4c
    ```

---

## 3. Configure Remote State Using the `backend` Block (`6c`)

A **remote backend** stores `terraform.tfstate` in a shared network store (Amazon S3, Azure Blob Storage, Google Cloud Storage, HashiCorp Consul, or Postgres).

```hcl
terraform {
  backend "s3" {
    bucket       = "acme-prod-terraform-state"
    key          = "network/vpc/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true # S3-native locking: a .tflock object created with S3 conditional writes (added in 1.10, GA in 1.11)
  }
}
```
- Locking on the S3 backend is **opt-in** (`use_lockfile` defaults to `false`).
- **DynamoDB-based locking (`dynamodb_table`) is deprecated since Terraform 1.11** and will be removed in a future minor version. During migration you can set both `use_lockfile` and `dynamodb_table`; Terraform then acquires both locks.

### 3.1 Crucial Rules for `backend` Blocks on the 004 Exam
1. **No Variables or Locals Inside `backend` Blocks:** A `backend` block **cannot** reference `var.*`, `local.*`, or `data.*` expressions because the backend is initialized during `terraform init` before variables or data sources are evaluated!
2. **Partial Backend Configuration:** To supply environment-specific bucket names and state keys separately from version-controlled `.tf` files, omit those arguments from the `backend` block and pass them at initialization via:
   - `terraform init -backend-config="backend.hcl"` (file), or
   - `terraform init -backend-config="key=prod/terraform.tfstate"` (CLI flag), or
   - Backend-specific environment variables (e.g., `AWS_ACCESS_KEY_ID`, `AWS_REGION`).
   - Supply credentials through the backend's credential chain or environment. Values supplied through `-backend-config` can appear in `.terraform/terraform.tfstate` (local backend configuration metadata) and saved plans.
3. **Switching or Migrating Backends:**
   - Any change to the `backend` block requires `terraform init` again. Until then, commands fail with "Backend initialization required".
   - `terraform init -migrate-state`: Copies existing state from the old backend to the new backend interactively.
   - `terraform init -reconfigure`: Disregards the saved settings of a previously initialized explicit backend. On initial setup with an existing implicit local state file, Terraform can still prompt to copy it.
4. **One backend per configuration:** a `terraform` block may contain a single `backend` block **or** a `cloud` block (for HCP Terraform), never both. Moving from the local backend or S3 to HCP Terraform means replacing the `backend` block with a `cloud` block and running `terraform init` (see Domain 8).

### 3.2 Sharing State Between Workspaces: `terraform_remote_state` Data Source
To access the root module outputs of another workspace (e.g., an Application workspace reading VPC and Subnet IDs from a separate Network workspace):

```hcl
data "terraform_remote_state" "network" {
  backend = "s3"
  config = {
    bucket = "acme-prod-terraform-state"
    key    = "network/vpc/terraform.tfstate"
    region = "us-east-1"
  }
}

resource "aws_instance" "app" {
  ami           = "ami-0a1b2c3d4e5f67890"
  instance_type = "t3.micro"
  subnet_id     = data.terraform_remote_state.network.outputs.public_subnet_ids[0]
}
```
Only the target's **root-module outputs** are readable (`.outputs.<NAME>`). If the network configuration does not declare `output "public_subnet_ids"`, the value is unavailable even though the subnets are in that state file.

> [!WARNING]
> **Security Implication of `terraform_remote_state`:**
> The `terraform_remote_state` data source downloads the **entire remote state file** of the target workspace into memory. The credentials used for that read can also retrieve sensitive values in the snapshot, even though only root outputs are exposed in HCL. In HCP Terraform, prefer **`tfe_outputs`**, which exposes **only** explicitly declared root output values without granting full state file access.

---

## 4. Manage Resource Drift and Terraform State (`6d` — Expanded in 004!)

### 4.1 Managing Configuration Drift (`-refresh-only` vs. Deprecated `terraform refresh`)
- **What drift is:** a change made to real infrastructure outside Terraform (console edits, scripts, another tool). A normal `terraform plan` refreshes first, notices the difference, and proposes changes to make reality match the configuration again.
- **Why `terraform refresh` is deprecated:** `terraform refresh` is an alias for `terraform apply -refresh-only -auto-approve`. It overwrites state without showing you what changed. With misconfigured credentials (e.g., pointing at an empty region), it could silently mark every resource as gone.
- **Modern Standard (`terraform plan -refresh-only` & `terraform apply -refresh-only`):**
  - A refresh-only plan previews changes to state and root outputs. An unsaved refresh-only apply asks for approval before persisting them unless auto-approval is enabled.
  - **Exam Note:** `-refresh-only` updates the **state file only**; it never modifies real-world cloud infrastructure. To revert real-world drift back to match your `.tf` code, run a normal `terraform plan` and `terraform apply`.

### 4.2 Declarative State Refactoring: `moved` and `removed` Blocks (004 Focus!)
HashiCorp recommends the declarative `moved` (TF 1.1+) and `removed` (TF 1.7+) blocks over the imperative `terraform state mv` and `terraform state rm` commands. The blocks are reviewed in pull requests, show up in `plan` before anything changes, and apply automatically to every workspace and every caller of a shared module. The CLI commands change one state file immediately, with no plan.

- Without a `moved` block, renaming `aws_security_group.app` to `aws_security_group.web_tier` makes Terraform plan to **destroy** the old object and **create** a new one. With the block, the plan shows the object *has moved* and proposes no replacement.
- Keep `moved` blocks in shared modules for as long as callers might still be upgrading from older versions.
- A `removed` block **destroys** the object by default. Set `lifecycle { destroy = false }` to only forget it, and delete the original `resource` block in the same change.

```hcl
# 1. Declaratively rename a resource or move it into a child module without destroying it
moved {
  from = aws_security_group.app
  to   = aws_security_group.web_tier
}

# 2. Declaratively remove a resource from Terraform state without destroying the live cloud object
#    (You also delete or comment out the original 'resource "aws_s3_bucket" "legacy" {}' block)
removed {
  from = aws_s3_bucket.legacy

  lifecycle {
    # false: remove from state only, and keep the bucket in AWS
    # true:  destroy the bucket in AWS and remove it from state
    destroy = false
  }
}
```

---

## 5. Exam-Critical Details (Verified on the Terraform CLI)

- Preview the addresses a removal would forget with `terraform state rm -dry-run 'module.tenant["blue"]'`. The quoted module instance address limits the preview to its contents, and dry-run leaves every binding intact.

### 5.1 Backend Operations (`6c`)

| Situation | Command or behavior |
|---|---|
| Non-interactive state migration in CI | `terraform init -migrate-state -force-copy`. `-force-copy` answers "yes" to the copy prompts |
| Migration with `-input=false` instead | Fails with `Can't ask approval for state migration when interactive input is disabled` |
| `-auto-approve` on `init` | Doesn't exist (`flag provided but not defined: -auto-approve`) |
| Switch backend settings without copying state | `terraform init -reconfigure`; Terraform uses any state already present at the destination |
| Backend-specific values per environment | Partial configuration: `terraform init -backend-config=prod.s3.tfbackend`, or `-backend-config="key=value"` |
| Variables, locals or data sources in `backend` or `cloud` blocks | Fails with `Variables not allowed`. For a backend, use partial configuration or backend-specific environment variables. For HCP Terraform, use the supported cloud integration environment variables |
| A `cloud` block together with a `backend` block | Fails with `Both a backend and cloud configuration are present` |
| `-backend-config` with a `cloud` block | Fails: the option "is only for state backends, and is not applicable to HCP Terraform-based configurations" |
| A `backend` block in a child module | Ignored with a warning (`Backend configuration ignored`); only the root module's backend counts |

With local state, `TF_WORKSPACE` overrides workspace selection, and an apply can create state for a previously unused name. With the HCP Terraform `cloud` integration, a workspace selected via `TF_WORKSPACE` must already exist.

### 5.2 Locking and Protecting Remote State (`6a`, `6b`, `6c`)

- The **local backend locks** through operating-system APIs, but only processes on the same machine are protected, and teammates can't reach the file. This is why teams use remote backends.
- **S3 locking is opt-in:** set `use_lockfile = true`. (`dynamodb_table` still works but is deprecated.) The `gcs` and `azurerm` backends and HCP Terraform lock automatically.
- `-lock=false` removes the only protection against concurrent writes. Use `-lock-timeout=10m` to wait for a lock instead. `terraform force-unlock <LOCK_ID>` deletes one lock record, without touching state or stopping any process, so use it only when you are sure no run is active.
- State holds secrets in plaintext, so protect the storage:
  - For S3, set `encrypt = true` (optionally with `kms_key_id`).
  - Enable bucket versioning, so you can recover earlier state.
  - Restrict access to the bucket and state key with IAM policies.

  `sensitive = true` hides values in CLI output only; it doesn't remove them from state.

### 5.3 Sharing Data Between Configurations (`6c`)

- `terraform_remote_state` exposes only the other configuration's **root module outputs**, so a child module's output must be re-exported by that root module. The reader also needs access to the whole state snapshot, secrets included.
- HashiCorp recommends publishing shared values to a separate store built for it, such as SSM Parameter Store or Consul, or using `tfe_outputs` in HCP Terraform. Avoid `terraform_remote_state` when the state contains sensitive data.

### 5.4 Drift and Refactoring Outcomes (`6d`)

| Action | Result, assuming no other changes |
|---|---|
| An object was deleted outside Terraform, and `apply -refresh-only` was approved | Creates the object again, because the configuration still declares it |
| A tag was added in the console, and `apply -refresh-only` was approved | Removes the tag again. Keep it by adding it to the configuration, or with `lifecycle { ignore_changes = [tags] }` |
| A `resource` block was deleted | Destroys the object, unless a `removed` block with `lifecycle { destroy = false }` is added or `terraform state rm` is run first |
| A block was renamed with a `moved` block in the common parent, or `terraform state mv A B` was run | With the block, the plan reports an address move without infrastructure changes. The CLI command updates the binding immediately |
| A module call was renamed with a `moved` block from `module.web` to `module.frontend` | The plan reports new addresses for the module instances and their resources. Declare the move in their common parent |
| `terraform apply -replace=ADDR` was run | Destroys and recreates the object, shown in the plan before anything changes. It replaces the deprecated `terraform taint` |
| A configuration value was changed to match reality (for example, `desired_capacity = 14`) | Nothing, which is the usual way to accept a manual change permanently |
