# Domain 7: Maintain Infrastructure with Terraform — Study Guide (004)

> **Official 004 Blueprint Focus:** Objective 7 — Maintain Infrastructure with Terraform (`7a`, `7b`, `7c`).  
> **Tested Version:** Terraform 1.12

---

## 1. Import Existing Infrastructure Into Your Terraform Workspace (`7a`)

Organizations frequently have brownfield cloud resources created manually ("ClickOps") or by legacy scripts that need to be brought under Terraform management without downtime. Terraform 1.12 supports **two ways** to import existing infrastructure:

### 1.1 Method 1: Config-Driven Declarative `import` Block (Modern 004 Standard — TF 1.5+)
The declarative `import` block is part of your `.tf` code, works with Git pull requests and HCP Terraform speculative plans, supports `for_each` for bulk imports (TF 1.7+), and can **generate the matching HCL `resource` configuration** for you:

```hcl
# Step 1: Write the top-level import block in main.tf or imports.tf
import {
  to = aws_s3_bucket.existing_logs
  id = "corp-audit-logs-prod-2026"
}
```
```bash
# Step 2: Auto-generate the HCL resource block from the live cloud object!
terraform plan -generate-config-out=generated_resources.tf

# Step 3: Review generated_resources.tf, run 'terraform plan' to verify 0 unintended changes,
#         and run 'terraform apply' to commit the imported resource into terraform.tfstate.
```
* **Rules to remember:**
  * `import` blocks are allowed only in the **root module**, but `to` can target a resource inside a child module (`to = module.storage.aws_s3_bucket.logs`).
  * `-generate-config-out` only writes configuration for import targets that do **not** already have a `resource` block. The file must not already exist. HashiCorp still labels config generation **experimental**, so always review the generated HCL (provider schema conflicts can require edits).
  * Planning reads the remote object and previews its import. Nothing is written to state until `terraform apply`, and the plan shows each object as `will be imported`.
  * After a successful apply, the `import` block can stay (it is a no-op once the object is in state) or be deleted.
* **Bulk Import with `for_each`:**
  ```hcl
  import {
    for_each = {
      "web" = "sg-01111111111111111"
      "db"  = "sg-02222222222222222"
    }
    to = aws_security_group.service[each.key]
    id = each.value
  }
  ```

### 1.2 Method 2: Imperative `terraform import` CLI Command
```bash
# Prerequisite: You MUST manually write an empty/matching 'resource "aws_s3_bucket" "existing_logs" {}' block in .tf FIRST!
terraform import aws_s3_bucket.existing_logs corp-audit-logs-prod-2026
```

| Feature | Declarative `import` block | Imperative `terraform import <ADDR> <ID>` CLI |
| :--- | :--- | :--- |
| **When State Is Modified** | During `terraform apply` (can be safely previewed in `terraform plan`!) | **Immediately** mutates state without a plan preview |
| **Generates HCL Code?** | **Yes**, via `terraform plan -generate-config-out=FILE.tf` | **No**; you must write the `resource` block manually before running `terraform import` |
| **Bulk / `for_each` Support** | **Yes** (`for_each` inside `import` block) | **No** (imports only 1 resource per CLI invocation) |
| **VCS / PR Reviewable?** | **Yes** (works in HCP Terraform VCS-driven workflows) | **No** (requires direct CLI state access) |

---

## 2. Use the CLI to Inspect and Manage State (`7b`)

Never edit `terraform.tfstate` manually in a text editor! Use the `terraform state` subcommands:

```
Command                                     Operational Effect & 004 Exam Notes
──────────────────────────────────────────────────────────────────────────────────────────────────────────────────
terraform state list                        Lists all resource and data source addresses tracked in state.
                                            (Can filter by module/resource: 'terraform state list module.vpc')
terraform state show <ADDRESS>              Displays all recorded attributes of a single resource in state
                                            (e.g., 'terraform state show "aws_instance.web[0]"').
terraform state mv <SOURCE> <DESTINATION>   Imperatively renames a resource or moves it into/out of a module in state
                                            without destroying the live cloud object (CLI equivalent of 'moved' block).
terraform state rm <ADDRESS>                Imperatively deletes a resource from state so Terraform stops managing it,
                                            WITHOUT destroying the real-world cloud resource (equivalent to 'removed' with destroy = false).
terraform state pull                        Reads the configured backend and prints the state snapshot in the current CLI state format.
terraform state push <FILE>                 Uploads a local state file to the remote backend (dangerous; checks lineage/serial).
terraform state replace-provider <A> <B>    Updates the provider source address recorded in state (e.g., migrating namespaces).
```

> [!TIP]
> **Inspecting Outputs vs. State:** `terraform state show` displays all attributes of one resource. `terraform output` reads only the root module's **output values** from state: listing them all redacts sensitive ones as `<sensitive>`, while `terraform output <NAME>`, `-raw` and `-json` print real values. `terraform show` prints the whole state (or a saved plan) in human-readable form, and `terraform show -json` gives machine-readable output.

### 2.1 Choosing the Right Inspection Command (`7b`)
| Question you need answered | Command |
| :--- | :--- |
| "Which resource addresses does this state track?" | `terraform state list` (filter: `terraform state list module.network`) |
| "What are all the attributes of this one resource?" | `terraform state show 'aws_instance.web[0]'` |
| "What does the whole state (or my saved plan) contain?" | `terraform show` / `terraform show tfplan` |
| "What scalar value does this root output have, for a script?" | `terraform output -raw <NAME>` |
| "Give me the raw state JSON from the remote backend" | `terraform state pull` |

---

## 3. Describe When and How to Use Verbose Logging (`7c`)

When troubleshooting provider crashes, authentication failures, unexpected API responses, or Terraform Core graph evaluation issues, enable verbose diagnostic logging via environment variables:

1. **`TF_LOG` (Global Log Level):**
   Sets the verbosity level for **both** Terraform Core and Provider plugins. From **most verbose** to **least verbose**:
   $$\texttt{TRACE} \longrightarrow \texttt{DEBUG} \longrightarrow \texttt{INFO} \longrightarrow \texttt{WARN} \longrightarrow \texttt{ERROR}$$
   * **`TRACE`:** The **most detailed** level. Logs can expose credentials or other sensitive data. Inspect and redact diagnostic logs before sharing them.
   * **`JSON`:** Special setting (`TF_LOG=JSON`) that outputs machine-parseable JSON log lines at the `TRACE` level.
2. **`TF_LOG_CORE` and `TF_LOG_PROVIDER` (Scoped Log Levels):**
   - `TF_LOG_CORE=TRACE`: Enables trace logs **only for Terraform Core** (graph building, HCL evaluation) without noisy provider HTTP dumps.
   - `TF_LOG_PROVIDER=TRACE`: Enables trace logs **only for Provider plugins** (cloud API calls, auth handshakes).
3. **`TF_LOG_PATH` (Persisting Logs to Disk):**
   - By default, `TF_LOG` prints to `stderr` (terminal screen).
   - To append logs to a file on disk, you **must** set both `TF_LOG` (or `TF_LOG_CORE`/`TF_LOG_PROVIDER`) **and** `TF_LOG_PATH`:
     ```bash
     export TF_LOG="TRACE"
     export TF_LOG_PATH="./terraform-debug.log"
     terraform plan
     ```
   - Setting `TF_LOG_PATH` alone selects a destination. Set a global or scoped level to enable log messages.

---

## 4. Exam-Critical Details (Verified on the Terraform CLI)

- `terraform output NAME` reads the current state's root output, independent of any saved plan on disk. To inspect another saved local state snapshot, use `terraform show archive.tfstate`. With no path, `terraform show` reads the current state.
- `TF_LOG_PATH` appends to its destination. Choose a separate path per job to keep runs apart. `-no-color` removes terminal color codes and does not enable logging.

### 4.1 Importing (`7a`)

- **Import IDs come from the provider.** Each resource type's documentation has an **Import** section with the expected ID format, and formats differ. For example, a subnet association imported through `aws_route_table_association` expects `<subnet-id>/<route-table-id>`, not the association ID.
- **The `terraform import ADDR ID` command needs an existing `resource` block.** Without one it fails with `resource address "aws_instance.bastion" does not exist in the configuration.` The command writes state immediately and shows no plan.
- **`import` blocks:**
  - Planned before anything changes; the plan shows `N to import`.
  - Many objects can be imported in one run, including VCS-driven HCP Terraform runs.
  - Support `for_each` (Terraform 1.7+) but not `count`; a splat target such as `to = aws_security_group.legacy[*]` is invalid.
  - Allowed only in the root module (`Import blocks are only allowed in the root module`). To import into a module, set `to = module.storage.aws_s3_bucket.logs`.
- **After the import,** the `import` block can stay in the configuration. Importing into an address that is already managed does nothing, and HashiCorp recommends keeping the block as a record of where the resource came from.
- **`terraform plan -generate-config-out=generated.tf`** (still labelled experimental):
  - Writes configuration for import targets that have no `resource` block.
  - Writes only to a **new** file; an existing one gives `Target generated file already exists`.
  - Can't generate configuration for `for_each` targets.
  - Plans the import but doesn't change state until you apply.

  Review and edit the generated configuration until the plan shows `1 to import, 0 to add, 0 to change, 0 to destroy`.

```hcl
variable "legacy_sgs" {
  type = map(string)
  default = {
    web = "sg-0111111111111111a"
    db  = "sg-0222222222222222b"
  }
}

resource "aws_security_group" "legacy" {
  for_each = var.legacy_sgs

  # name and description must match each existing group exactly:
  # changing either one forces AWS to replace a security group.
  name        = "legacy-${each.key}"
  description = "Legacy ${each.key} security group"
}

import {
  for_each = var.legacy_sgs
  to       = aws_security_group.legacy[each.key]
  id       = each.value
}
```

### 4.2 Inspecting State (`7b`)

| Question | Command |
|---|---|
| Which address manages the cloud object `i-0abc1234def567890`? | `terraform state list -id=i-0abc1234def567890` |
| Every resource in a module, including nested modules | `terraform state list module.network` |
| Every attribute of one instance | `terraform state show 'aws_instance.web["blue"]'` (quote the address in the shell) |
| The whole state, in human-readable form | `terraform show` |
| Documented, stable JSON for tools | `terraform show -json`, or `terraform show -json tfplan` for a saved plan |
| A raw backup before editing state | `terraform state pull > before.tfstate` |
| Root output values | `terraform output` (shows `<sensitive>`), `terraform output -raw NAME` and `terraform output -json` (both print the real value) |

`terraform state show` needs exactly one instance address. `terraform state pull` takes no address. `terraform state list` has no `-json` option.

### 4.3 Logging (`7c`)

- Logs go to **standard error**. `TF_LOG=DEBUG terraform plan > plan.txt` leaves `plan.txt` free of log lines; add `2> debug.log`, or set `TF_LOG_PATH` to write the logs only to that file.
- Levels from most to least verbose: `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR`. `TF_LOG=JSON` logs at TRACE level as JSON lines.
- `TF_LOG_CORE` limits logging to Terraform Core, and `TF_LOG_PROVIDER` limits it to provider plugins. Use them when maintainers ask for logs from only one side.
