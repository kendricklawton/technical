# Domain 3: Core Terraform Workflow — Study Guide (004)

> **Official 004 Blueprint Focus:** Objective 3 — Core Terraform Workflow (`3a`, `3b`, `3c`, `3d`, `3e`, `3f`, `3g`).  
> **Tested Version:** Terraform 1.12

---

## 1. Describe the Core Terraform Workflow (`3a`)

HashiCorp defines the core Terraform workflow in three conceptual phases (**Write $\rightarrow$ Plan $\rightarrow$ Apply**), bookended by directory initialization (`init`) and optional decommissioning (`destroy`):

```mermaid
flowchart LR
    Write["1. Write<br/>(Author HCL *.tf,<br/>terraform fmt)"] --> Init["2. Initialize<br/>(terraform init:<br/>Backend, Providers, Modules)<br/>then validate"]
    Init --> Plan["3. Plan<br/>(terraform plan:<br/>Refresh state & preview DAG diff)"]
    Plan --> Apply["4. Apply<br/>(terraform apply:<br/>Provision resources & update state)"]
    Apply -.->|"Teardown"| Destroy["5. Destroy<br/>(terraform destroy:<br/>Reverse-DAG deletion)"]
```

1. **Write:** Author infrastructure code in HCL (`.tf`), format with `terraform fmt`, and, after installing dependencies, verify syntax/schema consistency with `terraform validate`.
2. **Plan:** Preview the exact additions (`+`), in-place updates (`~`), replacements (`-/+`), or deletions (`-`) Terraform will perform before mutating any real-world infrastructure.
3. **Apply:** Execute the planned changes against target provider APIs in parallel along the dependency graph (DAG) and write updated resource IDs/attributes to the state file.

---

## 2. Initialize a Working Directory: `terraform init` (`3b`)

`terraform init` prepares a new or cloned working directory for validation and operations. It performs **four distinct initialization tasks**:
1. **Backend Initialization:** Configures the local or remote state backend (e.g., `s3`, `azurerm`, `gcs`, or HCP Terraform `cloud` block).
2. **Child Module Installation:** Downloads and indexes any `module` blocks into `.terraform/modules/`.
3. **Provider Plugin Installation:** Downloads required provider binaries into `.terraform/providers/`.
4. **Lock File Generation:** Creates or verifies `.terraform.lock.hcl`.

* **Key `terraform init` Flags Tested on 004:**
  * `-upgrade`: Upgrades all modules and providers to the latest versions allowed by configured version constraints.
  * `-migrate-state`: Reconfigures the backend and **copies existing state** to the new backend (prompts for confirmation).
  * `-reconfigure`: Disregards the saved configuration of a previously initialized explicit backend. When first switching from implicit local state to an explicit backend, Terraform can still offer to copy the local state.
  * `-backend=false`: Skips backend initialization (useful in CI jobs that only run `terraform validate`).

### 2.1 `terraform get` vs. `terraform init`
- **`terraform get`:** Downloads and installs child modules declared in `module` blocks without initializing backends or downloading provider plugins. Use `terraform get -update` to check for newer versions of existing modules.
- **`terraform init`:** Performs full initialization (backends + provider plugins + child modules + lock file).

---

## 3. Validate a Configuration: `terraform validate` (`3c`)

`terraform validate` checks whether a configuration is **syntactically valid and internally consistent**:
- Verifies HCL syntax, undeclared variables, invalid attribute names, and type mismatches against installed provider schemas.
- **Crucial 004 Exam Rules:**
  1. `terraform validate` runs **100% offline**—it does **not** connect to cloud APIs, verify IAM credentials, or read remote state.
  2. First install any external providers and referenced child modules with `terraform init -backend=false`. A configuration using only built-in resources and no modules can validate without downloads.

---

## 4. Generate and Review an Execution Plan: `terraform plan` (`3d`)

When you run `terraform plan`, Terraform performs the following steps:
1. Requests a **state lock** when the backend supports locking and locking is enabled.
2. Queries target cloud APIs to **refresh** the in-memory state of existing managed resources (unless `-refresh=false` is passed).
3. Evaluates custom conditions whose values are known. Conditions that depend on apply-time results are deferred.
4. Computes the delta between the **Desired Configuration** (`.tf` files) and the **Prior Refreshed State**, printing the diff:
   * `+` **create**
   * `-` **destroy**
   * `~` **update in-place**
   * `-/+` **destroy and then create replacement** (or `+/-` **create replacement and then destroy** when `create_before_destroy = true` is set)
   * `<=` **read** (data source read during apply)

* **Key `terraform plan` Flags:**
  * `-out=tfplan`: Writes the generated execution plan to a binary file. Passing this file to `terraform apply tfplan` guarantees that **only the exact changes reviewed in the plan are executed**, and skips the interactive confirmation prompt.
  * `-refresh-only`: Checks if real-world cloud resources have drifted from the state file and proposes updating the state file only (zero changes made to cloud resources).
  * `-replace=<ADDRESS>`: Plans the forced replacement (destroy + recreate) of a specific degraded resource. This replaces the deprecated `terraform taint` command.
  * `-destroy`: Creates a destroy plan (what `terraform destroy` would do); it can be saved with `-out` and applied later.
  * `-target=<ADDRESS>`: In normal planning mode, limits the run to the given resource/module **and its dependencies**. HashiCorp says to use it only in exceptional situations (recovering from mistakes, working around errors). Routine use leaves the rest of the configuration unreconciled, and Terraform prints a warning every time.
  * `-var` / `-var-file`: Supply input variable values for this run (see Domain 4 precedence).

### 4.1 How the Dependency Graph Drives the Plan (`3d`)
Terraform builds a **resource graph** from references between blocks (implicit dependencies) plus any `depends_on` (explicit dependencies). Resources with no path between them are created or changed **in parallel** (default `-parallelism=10`). Destruction walks the same graph in reverse. `terraform graph` outputs this graph in DOT format.

---

## 5. Apply Changes to Infrastructure: `terraform apply` (`3e`)

- **Default Behavior (`terraform apply` without a plan file):** Automatically runs a fresh `plan` phase, prints the diff, and pauses at an interactive prompt requiring the user to type the exact word `yes`.
- **Saved Plan Mode (`terraform apply tfplan`):** Executes the binary plan file immediately **without** re-planning and **without** prompting for interactive confirmation. If the state has changed since the plan was created (for example, another apply ran in between), Terraform refuses with a **"Saved plan is stale"** error and you must plan again. Saved plan files contain variable values and sensitive data in plaintext, so treat them like state.
- **`-auto-approve`:** Skips the interactive confirmation prompt during a plan-and-apply run (`terraform apply -auto-approve`).
- **Partial Failure Behavior (Non-Transactional):** If 3 out of 5 resources succeed and the 4th fails due to an API quota error, Terraform **does NOT roll back** the 3 created resources. Instead, it records the 3 successful resources in the state file and halts with an error so the next `terraform apply` can resume idempotently.

---

## 6. Destroy Managed Infrastructure: `terraform destroy` (`3f`)

- Deletes all remote objects managed by the current Terraform configuration and state file.
- Traverses the dependency graph in **reverse order** (dependent child resources are destroyed before the parent resources they depend on).
- Is a convenience alias for `terraform apply -destroy`.
- Supports `-auto-approve` for non-interactive CI tear-downs.

---

## 7. Formatting and Style Adjustments: `terraform fmt` (`3g`)

`terraform fmt` rewrites `.tf` and `.tfvars` files into canonical HashiCorp style (2-space indentation, aligned `=` signs):
- `terraform fmt`: Formats `.tf` files in the current directory only (prints the filenames it modified).
- `terraform fmt -recursive`: Formats `.tf` files in the current directory and all nested subdirectories (e.g., `./modules/*`).
- `terraform fmt -check`: Does **not** modify files; returns exit code `0` if all files are properly formatted or non-zero (`3`) if any file needs formatting (ideal for CI/CD pull request linters).
- `terraform fmt -diff`: Prints unified diffs of formatting adjustments.

---

## 8. Interactive Exploration & Graphing (`3a`, `3d`, `7b`)

### 8.1 Interactive Evaluation: `terraform console`
- **What it is:** An interactive read-eval-print loop (REPL) command-line shell for evaluating and experimenting with HCL expressions, built-in functions, and inspecting attributes from the current state file.
- **Key Exam Behaviors:**
  - Can read variables, locals, data sources, and state attributes (e.g., typing `aws_vpc.main.cidr_block` or `lookup(var.tags, "env", "dev")` prints the evaluated result immediately).
  - **Read-Only:** Does **not** modify configuration files, state, or remote infrastructure.

### 8.2 Dependency Visual Graph: `terraform graph`
- **What it is:** Generates a visual execution graph representing the dependencies between resources in DOT format (Graphviz standard).
- **Usage:**
  ```bash
  terraform graph | dot -Tpng > graph.png
  ```
- **Exam Rule:** Shows both implicit and explicit (`depends_on`) dependencies across configuration blocks.

### 8.3 State and Plan Inspection: `terraform show`
- **What it is:** Reads and displays the current state file or a saved binary plan file (`-out=tfplan`) in a human-readable format.
- **Flags:**
  - `terraform show`: Displays human-readable state.
  - `terraform show tfplan`: Displays human-readable contents of a saved binary plan.
  - `terraform show -json [tfplan]`: Outputs state or plan data as standard JSON, perfect for automated CI/CD compliance scanners or jq filtering.

---

## 9. Exam-Critical Details (Verified on the Terraform CLI)

- A saved plan includes the configuration and ordinary input values used to make it. Editing a local file after saving the plan does not change its decisions or state serial. To deploy the edit, generate and review a fresh plan. Passing a saved plan to `apply` counts as approval. In automatic plan mode, provide interactive approval or `-auto-approve`; disabling input alone does not grant approval.
- For an approved teardown, run `terraform plan -destroy -out=teardown.tfplan`, inspect it with `terraform show teardown.tfplan`, then execute `terraform apply teardown.tfplan`. When a plan includes destruction forbidden by `prevent_destroy`, Terraform rejects that plan before deleting even unrelated resources. In a targeted **destroy** plan, destroying a dependency can also select its dependents.
- For a preview of formatting edits that preserves the source and returns success on a valid but unformatted file, use `terraform fmt -write=false -diff main.tf`. Adding `-check` instead makes a formatting difference return exit status 3.

### 9.1 Plan Behavior (`3d`)

- **Refreshing happens in memory only.** `plan` and `apply` both refresh by default: they read the current settings of every managed object. `plan` uses those values for its comparison, then discards them. It never writes state and never changes infrastructure. `-refresh=false` skips the reads. `-refresh-only` proposes only updates to the state.
- **Automatically loaded variable files** include `terraform.tfvars` and `*.auto.tfvars`. They supply inputs when `plan`, `apply` without a saved plan, or `destroy` creates a plan.
- **`# forces replacement`** marks the argument that the provider can't change in place, such as `ami` on `aws_instance`. The resource then shows `-/+` (or `+/-` with `create_before_destroy`). A change to in-place arguments only, such as `tags`, shows `~`. The `id` changes *because* the resource is replaced, not the other way round.
- **`-detailed-exitcode`** splits success into two exit codes, for automation:

  | Exit code | Meaning | Typical pipeline action |
  |---|---|---|
  | `0` | Plan succeeded, no changes | Skip the apply |
  | `1` | Error | Fail the job |
  | `2` | Plan succeeded, changes present | Run `terraform apply tfplan` |

  Under `set -e`, a shell treats `2` as a failure, so capture the exit code explicitly:

  ```bash
  set +e
  terraform plan -out=tfplan -detailed-exitcode -input=false
  rc=$?
  set -e
  if [ "$rc" -eq 1 ]; then exit 1; fi
  if [ "$rc" -eq 2 ]; then terraform apply -input=false tfplan; fi
  ```

### 9.2 Saved Plans (`3d`, `3e`)

- `terraform apply tfplan` doesn't prompt for approval, because passing the saved plan counts as approval.
- A saved plan records the state it was computed from. If anything changes that state before the apply, Terraform refuses with `Saved plan is stale`. Create, review and apply a new plan.
- The values of ordinary input variables are saved in the plan. Supplying a different value when applying it fails. An unchanged value does not change the plan. **Ephemeral** variables are *not* saved, so the apply must supply them again: `The ephemeral input variable "db_password" was set during the plan phase, and so must also be set during the apply phase.`

### 9.3 `init`, `validate` and Destroy Scope (`3b`, `3c`, `3f`)

- `terraform init` is safe to run any number of times. It installs providers and modules and configures the backend, but it never plans or applies, and it doesn't refresh state or check provider credentials. The backend's storage, such as the S3 bucket, must already exist.
- `terraform validate` needs the installed providers (run `init` first, or it reports `Missing required provider`) but no credentials or state. It catches undeclared references, unknown arguments and type errors. It doesn't call cloud APIs, so a missing AMI, missing IAM permissions or a bucket name taken elsewhere show up only at plan or apply. Some configuration errors, such as a resource referring to itself (`Self-referential block`), are reported only by `terraform plan`.
- To remove **one** resource permanently, delete its block and run `terraform apply`. `terraform destroy -target=ADDR` destroys it once, but the remaining block recreates it on the next apply, and `terraform state rm` only makes Terraform forget the object, which keeps running.
- `terraform fmt` applies canonical formatting: it indents nested lines by two spaces and aligns the `=` signs of consecutive arguments. It preserves the written order of arguments and blocks.
