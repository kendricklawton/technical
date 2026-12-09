# HashiCorp Certified: Terraform Associate (004) — Master Cheat Sheet

> [!IMPORTANT]
> **Exam Profile (004):** 1 hour · online proctored · English · multiple-choice, multiple-answer and true/false questions · tests **Terraform 1.12** · Community Edition and HCP Terraform. HashiCorp lists four **new topics** versus 003: **4f** `depends_on` and `create_before_destroy` lifecycle rules, **4g** custom conditions (`validation`, `precondition`, `postcondition`, `check`), **4h** ephemeral values and write-only arguments (within "managing sensitive data, including Vault"), and **8c** organizing HCP Terraform workspaces and projects. Newer language features that the 1.12 docs treat as the standard way of working — `import`/`moved`/`removed` blocks and S3-native state locking — appear under objectives 6 and 7.

---

## 1. What's New in 004 — High-Yield Quick Reference

### 1.1 Custom Conditions Comparison (`4g`)

| Validation Construct | Where Defined | When Evaluated | Failure Behavior | Primary Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **`validation` block** | Inside `variable` block (may reference other variables/objects since TF 1.9) | During plan, or apply if required values are still unknown | **Hard Error** (halts execution) | Validating caller input syntax/ranges (e.g., AMI prefix `ami-`, CIDR format) |
| **`precondition` block** | In the `lifecycle` block of a `resource`/`data` block, or **directly** inside an `output` block | **Before** evaluating/creating the target object | **Hard Error** (halts plan/apply) | Verifying assumptions before provisioning (e.g., fetched AMI architecture is `x86_64`) |
| **`postcondition` block** | In the `lifecycle` block of a `resource`/`data` block only (uses `self.*`) | **After** reading/provisioning the target object | **Hard Error** (dependent resources do not proceed) | Guaranteeing provisioned resource attributes (e.g., `self.encrypted == true`) |
| **`check` block** | Standalone top-level block (can contain scoped `data` source) | At the end of `plan` and `apply` | **Warning ONLY** (does **NOT** halt execution!) | Continuous health/infrastructure assertions (e.g., verifying HTTP `200` status code) |

### 1.2 Sensitive vs. Ephemeral vs. Write-Only Arguments (`4h`)

```text
Mechanism                     Shown in CLI output?                 Saved in plan file?   Saved in state?
──────────────────────────────────────────────────────────────────────────────────────────────────────────────────
sensitive = true              Redacted, BUT `terraform output      Can be persisted      Yes, if stored in an output/attribute
                              <name>`, -raw and -json reveal it
ephemeral = true (variable)   Also set sensitive for redaction                        NO                    NO
Ephemeral resource            Depends on attribute sensitivity                        NO                    NO (re-read every run)
Write-only argument (*_wo)    Not displayed                        NO (null)             NO (null); version field, if used, is stored
```

```hcl
# 1. Ephemeral Resource (TF 1.10+): read during plan/apply, NEVER stored in plan or state
ephemeral "aws_secretsmanager_secret_version" "db_pass" {
  secret_id = "prod/rds/master-password"
}

# 2. Write-Only Argument (TF 1.11+): accepts ephemeral values; stored as null in plan and state
resource "aws_db_instance" "prod" {
  identifier          = "prod-postgres"
  engine              = "postgres"
  instance_class      = "db.t3.medium"
  allocated_storage   = 50
  username            = "dbadmin"
  password_wo         = ephemeral.aws_secretsmanager_secret_version.db_pass.secret_string
  password_wo_version = 1 # Stored in state; change it (1 -> 2) so the provider applies the current password_wo value
  skip_final_snapshot = true
}
```
- **Ephemeral contexts** (the only places ephemeral values may go): ephemeral variables/outputs/locals, ephemeral resources, `provider` blocks, `provisioner`/`connection` blocks, write-only arguments.
- **Ephemeral outputs work only in child modules** — a root-module output with `ephemeral = true` is an error.
- Ephemeral input variables are not stored in saved plans, so pass them again to `terraform apply tfplan`.
- `sensitive()` / `nonsensitive()` add or remove the sensitive mark. A root output that exposes a sensitive value must set `sensitive = true`.
- Vault: a `data` source read of a secret lands in state; an `ephemeral "vault_kv_secret_v2"` read does not.

### 1.3 Declarative State Refactoring & Import Blocks (`6d`, `7a`)

```hcl
# 1. moved (TF 1.1+): rename/move an object in state without destroying it (declarative 'terraform state mv')
moved {
  from = aws_instance.web
  to   = module.compute.aws_instance.web
}

# 2. removed (TF 1.7+): stop managing an object (declarative 'terraform state rm').
#    Delete the resource block too. Without destroy = false, Terraform DESTROYS the object.
removed {
  from = aws_s3_bucket.legacy_audit_logs

  lifecycle {
    destroy = false # false = forget it in state only; the real bucket stays
  }
}

# 3. import (TF 1.5+; for_each in import blocks TF 1.7+): root module only; nothing changes until apply
# Run: terraform plan -generate-config-out=generated_resources.tf   (file must not exist yet; feature still labelled experimental)
import {
  to = aws_vpc.imported_main
  id = "vpc-0a1b2c3d4e5f67890"
}
```

---

## 2. Variable Definition Precedence Hierarchy (`4c`)

When the same variable is set across multiple sources, Terraform resolves the value from **LOWEST** to **HIGHEST** priority:

```text
Priority   Variable Source                                             Example / Note
─────────────────────────────────────────────────────────────────────────────────────────────────────────────
1 (Lowest) Environment Variables                                       export TF_VAR_instance_type="t3.micro"
2          The terraform.tfvars file                                   terraform.tfvars (if present)
3          The terraform.tfvars.json file                              terraform.tfvars.json (if present)
4          Any *.auto.tfvars or *.auto.tfvars.json                     Processed in lexical (alphabetical) order
5 (Highest) Command-line flags (-var and -var-file)                    In the order given; the last one wins
```
- `default` applies only when nothing above sets a value. No default and no value → interactive prompt, or an error with `-input=false`.
- Child-module variables are set **only** by the `module` block's arguments.
- HCP Terraform has its own, longer precedence order (see section 8).

---

## 3. Core Terraform Workflow & CLI Reference (`3a` – `3g`, `7b`, `7c`)

| Command | Key Flags | Operational Effect on 004 Exam |
| :--- | :--- | :--- |
| `terraform init` | `-upgrade` | Upgrades all providers and modules to the newest version allowed by constraints, updating `.terraform.lock.hcl` |
| `terraform init` | `-migrate-state` | Copies existing state to a newly configured backend |
| `terraform init` | `-reconfigure` | Ignores the previously initialized backend settings. First-time backend setup can still offer to copy implicit local state |
| `terraform init` | `-backend=false` | Installs providers/modules but skips backend setup (handy for CI jobs that only `validate`) |
| `terraform validate` | `-json` | Offline check of HCL syntax, attribute names, and types (first install referenced modules and external providers; does not query cloud APIs) |
| `terraform fmt` | `-check`, `-diff`, `-recursive` | Rewrites `.tf`/`.tfvars` files to canonical style (current directory only unless `-recursive`); `-check` changes nothing and exits **3** if any file needs formatting |
| `terraform plan` | `-out=tfplan` | Saves the plan so `terraform apply tfplan` executes exactly that plan with no prompt (fails as "stale" if state changed since) |
| `terraform plan` | `-refresh-only` | Shows drift between real infrastructure and state; `apply -refresh-only` updates **state only**, never infrastructure |
| `terraform plan` / `apply` | `-target=ADDR` | Limits the run to that object and its dependencies — for exceptional recovery only (Terraform warns every time) |
| `terraform apply` | `-auto-approve` | Bypasses interactive `yes` confirmation prompt |
| `terraform apply` | `-replace=ADDR` | Forces destruction and recreation of a specific degraded resource during apply (replaces deprecated `terraform taint`) |
| `terraform destroy` | `-auto-approve` | Destroys all managed resources in reverse dependency order (alias for `terraform apply -destroy`) |
| `terraform state` | `list`, `show`, `mv`, `rm`, `pull` | Inspects or mutates state via CLI; `pull` prints raw state JSON to stdout |
| `terraform output` | `-raw NAME`, `-json` | Reads root-module outputs from state; the full listing redacts sensitive outputs, but a named query, `-raw` and `-json` print them |
| `terraform import` | `ADDR ID` | Legacy one-at-a-time import that writes state immediately (resource block must already exist); prefer `import` blocks |
| `terraform force-unlock` | `LOCK_ID` | Removes a stuck state lock left by a crashed run (only when no other run is active) |
| `terraform login` | `[hostname]` | Gets an API token for HCP Terraform (default `app.terraform.io`) and saves it in `credentials.tfrc.json` |
| `terraform console` | *(Interactive)* | Opens an interactive REPL to test expressions/functions against the current state |
| `terraform graph` | *(Pipe to dot)* | Generates visual execution graph in DOT format (`terraform graph \| dot -Tpng > graph.png`) |
| `terraform show` | `-json` [tfplan] | Displays human-readable state or binary plan; `-json` prints machine-readable structure |
| `terraform providers` | `lock -platform=linux_amd64 -platform=darwin_arm64` | Prints provider tree; `lock` pre-fetches multi-platform checksums into `.terraform.lock.hcl` |
| `terraform workspace` | `list`, `new`, `select`, `show`, `delete` | Manages CLI workspaces (`delete` cannot delete `default` or current active workspace) |

### Verbose Logging (`7c`)
- `TF_LOG`: Sets verbosity (`TRACE` [most detailed], `DEBUG`, `INFO`, `WARN`, `ERROR`); `TF_LOG=JSON` emits TRACE-level logs as JSON.
- `TF_LOG_CORE` / `TF_LOG_PROVIDER`: Isolates logs to Terraform Core or Provider plugins specifically.
- `TF_LOG_PATH`: Appends logs to a file. Logging still needs `TF_LOG` (or `TF_LOG_CORE`/`TF_LOG_PROVIDER`). `TF_LOG_PATH` alone writes nothing.
- Logs go to **stderr** by default.

---

## 4. Provider Versioning & Lock Files (`2a` – `2c`)

- **`= 1.2.0`:** Exact version match only. `!= 1.2.0` excludes one version; `>= 1.0, < 2.0` is a range (comma = AND).
- **`~> 1.2.0` (Pessimistic Patch):** Allows `>= 1.2.0` and `< 1.3.0`.
- **`~> 1.2` (Pessimistic Minor):** Allows `>= 1.2.0` and `< 2.0.0`.
- **`required_version`** constrains the Terraform CLI itself. **`required_providers`** sets each provider's `source` and `version`; an undeclared provider is assumed to be `hashicorp/<name>`.
- **`.terraform.lock.hcl`:** Locks **provider** versions and checksums (`h1:` and `zh:`), but **not module versions**. **Always commit `.terraform.lock.hcl` to Git!** A plain `init` keeps the locked version; `init -upgrade` moves to the newest allowed version.
- **Multi-Platform Checksums:** A signed checksum list from the origin registry can cover packages for multiple platforms. When providers come from a mirror, run `terraform providers lock -platform=linux_amd64 -platform=darwin_arm64 -platform=windows_amd64` so other platforms can verify the packages.

---

## 5. Backends & State Locking (`6a` – `6c`)

- **Local Backend:** By default, the default workspace uses `terraform.tfstate`; its previous snapshot is `terraform.tfstate.backup`. Named workspaces use separate files.
- **Amazon S3 Backend:** Locking is opt-in via `use_lockfile = true`, which creates a `.tflock` object using S3 conditional writes (added in 1.10, GA in 1.11). DynamoDB locking (`dynamodb_table`) has been **deprecated since 1.11**; both may be set together while migrating.
- **Backend blocks can't use variables, locals or data sources.** Supply environment-specific values at init time with `-backend-config=FILE` or `-backend-config="key=value"` (partial configuration). Any backend change requires `terraform init` again (`-migrate-state` to copy state, `-reconfigure` to use the destination without copying state).
- **AzureRM / GCS / HCP Terraform:** Support state locking natively out of the box.
- **`terraform force-unlock <LOCK_ID>`:** Manually unlocks state if a previous CI/CD runner or terminal session crashed mid-operation.
- **`terraform_remote_state`:** Reads root outputs from another workspace's remote state file (downloads full state file; prefer `tfe_outputs` in HCP Terraform).

---

## 6. High-Yield Built-in Functions & Expressions (`4e`)

```text
Function / Operator           Operational Effect on Exam
──────────────────────────────────────────────────────────────────────────────────────────────────────────────────
lookup(map, key, default)     Returns map[key], or fallback default if key does not exist (prevents crashes).
element(list, index)          Returns element at index; indexes past the end wrap around (modulo length),
                              negative indexes count from the end; an empty list causes an error.
merge(base, overrides)        Combines maps; later maps override keys from earlier maps.
concat(first, second)         Joins sequences in order; nested elements keep their original structure.
flatten(list_of_lists)        Flattens directly nested lists recursively; leaves objects and maps intact.
distinct(list)                Removes duplicates while preserving original element order.
slice(list, start, end)       Extracts sublist from start (inclusive) to end (exclusive).
zipmap(keys, values)          Constructs a map from a list of string keys and list of values.
toset(list)                   Converts list to set (eliminates duplicates; required for for_each on lists).
file(path)                    Reads an existing UTF-8 text file without evaluating template expressions.
templatefile(path, vars)      Reads file and renders ${...} variables using the passed map.
jsonencode(x) / jsondecode(s)   Encodes HCL to JSON string / decodes JSON string to HCL structure.
can(expression)               Tests for dynamic evaluation errors; undeclared references still fail validation.
try(expr1, expr2, fallback)   Returns the first expression without a dynamic evaluation error.
cidrsubnet(pfx, newbits, num) Calculates a child subnet CIDR address.
User-Defined Functions        NOT supported. Only built-in functions plus provider-defined functions (TF 1.8+),
                              for example provider::aws::arn_parse(var.role_arn).
```

---

## 7. Provisioners and `terraform_data` (Optional Operations Reference)

- **Types:**
  - `local-exec`: Runs shell command on machine running Terraform.
  - `remote-exec`: Runs command on newly provisioned instance over SSH/WinRM (requires `connection` block).
  - `file`: Copies files/directories from Terraform host to remote machine.
- **Execution Timing:**
  - Creation-time (default): Runs after resource creation. With default failure handling, failure marks the resource **tainted** in state.
  - Destroy-time (`when = destroy`): Runs *before* resource is destroyed. With default failure handling, an error halts deletion and Terraform retries on the next apply.
- **`on_failure`:** `fail` (default, halts run) vs. `continue` (logs error and continues).
- **Measure of Last Resort:** Terraform cannot plan or track the changes made inside a provisioner script. Prefer `user_data` / cloud-init or Packer images.
- **`terraform_data`:** Built-in resource (TF 1.4+) that replaces `null_resource`, stores arbitrary values, and is replaced when `triggers_replace` changes.

---

## 8. HCP Terraform Hierarchy & Governance (`8a` – `8d`)

```text
Organization (Top-Level Tenant: Teams, Private Registry, Policy Sets, Variable Sets)
 └── Project (Logical Grouping & RBAC Boundary: e.g., "Payments-Prod", "Core-Networking")
      └── Workspace (Isolated State, Run Queue, Variables, VCS Repo Mapping, Run Triggers)
```

* **Connecting the CLI:** Authenticate with `terraform login`. In the root module, configure a `cloud` block with `organization` and a nested `workspaces` block selecting a workspace by `name` or `tags`. Use `project` to narrow the selection. Run `terraform init` to connect and migrate existing state when prompted. A CLI-driven remote `terraform plan` streams the speculative plan back to the terminal.
* **Execution modes:** *Remote* (default; runs on HashiCorp-managed workers), *Agent* (runs on your self-hosted agents, outbound-only connection), *Local* (HCP Terraform only stores state; no remote policy checks or cost estimates). The workspace setting chooses the Terraform version for remote runs.
* **Workflows:** VCS-driven (PR = speculative plan; merge = run that needs confirmation unless auto-apply), CLI-driven, API-driven.
* **Project roles:** Read, Write, Maintain, Admin, Custom. **Workspace roles:** Read, Plan, Write, Admin, Custom.
* **Variable sets:** Apply Terraform and environment variables to selected workspaces, a project, or the organization. For CLI-driven remote runs, priority sets outrank CLI `-var`/`-var-file`, then local `TF_VAR_`, workspace variables, ordinary variable sets, `*.auto.tfvars`, and `terraform.tfvars`, in that order. Among ordinary sets, project-owned sets precede organization-owned sets. Within each ownership tier, workspace scope precedes project scope, followed by global defaults. Priority sets rank global first, then organization-owned project and workspace sets, then project-owned project and workspace sets. At equal priority, ownership, and scope, the lexically first name wins.
* **Dynamic Provider Credentials:** Uses OIDC workload identity to get short-lived AWS/GCP/Azure/Vault (and other) credentials for each run, eliminating static long-lived secrets.
* **Run Triggers:** Configured on the downstream workspace; a successful `apply` in a source workspace (e.g., `network-vpc`) queues a run in the downstream one (e.g., `app-cluster`). Share data with `tfe_outputs` (outputs only) rather than `terraform_remote_state` (needs access to the whole state).
* **Policy Enforcement Levels:**
  - **Sentinel:** *Advisory* (warn, run continues) · *Soft mandatory* (run stops; users with Manage Policy Overrides can override) · *Hard mandatory* (run stops; cannot be overridden unless the policy set is configured to allow overrides).
  - **OPA:** *advisory* · *mandatory* (run stops; users with Manage Policy Overrides can override).
  - OPA checks evaluate after plan and before cost estimation. Sentinel policy checks follow cost estimation when it is enabled. Both evaluate before apply.
* **Health assessments:** drift detection (scheduled refresh-only comparisons) and continuous validation (re-checks `check` blocks and conditions) between runs. **Explorer** gives organization-wide views of workspaces, modules, providers and versions; **Change requests** attach action items to workspaces.
* **HCP Terraform (SaaS) vs. Terraform Enterprise (Self-Hosted):** HCP Terraform is cloud-hosted by HashiCorp; Terraform Enterprise is the self-hosted distribution, deployed on the customer's infrastructure (including air-gapped environments).

---

## 9. Exam Traps

Use these contrasts to review decisions that change a plan, an apply, or access to state.

### 9.1 Workflow, Providers and State (Domains 1–3)

| Trap | What is actually true |
|---|---|
| "`plan` updates the state with what it refreshed" | A normal plan refreshes managed objects to calculate proposed changes. It does not commit the refreshed snapshot to the backend. A saved plan can contain those values |
| "Only `apply` reads `terraform.tfvars`" | `plan`, `apply` and `destroy` all load `terraform.tfvars` and `*.auto.tfvars` |
| "`-detailed-exitcode` 2 means an error" | `0` = no changes, `1` = error, `2` = changes present |
| "A saved plan always applies" | It fails with `Saved plan is stale` if the state changed after it was created. A required ephemeral input set during planning must be supplied again during saved-plan apply |
| "`validate` checks that the AMI exists" | Validation checks configuration and installed schemas. It does not verify the AMI with AWS. Use `init -backend=false` to install missing dependencies for validation |
| "`init` picks the newest allowed provider" | With a lock file, `init` reuses the locked version. `init -upgrade` moves to the newest allowed version |
| "The lock file pins modules too" | `.terraform.lock.hcl` covers providers only |
| "A third-party provider is found from the resource prefix" | Without `required_providers`, Terraform assumes `hashicorp/<name>`. Declare the source in every module that uses the provider |
| "Root and child modules can use different versions of one provider" | One version per provider for the whole configuration; incompatible constraints fail `init` |
| "`provider = aws.west` and `providers = { aws = aws.west }` are interchangeable" | Resources use `provider`. Module blocks use the `providers` map. Map a root alias to the child’s default provider or to a named child alias. Only the latter needs `configuration_aliases` in the child |
| "`-target` is a normal way to work" | HashiCorp reserves `-target` for exceptional situations. To remove one resource for good, delete its block and apply |
| "`fmt` reorders arguments" | It applies canonical formatting, including two-space indentation and aligned `=` signs. `fmt -check` exits non-zero when a file needs formatting, and `-recursive` is needed for subdirectories |

### 9.2 Configuration (Domain 4)

| Trap | What is actually true |
|---|---|
| "`sensitive = true` keeps secrets out of state" | It redacts normal plan and apply displays. Use ephemeral values with write-only (`*_wo`) arguments to keep secrets out of state and plan files |
| "A root output can be ephemeral" | `Ephemeral outputs are not allowed in context of a root module`. Only child module outputs can be ephemeral |
| "`terraform output` hides sensitive values" | The full listing shows `<sensitive>`, but `terraform output NAME`, `-raw` and `-json` print the real value |
| "Passing `null` to a module input uses its default" | Only when the variable sets `nullable = false`. Otherwise the value is `null` |
| "`aws_instance.web[*].id` works with `for_each`" | It fails with `Unsupported attribute`. Use `[for i in aws_instance.web : i.id]` or `values(aws_instance.web)[*].id` |
| "`element()` fails past the end of a list" | It wraps around: `element(["a","b","c"], 4)` is `"b"` |
| "`merge()` keeps the first value of a duplicate key" | The last map wins |
| "A `for` expression can produce duplicate keys" | In an object comprehension, repeated keys need `...` (grouping mode). Otherwise Terraform reports `Duplicate object key` |
| "`check` blocks stop bad applies" | A failed `assert` is only a **warning**. Use `precondition`, `postcondition` or `validation` to block |
| "Outputs have a `lifecycle` block" | `output` blocks take `precondition` directly, and have no `lifecycle` and no `postcondition` |
| "`self` works in preconditions" | `self` works only in postconditions, provisioners and `connection` blocks |
| "`regex()` can be a validation condition" | Its result depends on capture groups. To test a match, use a boolean such as `can(regex("^ami-", var.ami_id))` |
| "`create_before_destroy = false` on a dependency overrides propagation" | `create_before_destroy` propagates to the resource's dependencies anyway |
| "Swapping `resource` for `data` keeps the object" | The plan destroys it unless a `removed` block with `destroy = false` or `terraform state rm` comes first |

### 9.3 Modules, State and Maintenance (Domains 5–7)

| Trap | What is actually true |
|---|---|
| "`version` works with any module source" | It works only with registry sources. Use `?ref=` for Git, and local paths need `./` or `../` |
| "`TF_VAR_x` reaches child modules" | It sets root module variables only. Pass values to children through the `module` block |
| "The caller can read a module's resources" | Only its outputs: `module.network.vpc_id` |
| "`terraform get -update` also upgrades providers" | It updates modules only. `init -upgrade` updates both modules and providers |
| "The local backend doesn't lock" | Processes accessing the same local file use operating-system locking. Separate local disks have independent locks |
| "S3 locks state by default" | S3 locking is opt-in with `use_lockfile = true`. `gcs`, `azurerm` and HCP Terraform lock automatically |
| "`force-unlock` stops the other run" | It only deletes the lock record with that ID |
| "The backend block can use `var.` or `local.`" | It fails with `Variables not allowed`. Use `-backend-config` or the backend's own environment variables |
| "Use `init -migrate-state -auto-approve` in CI" | `init` has no `-auto-approve`. Use `-force-copy` (with `-input=false` alone, the migration fails) |
| "`terraform_remote_state` can read child module outputs" | It reads only root module outputs, and the reader needs access to the whole state |
| "An approved refresh-only apply makes drift permanent" | It changes state only. The next normal plan can propose restoring a configured value |
| "Import blocks work inside child modules" | They are allowed only in the root module. Use `to = module.<NAME>.<TYPE>.<NAME>` |
| "Remove the `import` block, or the import repeats" | While the destination remains bound, the block can stay as a record without repeating the import |
| "`-generate-config-out` appends to a file" | It refuses to write to an existing file (`Target generated file already exists`) |
| "`terraform import` creates the resource block" | The CLI command needs the block first. `-generate-config-out` is a `plan` option for import blocks |
| "Logs go to the file in `TF_LOG_PATH` and the terminal" | With `TF_LOG_PATH` set, logs go only to the file. Without it, logs go to standard error |

### 9.4 HCP Terraform (Domain 8)

| Trap | What is actually true |
|---|---|
| "Hard mandatory can never be overridden" | It can be, if its policy set enables "This policy set can be overridden in the event of mandatory failures" |
| "Soft mandatory with no team granted overrides means zero exceptions" | The owners team can always override. Zero exceptions requires hard mandatory in a policy set that doesn't allow overrides |
| "A workspace can belong to two projects" | Exactly one. New workspaces go to the Default Project unless another project is chosen |
| "A project-scoped variable set beats a workspace variable" | Workspace variables win, unless the set is a *priority* set |
| "Two variable sets at the same scope: the newer one wins" | Within the same priority, ownership and scope, the lexically first set name wins |
| "`TF_WORKSPACE` creates the workspace" | The HCP workspace named by this environment variable must already exist |
| "You can `terraform apply` a VCS-connected workspace from the CLI" | A VCS-linked workspace allows CLI speculative plans. Its remote applies use the VCS-driven workflow |
| "`.gitignore` limits what CLI runs upload" | Use `.terraformignore` at the configuration root for custom exclusions. Terraform also has default exclusions |
| "`-backend-config` works with the `cloud` block" | `init` rejects it. Use the block's arguments or `TF_CLOUD_*` variables, and never combine `cloud` with `backend` |
| "Run tasks always block failing runs" | Only mandatory run tasks block. Pre-plan tasks can't see the plan |
| "The Plan workspace role can apply" | Plan queues plans only. Write can apply and edit variables, and Admin also manages settings and team access |
| "Two runs can apply in one workspace at once" | Standard runs queue per workspace. Plan-only runs can bypass that queue |
