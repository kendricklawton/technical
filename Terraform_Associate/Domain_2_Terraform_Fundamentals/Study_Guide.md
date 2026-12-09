# Domain 2: Terraform Fundamentals — Study Guide (004)

> **Official 004 Blueprint Focus:** Objective 2 — Terraform Fundamentals (`2a`, `2b`, `2c`, `2d`).  
> **Tested Version:** Terraform 1.12

---

## 1. Install and Version Terraform Providers (`2a`) & How Terraform Uses Providers (`2b`)

### 1.1 Terraform Core vs. Provider Plugins Architecture
Terraform is engineered as a two-tier architecture:
1. **Terraform Core (`terraform` CLI binary):**
   - Reads and interpolates `.tf` and `.tf.json` configuration files.
   - Manages the state file (`terraform.tfstate`) and builds the **Directed Acyclic Graph (DAG)**.
   - Executes plans and orchestrates concurrency (default `-parallelism=10`).
   - Launches provider plugin binaries as subprocesses and communicates with them over local **gRPC (Inter-Process Communication)**.
2. **Provider Plugins (`terraform-provider-*` binaries):**
   - Standalone executables written in Go (using the Terraform Plugin Framework / SDK).
   - Handle vendor-specific authentication (e.g., AWS IAM/OIDC, Azure Service Principal, GCP Service Account).
   - Define the schema and validation rules for each `resource`, `data` source, and `ephemeral` resource.
   - Translate Terraform CRUD operations into upstream REST/gRPC API calls.

### 1.2 Declaring Providers & Version Constraints (`required_providers`)
```hcl
terraform {
  required_version = ">= 1.12.0, < 2.0.0"

  required_providers {
    aws = {
      source  = "registry.terraform.io/hashicorp/aws" # Default registry hostname can be omitted: "hashicorp/aws"
      version = "~> 6.2.0"
    }
    kubernetes = {
      source  = "hashicorp/kubernetes"
      version = "~> 2.38"
    }
  }
}
```

* **`required_version`** constrains the **Terraform CLI** version (not provider versions). If the running `terraform` binary does not satisfy it, operations that require a compatible configuration, such as planning, fail with an "Unsupported Terraform Core version" error. Child modules can declare their own `required_version`; all constraints in the configuration must be satisfied together.
* **Provider Source Address Format:** `[<HOSTNAME>/]<NAMESPACE>/<TYPE>`
  * If `<HOSTNAME>` is omitted, Terraform defaults to the Public Terraform Registry: `registry.terraform.io`.
  * **Implicit requirements:** If a resource uses a provider that is not listed in `required_providers` (e.g., an `aws_vpc` resource with no `aws` entry), Terraform assumes the source `hashicorp/<local name>` with no version constraint. That works for HashiCorp-namespace providers but fails for partner/community providers (for example, `cloudflare/cloudflare`), so always declare every provider explicitly with a `version` constraint.
  * **Tiers on the Public Registry:**
    * **Official:** Owned and maintained by **HashiCorp** (e.g., `hashicorp/aws`, `hashicorp/azurerm`, `hashicorp/google`, `hashicorp/vault`).
    * **Partner:** Owned and maintained by a verified third-party technology company for their own API (e.g., `datadog/datadog`, `cloudflare/cloudflare`, `MongoDB/mongodbatlas`).
    * **Community:** Published and maintained by individual open-source contributors.
* **Version Constraint Operators:**
  * `= 6.2.0` (or `"6.2.0"`): Exact version match only.
  * `!= 6.2.0`: Excludes a problematic version.
  * `>= 6.0.0, < 7.0.0`: Range comparison (comma = logical AND).
  * `~> 6.2.0` (**Pessimistic Patch Constraint**): Allows only the **rightmost** version component to increment (`>= 6.2.0` and `< 6.3.0`).
  * `~> 6.2` (**Pessimistic Minor Constraint**): Allows the minor version to increment (`>= 6.2.0` and `< 7.0.0`).
  * HashiCorp's recommendation: root modules should use `~>` constraints for providers; reusable (child) modules should declare only a **minimum** version (`>= 6.0`) so they don't block callers from upgrading.

### 1.3 Where Providers Are Installed & The Dependency Lock File (`.terraform.lock.hcl`)
When you run `terraform init`:
1. Terraform downloads the matching provider binaries into:
   `.terraform/providers/<HOSTNAME>/<NAMESPACE>/<TYPE>/<VERSION>/<OS>_<ARCH>/`
2. If `TF_PLUGIN_CACHE_DIR` is set (or `plugin_cache_dir` in `.terraformrc` / `terraform.rc`), Terraform caches provider binaries and can reuse them across projects to save bandwidth and disk space.
3. Terraform generates or updates **`.terraform.lock.hcl`** in the root working directory:
   - Records the **exact provider version** selected, the version constraints, and checksums (`h1:` package hashes and `zh:` legacy zip-archive hashes).
   - **Providers only:** The lock file does **not** record module versions. On first installation of a registry module, Terraform selects the newest version satisfying its constraint, so pin modules with an exact version when you need repeatability.
   - **Exam Rule:** Always commit **`.terraform.lock.hcl`** to Version Control (Git) so every teammate and CI runner installs the exact same provider versions. Never commit the `.terraform/` directory itself!
   - If the lock file already pins a version, a plain `terraform init` keeps that version even when a newer one matches the constraint. To move to the newest version allowed by your `version` constraint, run `terraform init -upgrade` (and commit the updated lock file).

### 1.4 Provider Inspection & Multi-Platform Lock Management (`2a`)
- **`terraform providers`:** Prints a tree of all provider requirements across the root module and any child modules, making it easy to identify which module is requesting a specific or outdated provider version.
- **`terraform providers lock -platform=linux_amd64 -platform=darwin_arm64`:** Records checksums for several operating systems and architectures without running `terraform init` on each platform:
  ```bash
  terraform providers lock \
    -platform=darwin_arm64 \
    -platform=linux_amd64 \
    -platform=windows_amd64
  ```
  When the origin registry supplies signed checksums, `terraform init` also records hashes covered by that signature, which can include other platforms. But when providers come from a **filesystem or network mirror**, `init` can only record the checksum of the package for the current platform, so the lock file fails verification on other platforms. Pre-populating checksums with `terraform providers lock` fixes that.
- **`terraform providers mirror <TARGET-DIR>`:** Downloads and copies provider binaries into a local directory filesystem to support air-gapped, offline, or restricted enterprise environments.

---

## 2. Write Terraform Configuration Using Multiple Providers (`2c`)

A single configuration can combine **different provider types** (e.g., `aws` + `cloudflare`) or **multiple configurations of the same provider** using the `alias` meta-argument (e.g., multi-region or multi-account AWS deployments):

```hcl
# 1. Default (unaliased) AWS provider — used automatically by all aws_* resources unless overridden
provider "aws" {
  region = "us-east-1"
}

# 2. Aliased AWS provider for Disaster Recovery region
provider "aws" {
  alias  = "dr_west"
  region = "us-west-2"
}

# Uses default provider (us-east-1)
resource "aws_kms_key" "primary" {
  description  = "Primary KMS Key in us-east-1"
  multi_region = true
}

# Uses aliased provider (us-west-2) via the 'provider' meta-argument
resource "aws_kms_replica_key" "replica" {
  provider        = aws.dr_west # Reference syntax: <PROVIDER_NAME>.<ALIAS> (unquoted!)
  primary_key_arn = aws_kms_key.primary.arn
}
```

> [!TIP]
> **Passing Aliased Providers to Child Modules:** To pass an alternate provider into a child module, use the `providers` map inside the `module` block:
> ```hcl
> module "dr_vpc" {
>   source = "./modules/vpc"
>   providers = {
>     aws = aws.dr_west
>   }
> }
> ```

---

## 3. Explain How Terraform Uses and Manages State (`2d`)

Terraform is a **stateful** Infrastructure as Code engine. Whenever `terraform apply` provisions or updates infrastructure, it records the current state in the configured backend (the default local backend uses `terraform.tfstate`):
1. **Mapping Configuration to the Real World:** Maps logical HCL resource addresses (`aws_vpc.main`) to real-world provider IDs (`vpc-0a1b2c3d4e5f67890`). Each remote object should be bound to exactly **one** resource instance; importing the same object into two addresses causes unpredictable behaviour.
2. **Metadata & Dependency Tracking:** Stores internal dependency relationships (essential for determining exact deletion order when a resource block is removed from `.tf` code).
3. **Performance & API Caching:** Caches resource attributes so Terraform can plan large infrastructures without querying every object again (for example, `-refresh=false` plans from the cached values).
4. **Collaboration & Concurrency Locking:** A backend with locking enabled prevents concurrent Terraform writers to the same state. For S3-native locking, set `use_lockfile = true`.

> [!WARNING]
> **State is sensitive data.** State is JSON that records persisted attributes of managed resources and data sources — including database passwords, private keys and tokens in **plaintext**, even when the variable or output is marked `sensitive = true`. Store it in an encrypted remote backend with tight access control, never commit `terraform.tfstate` to Git, and never hand-edit it (use the `terraform state` subcommands or `moved`/`removed`/`import` blocks instead).

---

## 4. Exam-Critical Details (Verified on the Terraform CLI)

- State records which provider configuration last managed each instance. If the configuration for an alias disappears while its instances remain, restore that provider configuration so Terraform can refresh or destroy them. Keep it until their removal is complete.
- A module call binds its provider configurations statically. Its `for_each` instances all use the same binding. To pass separate aliases to separate regions, use separate module calls.
- Locks coordinate access to one state. If two states each import the same remote object, each plans against its own binding and the two pipelines can interfere.

Use these rules when diagnosing provider installation and state errors.

### 4.1 Where Provider Requirements Come From (`2a`, `2b`)

- **Implicit sources:** A module that uses `cloudflare_record` without a `required_providers` entry makes Terraform assume the source `hashicorp/cloudflare`. That provider doesn't exist, so `init` fails and asks: "Did you intend to use cloudflare/cloudflare? If so, you must specify that source address in each module which requires that provider." Declare every non-HashiCorp provider in **every** module that uses it:

  ```hcl
  terraform {
    required_providers {
      cloudflare = {
        source  = "cloudflare/cloudflare"
        version = "~> 4.0"
      }
    }
  }
  ```

- **Constraints belong in `required_providers`.** A `version` argument inside a `provider` block still works, but `init` warns `Version constraints inside provider configuration blocks are deprecated`.
- **One version per provider for the whole configuration.** Terraform combines the constraints of the root module and every child module. If they don't overlap (for example, root `>= 5.0` and child `~> 4.67`), `init` fails with `no available releases match the given constraints`.
- **`terraform providers`** prints the requirement tree, listing the root module and each child module with their constraints. It is the quickest way to find which module declared a conflicting constraint.
- **Lock file vs. `-upgrade`:** A plain `terraform init` reuses the version recorded in `.terraform.lock.hcl` as long as it still satisfies the constraints, even if a newer matching release exists. `terraform init -upgrade` selects the newest allowed version and rewrites the lock file, which you then commit.

### 4.2 Passing Aliased Providers into Modules (`2c`)

Child modules inherit default (unaliased) provider configurations automatically. Pass a parent alias explicitly. Mapping it to the child's default (such as `aws = aws.dr_west`) needs no child alias. If child resources refer to `aws.replica`, declare that child alias with `configuration_aliases` and supply it from the caller:

```hcl
# modules/replicated-bucket/versions.tf
terraform {
  required_providers {
    aws = {
      source                = "hashicorp/aws"
      version               = ">= 5.0"
      configuration_aliases = [aws.replica]
    }
  }
}

# modules/replicated-bucket/main.tf
variable "name" { type = string }

resource "aws_s3_bucket" "primary" {
  bucket = "${var.name}-primary"
}

resource "aws_s3_bucket" "replica" {
  provider = aws.replica
  bucket   = "${var.name}-replica"
}
```

```hcl
# Root module
provider "aws" {
  region = "us-east-1"
}

provider "aws" {
  alias  = "usw2"
  region = "us-west-2"
}

module "orders_bucket" {
  source = "./modules/replicated-bucket"
  name   = "acme-orders"

  providers = {
    aws         = aws
    aws.replica = aws.usw2
  }
}
```

- Resources choose a configuration with the singular `provider = aws.usw2`. Only `module` blocks take the `providers` map, and the `lifecycle` block has no provider setting.
- A module that contains its own `provider` blocks with settings (such as `region`) can't be called with `count`, `for_each` or `depends_on` (`Module is incompatible with count, for_each, and depends_on`). Reusable modules should receive their providers from the caller instead. An empty `provider "aws" {}` block in a module only produces a `Redundant empty provider block` warning.

### 4.3 State Identity: `serial` and `lineage` (`2d`)

- **`lineage`** is a unique ID that a state receives when it is first created. **`serial`** increases with every write.
- `terraform state push` refuses an older snapshot, for example `cannot import state with serial 1 over newer state with serial 3`. It also refuses an unrelated state: `cannot import state with lineage "b81f63db-00a2-3cbc-bbbb-3b9dd394bc7d" over unrelated state with lineage "ca67c4fa-b193-df44-491c-165cb9c374ae"`.
- `-force` skips both checks. Prefer restoring a previous version from the backend, such as S3 bucket versioning or HCP Terraform state versions.
