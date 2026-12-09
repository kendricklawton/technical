# Domain 5: Terraform Modules — Study Guide (004)

> **Official 004 Blueprint Focus:** Objective 5 — Terraform Modules (`5a`, `5b`, `5c`, `5d`).  
> **Tested Version:** Terraform 1.12

---

## 1. Explain How Terraform Sources Modules (`5a`)

A **Terraform Module** is a self-contained directory of `.tf` files packaged together for reuse.
- **Root Module:** The top-level working directory where you execute `terraform init`, `plan`, and `apply`. Every Terraform configuration has exactly one root module.
- **Child Module:** Any module invoked by another module using a `module` block.

### 1.1 Supported Module `source` Locations
Every `module` block **must** include the mandatory `source` meta-argument, which tells `terraform init` where to retrieve the child module's code:

| Module Source Type | Syntax Example | Versioning Mechanism |
| :--- | :--- | :--- |
| **Local Relative Path** | `source = "./modules/vpc"` or `"../network"` | Must start with `./` or `../`; **does NOT support the `version` argument**. Local modules are not downloaded or copied — Terraform reads them in place, so edits take effect on the next plan without re-running `init` |
| **Public Terraform Registry** | `source = "<NAMESPACE>/<NAME>/<PROVIDER>"` (e.g., `"terraform-aws-modules/vpc/aws"`) | Uses the **`version` argument** (`version = "~> 6.0"`) |
| **HCP Terraform Private Registry** | `source = "app.terraform.io/<ORG>/<NAME>/<PROVIDER>"` (generic form `<HOSTNAME>/<NAMESPACE>/<NAME>/<PROVIDER>`) | Uses the **`version` argument** (`version = "2.1.0"`); requires credentials (`terraform login`) |
| **GitHub / Generic Git Repo** | `source = "github.com/org/repo"` or `"git::https://example.com/vpc.git?ref=v1.4.0"` | Uses URL query string **`?ref=<TAG_BRANCH_OR_SHA>`** (does NOT use `version` argument!); `//subdir` selects a module inside the repo |
| **Amazon S3 / GCS Bucket / HTTP archive** | `source = "s3::https://s3-eu-west-1.amazonaws.com/examplecorp-terraform-modules/vpc.zip"` | No `version` argument — publish each release under its own object name (e.g., `vpc-1.4.0.zip`) |

> [!WARNING]
> **004 Exam Trap:** Whenever you add a new `module` block, modify a module's `source`, or change a Registry module's `version`, you **must run `terraform init`** (or `terraform get`) to refresh the module installation manifest. Remote modules are cached in `.terraform/modules/`; relative local modules are read from their original directories. To move an already-installed module to a newer version that still satisfies its constraint, run `terraform init -upgrade`.

---

## 2. Describe Variable Scope Within Modules (`5b`)

Terraform enforces strict **lexical encapsulation (scope isolation)** between parent and child modules:
1. **Parent $\rightarrow$ Child Input Flow:** A child module **cannot** automatically read `var.*` or `local.*` defined in the parent root module. To pass data into a child module, declare an input such as `variable "region" { type = string }` in a child configuration file. In the parent's module call, pass `region = var.region`.
2. **Child $\rightarrow$ Parent Output Flow:** A parent module **cannot** directly reference internal resources inside a child module (e.g., `module.vpc.aws_vpc.main.id` does not address a child resource from its caller). The child module must explicitly declare an `output "vpc_id" { value = aws_vpc.main.id }` block, which the parent accesses via:
   ```hcl
   # Syntax: module.<MODULE_NAME>.<OUTPUT_NAME>
   output "vpc_id" {
     value = module.vpc.vpc_id # the child module must declare output "vpc_id"
   }
   ```
3. **Sensitive & Ephemeral Output Propagation:**
   - If a child module marks an output `sensitive = true`, any **root** output that exposes that value must also set `sensitive = true`, or Terraform fails with an "Output refers to sensitive values" error.
   - A child module can mark an output `ephemeral = true` (TF 1.10+) to hand an ephemeral value to its parent. The parent may use it only in ephemeral contexts. **Root-module outputs can never be ephemeral**, so an ephemeral value cannot leave the configuration through a root output.
4. **Providers Are the Exception to Isolation:**
   - Child modules automatically **inherit the default (unaliased) provider configurations** of their parent.
   - **Aliased** providers are never inherited. Pass them explicitly with the `providers` map, and have the child declare `configuration_aliases` in its `required_providers` for each alias the child refers to by name.
   - Reusable modules should declare `required_providers` (source plus a minimum version) but should **not** contain their own `provider` blocks. A module with a configured `provider` block (for example, one setting a region) cannot be used with `count`, `for_each` or `depends_on`.

---

## 3. Use Modules in Configuration (`5c`) & Manage Module Versions (`5d`)

```hcl
# Root Module: main.tf
module "app_vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 6.0" # Supported ONLY for registry sources (public or private)

  name = "prod-vpc"
  cidr = "10.10.0.0/16"

  azs             = ["us-east-1a", "us-east-1b"]
  private_subnets = ["10.10.1.0/24", "10.10.2.0/24"]
}

resource "aws_db_subnet_group" "rds" {
  name       = "prod-rds-subnets"
  subnet_ids = module.app_vpc.private_subnets # Accessing child module output
}

# Module blocks accept the count, for_each, depends_on and providers meta-arguments
module "service_bucket" {
  source   = "./modules/s3-bucket"
  for_each = toset(["orders", "invoices"])

  bucket_name = "acme-${each.key}-prod"
}

output "bucket_arns" {
  value = { for name, m in module.service_bucket : name => m.arn } # module.service_bucket["orders"].arn
}
```

### 3.1 Managing Module Versions (`5d`)
- Always set `version` on registry modules. Without it, a fresh installation selects the newest version available, including new major versions with breaking changes.
- `~> 6.0` accepts any 6.x release; `= 6.1.0` (or `"6.1.0"`) pins one exact release.
- The dependency lock file does **not** record module versions. An exact registry version constraint makes clean installations select the same module release.
- After changing `version`, run `terraform init` (or `terraform init -upgrade` if the installed release already satisfies the new constraint but you want the newest matching one), then review the plan for changes caused by the upgrade.
- Git sources are versioned with `?ref=<tag>`, local paths have no versions at all, and HCP Terraform's private registry uses the same `version` argument as the public registry.

### 3.2 Registry Module Conventions (`5a`, `5d`)
For a module published to the public Terraform Registry from GitHub:
1. The Git repository name **must** follow the three-part naming convention:
   `terraform-<PROVIDER>-<NAME>` (e.g., `terraform-aws-eks`).
2. Releases **must** use valid **Semantic Versioning (`vX.Y.Z` or `X.Y.Z`) Git tags** (e.g., `v1.0.0`, `v1.2.3`).
3. Standard module file layout (Best Practice):
   - `main.tf` (primary resources and data sources)
   - `variables.tf` (input variable declarations with `type` and `description`)
   - `outputs.tf` (exported values with `description`)
   - `README.md` and `LICENSE`

HCP Terraform private registry publishing can use VCS tags or a branch. With branch-based publishing, supply a version when publishing the module.

---

## 4. Exam-Critical Details (Verified on the Terraform CLI)

- Resolve `./` and `../` in a module source relative to the module containing the call. A child can use `source = "../network"` to call a sibling under the same parent directory.
- A variable default must be a literal value. For an input whose fallback depends on another input, give the optional input a `null` default and compute the effective value in a local expression, such as `var.label != null ? var.label : var.name`.
- A `for_each` module instance keeps its address while its map key is stable, even if one of the object's input values changes. The input change may still cause changes to resources managed by that instance.

### 4.1 Sources and Versions (`5a`, `5d`)

- **`version` works only with registry sources** (public or private). Adding `version` to a GitHub, Git or local source makes Terraform parse the source as a registry address, and `init` fails with `Invalid registry module source address`. Pin Git sources inside the address with `?ref=<tag|branch|commit>`, for example `git::https://github.com/acme/terraform-aws-vpc.git?ref=v2.1.0`.
- **Local paths must start with `./` or `../`.** `source = "modules/network"` fails with `Invalid module source address`. Local modules are read in place (the manifest at `.terraform/modules/modules.json` records their directory) and are never copied into `.terraform/modules`.
- **Subdirectories of a package** use a double slash: `terraform-aws-modules/iam/aws//modules/iam-role-for-service-accounts-eks`, with a separate `version` argument. Without the `//`, the extra path segments make an invalid registry address. For Git sources, `?ref=` goes after the subdirectory: `git::https://github.com/acme/infra.git//modules/eks?ref=v3.2.0`.
- **Version constraints work as they do for providers:** `~> 2.3.0` allows 2.3.x only, `~> 2.3` allows 2.3.0 and later 2.x releases, and a bare `2.3.0` pins exactly that release.
- **Updating modules:**

  | Command | Modules | Providers and lock file |
  |---|---|---|
  | `terraform init` | Installs new or changed module blocks; keeps installed modules that still satisfy their constraints | Uses the lock file |
  | `terraform get -update` | Updates installed modules to the newest matching releases | Untouched |
  | `terraform init -upgrade` | Updates modules | Also upgrades providers and rewrites `.terraform.lock.hcl` |

  Modules are never recorded in the lock file. After adding a `module` block, `plan` fails with `Module not installed`, and if the installed release no longer satisfies a changed constraint, planning reports `Module version requirements have changed`, until you run `terraform init`.
- **Publishing to the public registry:** the repository must be named `terraform-<PROVIDER>-<NAME>` (for example, `terraform-aws-vpc` is consumed as `<namespace>/vpc/aws`), and every release needs a semantic-version tag such as `v1.0.0` or `1.0.0`.

### 4.2 Scope and Interfaces (`5b`, `5c`)

- A child module can't see its caller's locals, variables, data sources or resources (`Reference to undeclared local value`). Pass values in through declared input variables.
- The caller sees only the child's **outputs**: `module.network.vpc_id` works, but `module.network.aws_vpc.main.id` fails with `Unsupported attribute`. Modules have no state files of their own; every module's resources live in the root configuration's state.
- Every argument in a `module` block must be either a meta-argument (`source`, `version`, `count`, `for_each`, `providers`, `depends_on`) or a declared input variable. An extra argument fails configuration validation with `Unsupported argument`. A required variable that isn't set fails with `Missing required argument`. If the module block omits a variable that has a default, the child's default applies.
- **Counted modules:** with `count = 0`, `module.monitoring[0].topic_arn` fails with `Invalid index`. `one(module.monitoring[*].topic_arn)` returns the value when one instance exists and `null` when none does.
- **`for_each` modules** are maps of instances: `{ for k, m in module.bucket : k => m.arn }`.
- **`depends_on` on a `module` block** makes every object in the module wait for the listed objects. Use it when the dependency is hidden and you can't change the module's code.
- **Root outputs and `sensitive`:** a root output that exposes a sensitive child output must set `sensitive = true`.

- `TF_VAR_environment` supplies a root input. To use that value in a child, pass `environment = var.environment` in the calling module block.
