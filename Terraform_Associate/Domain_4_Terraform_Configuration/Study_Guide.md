# Domain 4: Terraform Configuration (HCL2, Custom Conditions & Ephemeral Secrets) — Study Guide (004)

> **Official 004 Blueprint Focus:** Objective 4 — Terraform Configuration (`4a` – `4h`).  
> **Tested Version:** Terraform 1.12

---

## 1. Differentiate `resource`, `data`, and `ephemeral` Blocks (`4a`, `4b`)

| Block Type | Purpose & Lifecycle | Reference Syntax in HCL | Persisted in `.tfstate`? |
| :--- | :--- | :--- | :--- |
| **`resource "<TYPE>" "<NAME>"`** | Provisions, updates, and destroys a managed infrastructure object | `<TYPE>.<NAME>.<ATTRIBUTE>` (e.g., `aws_vpc.main.id`) | **Yes** |
| **`data "<TYPE>" "<NAME>"`** | Reads information without taking ownership of an object | `data.<TYPE>.<NAME>.<ATTRIBUTE>` (e.g., `data.aws_ami.ubuntu.id`) | **Yes** (cached in state) |
| **`ephemeral "<TYPE>" "<NAME>"`** *(New in 004 / TF 1.10+)* | Opens a temporary secret, token, or network connection during a run and closes it once Terraform no longer needs it | `ephemeral.<TYPE>.<NAME>.<ATTRIBUTE>` | **NEVER** (excluded from plan & state!) |

### 1.1 Resource Addressing & Cross-Resource References (`4b`)
- **Reference an attribute:** `aws_subnet.app.id` creates an implicit dependency on `aws_subnet.app`. Attributes that only exist after creation (IDs, ARNs) show as *(known after apply)* in the plan.
- **`count` instances:** `aws_instance.web[0]` (a single instance) and `aws_instance.web[*].id` (all IDs).
- **`for_each` instances:** `aws_instance.web["blue"]`; the whole resource is a **map** of instances keyed by the `for_each` keys.
- **Inside modules (state/CLI addresses):** `module.network.aws_subnet.private[1]`. Configuration in the parent can't use that address; it must read a module **output** (`module.network.private_subnet_ids`).
- **Data sources, locals, variables, ephemeral resources:** `data.aws_ami.al2023.id`, `local.common_tags`, `var.region`, `ephemeral.random_password.db.result`.
- **Quoting on the shell:** addresses with brackets need quotes, e.g. `terraform state show 'aws_instance.web["blue"]'`.

---

## 2. Variables, Precedence, Outputs & Complex Types (`4c`, `4d`)

### 2.1 Local CLI Variable Definition Precedence (Lowest $\rightarrow$ Highest)
1. **Environment variables:** `TF_VAR_<name>` (Lowest priority)
2. **`terraform.tfvars`** (if present)
3. **`terraform.tfvars.json`** (if present)
4. **`*.auto.tfvars` / `*.auto.tfvars.json`** (loaded in alphabetical order)
5. **CLI `-var` and `-var-file` flags** (Highest priority; processed in the order given, so the last flag on the command line wins)

- A variable's `default` is used only when no source above sets it. A root-module variable with **no default and no value** makes Terraform prompt interactively — or fail with an error when run with `-input=false` (as in CI).
- A **child module** variable can only be set by the `module` block's arguments; none of the sources above reach it directly.
- Useful variable arguments: `type`, `default`, `description`, `validation`, `sensitive`, `nullable`, `ephemeral`.

### 2.1.1 Outputs (`4c`)
- `output "region" { value = var.region }` exports a value. Root-module outputs are printed after `apply`, stored in state, and readable with `terraform output`. Child-module outputs are how a parent reads a child's data (`module.<NAME>.<OUTPUT>`).
- Options include `description`, `sensitive`, `depends_on`, a nested `precondition` block, and `ephemeral` (child modules only).

### 2.2 Primitive, Collection & Structural Types (`4d`)
- **Primitive Types:** `string`, `number`, `bool`
- **Collection Types (homogeneous—all elements share one type):**
  - `list(<TYPE>)`: Ordered, 0-indexed sequence (`["us-east-1a", "us-east-1b"]`).
  - `set(<TYPE>)`: Unordered collection of unique values (no duplicates, cannot index with `[0]`).
  - `map(<TYPE>)`: Key-value lookup table with string keys (`{ env = "prod", tier = "web" }`).
- **Structural Types (heterogeneous—elements can have different types):**
  - `object({ zone = string, size = optional(number, 50) })`: Schema with named attributes; supports `optional(<TYPE>, <DEFAULT>)`.
  - `tuple([string, number])`: Fixed-length sequence where each position has a strict type.
- **Local Values (`locals`):** Name expressions inside a module. Declare `locals { tier = "web" }` and use `local.tier`.

---

## 3. Expressions, Functions, `count`, `for_each` & `dynamic` Blocks (`4e`)

### 3.1 `count` vs. `for_each`
- **`count = N`:** Creates an array of instances indexed `0` to `N - 1` (`aws_subnet.public[0]`). Removing an item from the middle of a list shifts subsequent indices and may update or replace the wrong instances, depending on which arguments change.
- **`for_each = <MAP_OR_SET_OF_STRINGS>`:** Creates instances addressed by map key or set member. `each.value` is the corresponding value (`aws_subnet.public["us-east-1a"]`). Stable keys preserve the addresses of the remaining instances. *(To pass a list of strings to `for_each`, convert it using `toset(var.subnet_list)`.)*

### 3.2 `dynamic` Blocks & Splat Expressions
```hcl
resource "aws_security_group" "web" {
  name = "web-sg"

  dynamic "ingress" {
    for_each = var.ingress_ports # e.g., [80, 443]
    content {
      from_port   = ingress.value # Uses block label 'ingress.value' unless 'iterator' is set
      to_port     = ingress.value
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
    }
  }
}
```
- **Splat Expression (`[*]`):** Extracts an attribute across all elements of a list or `count`-based resource: `aws_instance.web[*].id` (does **not** work on `for_each` maps; use `[for k, v in aws_instance.web : v.id]` or `values(aws_instance.web)[*].id`).

### 3.3 High-Yield Built-in Functions Reference (`4e`)

| Category | Function | Signature & Behavior | Exam Example |
| :--- | :--- | :--- | :--- |
| **Collection** | `lookup` | `lookup(map, key, default)` — Returns key value or fallback default if missing | `lookup(var.tags, "env", "dev")` |
| **Collection** | `element` | `element(list, index)` — Returns element at index; an index past the end **wraps around** (modulo length) instead of erroring; negative indexes count back from the end (TF 1.10+); an empty list is an error | `element(["a", "b"], 3)` $\rightarrow$ `"b"` |
| **Collection** | `merge` | `merge(map1, map2)` — Combines multiple maps into one (later keys overwrite earlier) | `merge(local.common_tags, { Tier = "db" })` |
| **Collection** | `concat` | `concat(list1, list2)` — Combines two or more lists into a single list | `concat(["10.0.1.0/24"], ["10.0.2.0/24"])` |
| **Collection** | `flatten` | `flatten(list_of_lists)` — Eliminates nested lists into a single flat list | `flatten([["a", "b"], ["c"]])` $\rightarrow$ `["a", "b", "c"]` |
| **Collection** | `distinct` | `distinct(list)` — Removes duplicate elements from a list preserving order | `distinct(["a", "b", "a"])` $\rightarrow$ `["a", "b"]` |
| **Collection** | `slice` | `slice(list, start, end)` — Returns half-open subset `[start, end)` | `slice(["a", "b", "c"], 0, 2)` $\rightarrow$ `["a", "b"]` |
| **Collection** | `zipmap` | `zipmap(keys_list, values_list)` — Constructs a map from a list of keys and values | `zipmap(["a", "b"], [1, 2])` $\rightarrow$ `{"a"=1, "b"=2}` |
| **Collection** | `toset` / `tolist` | Converts a list to an unordered set or vice versa | `for_each = toset(var.subnet_ids)` |
| **Filesystem** | `file` | `file(path)` — Reads UTF-8 file contents as a string (no template interpolation) | `user_data = file("${path.module}/init.sh")` |
| **Filesystem** | `templatefile` | `templatefile(path, vars_map)` — Reads file and renders `${...}` variables inside it | `templatefile("user_data.tftpl", { port = 80 })` |
| **Encoding** | `jsonencode` | `jsonencode(value)` — Serializes HCL object/map to valid JSON string | `policy = jsonencode({ Version = "2012-10-17" })` |
| **Encoding** | `jsondecode` | `jsondecode(string)` — Converts JSON text to the corresponding Terraform value | `cfg = jsondecode(file("${path.module}/config.json"))` (inside `locals`) |
| **Error Handling** | `can` | `can(expression)` — Evaluates expression; returns `false` on a dynamic evaluation error | `can(regex("^ami-", var.ami_id))` |
| **Error Handling** | `try` | `try(expr1, expr2)` — Returns the first expression that evaluates without error | `try(var.settings["port"], 8080)` |
| **IP Network** | `cidrsubnet` | `cidrsubnet(prefix, newbits, netnum)` — Calculates a subnet address | `cidrsubnet("10.0.0.0/16", 8, 2)` $\rightarrow$ `"10.0.2.0/24"` |
| **String** | `join` / `split` | `join(separator, list)` and `split(separator, string)` | `join(",", ["a", "b"])` $\rightarrow$ `"a,b"` |

> [!WARNING]
> **004 Exam Rule:** You **cannot define your own functions** in Terraform configuration. You can call only the **built-in** functions and, since Terraform 1.8, **provider-defined functions** that a provider ships, called with the `provider::<PROVIDER_LOCAL_NAME>::<FUNCTION>` syntax (e.g., `provider::aws::arn_parse(aws_iam_role.app.arn).account_id`). Use `terraform console` to experiment with any function.

### 3.4 Other Expressions You Must Recognize (`4e`)
- **Conditional:** `var.env == "prod" ? 3 : 1`
- **`for` expressions:** `[for s in var.names : upper(s)]` (tuple) and `{ for k, v in var.tags : k => lower(v) }` (object); add `if` to filter: `[for s in var.ports : s if s != 22]`.
- **String templates:** `"${var.app}-${terraform.workspace}"`, plus directives such as `%{ for name in var.names }${name}%{ endfor }` inside heredocs.

---

## 4. Resource Dependencies & Lifecycle Rules (`4f` — Expanded in 004!)

- **Implicit Dependency (Preferred):** Created automatically when Resource B references an attribute of Resource A (`subnet_id = aws_subnet.app.id`). Terraform creates A first, and destroys B before A.
- **Explicit Dependency (`depends_on`):** Use it only when a hidden dependency exists that no attribute reference expresses. For example, an application on an EC2 instance reads an S3 bucket at boot, and the instance profile only works after an `aws_iam_role_policy` is attached.
  - `depends_on` takes a list of **resource or module references** (not attribute expressions): `depends_on = [aws_iam_role_policy.s3_read]`.
  - It is valid on `resource`, `data`, `module` and `output` blocks.
  - **Side effect on data sources:** if a `data` block has `depends_on` and the dependency has pending changes, Terraform defers reading the data source until **apply** (`<= read` in the plan), so its values show as *(known after apply)*. Prefer attribute references so Terraform can read during planning whenever the inputs and dependencies permit it.
  - **Side effect on modules:** `depends_on` on a `module` block makes **every** object in that module depend on the listed objects. That is coarse and can create cycles, so use it sparingly.

```hcl
# aws_iam_role.app, aws_iam_instance_profile.app, aws_s3_bucket.assets and
# data.aws_ami.al2023 are declared elsewhere in the same configuration.
resource "aws_iam_role_policy" "s3_read" {
  name = "app-s3-read"
  role = aws_iam_role.app.id
  policy = jsonencode({
    Version   = "2012-10-17"
    Statement = [{ Effect = "Allow", Action = ["s3:GetObject"], Resource = "${aws_s3_bucket.assets.arn}/*" }]
  })
}

resource "aws_instance" "app" {
  ami                  = data.aws_ami.al2023.id
  instance_type        = "t3.micro"
  iam_instance_profile = aws_iam_instance_profile.app.name

  # Nothing in this block references the policy, but the app fails at boot without it
  depends_on = [aws_iam_role_policy.s3_read]
}
```

- **`lifecycle` Block Meta-Arguments:**
  - `create_before_destroy = true`: When a change forces replacement, Terraform creates the new object **first** and destroys the old one afterwards (plan symbol `+/-`). The default order is destroy-then-create (`-/+`).
    - **It propagates to dependencies:** if resource A has `create_before_destroy = true` and depends on resource B, Terraform enables it for B as well and stores that in state. Even an explicit `false` on B cannot override the inherited ordering.
    - The new and old objects exist at the same time, so arguments that must be unique (names, for example) need generated values such as `name_prefix`.
  - `prevent_destroy = true`: Causes Terraform to reject any plan that would destroy the resource. It protects only while the resource block (with this setting) remains in the configuration; deleting the block removes the protection.
  - `ignore_changes = [tags, ami]` (or `all`): Ignores differences in those arguments when planning updates. Use it when something outside Terraform legitimately changes an argument (for example, an autoscaler adjusting `desired_capacity`).
  - `replace_triggered_by = [aws_security_group.app.id]`: With the attribute reference shown, replacement is triggered by a change to that ID. A whole-resource reference instead reacts to a planned update or replacement of that resource. It accepts only references to managed resources. Wrap a plain value in a `terraform_data` resource if you need a value to trigger replacement.

---

## 5. Validate Configuration Using Custom Conditions (`4g` — NEW IN 004!)

Terraform 1.12 provides four custom condition mechanisms (variable `validation`, `precondition`, `postcondition`, and `check` blocks):

```hcl
# 1. Input Variable Validation
variable "ami_id" {
  type = string
  validation {
    condition     = startswith(var.ami_id, "ami-")
    error_message = "The ami_id must start with 'ami-'."
  }
}

data "aws_ami" "selected" {
  owners = ["self", "amazon"]
  filter {
    name   = "image-id"
    values = [var.ami_id]
  }
}

# 2. Resource Precondition & Postcondition (inside the lifecycle block)
resource "aws_instance" "app" {
  ami           = data.aws_ami.selected.id
  instance_type = "t3.micro"

  lifecycle {
    # Checked BEFORE Terraform plans/creates this resource
    precondition {
      condition     = data.aws_ami.selected.architecture == "x86_64"
      error_message = "Selected AMI must be x86_64 architecture."
    }

    # Checked AFTER Terraform knows the resource's attributes; 'self' refers to this resource
    postcondition {
      condition     = self.public_dns != ""
      error_message = "EC2 instance must be assigned a public DNS hostname."
    }
  }
}

# 3. Output precondition (written directly in the output block — no lifecycle, no postcondition)
output "app_url" {
  value = "https://${aws_instance.app.public_dns}"

  precondition {
    condition     = aws_instance.app.public_dns != ""
    error_message = "The instance has no public DNS name, so the URL would be unusable."
  }
}

# 4. 'check' Block (failures produce WARNINGS only; never halts plan or apply)
check "health_check" {
  data "http" "app_status" {
    url = "https://${aws_instance.app.public_dns}/healthz"
  }

  assert {
    condition     = data.http.app_status.status_code == 200
    error_message = "Application health endpoint did not return HTTP 200."
  }
}
```

> [!IMPORTANT]
> **Crucial 004 Exam Distinction:**
> - `validation`, `precondition`, and `postcondition` **halt execution with a hard error** when `condition` evaluates to `false`.
> - A `check` block (`assert`) **never halts or blocks `plan` or `apply`**—it prints a **Warning** so engineers are alerted to real-world health/compliance issues without breaking deployment pipelines. Errors from a data source **scoped inside** the `check` block are also downgraded to warnings.

| Mechanism | Where it lives | Can reference | Typical timing | On failure |
| :--- | :--- | :--- | :--- | :--- |
| `validation` | inside a `variable` block | the variable itself and, since TF 1.9, other variables, locals and data | during plan, or at apply if required values are unknown | error |
| `precondition` | `lifecycle` of a `resource`/`data` block, or directly in an `output` | any objects in the module (not `self`) | before the associated operation, once inputs are known | error |
| `postcondition` | `lifecycle` of a `resource`/`data` block | `self` plus other objects | after the object's attributes are known (plan or apply) | error; dependent resources don't proceed |
| `check` + `assert` | standalone top-level block | anything, including its own scoped `data` source | end of plan and apply | **warning only** |

- **Choosing between them:** guard an *input* → `validation`; guard an *assumption* before something is created → `precondition`; guarantee a *result* of something Terraform created or read → `postcondition`; monitor *ongoing* health without blocking runs → `check`.
- HCP Terraform **continuous validation** (part of health assessments) re-evaluates these checks on a schedule between runs (see Domain 8).

---

## 6. Sensitive Data, Vault, Ephemeral Values & Write-Only Arguments (`4h` — NEW IN 004!)

### 6.1 What `sensitive = true` Does — and Does Not Do
```hcl
variable "db_password" {
  type      = string
  sensitive = true
}

output "db_password" {
  value     = var.db_password
  sensitive = true # Required: a root output that exposes a sensitive value must be marked sensitive, or plan fails
}
```
- **Redaction only:** `plan`/`apply` output shows `(sensitive value)`, and listing all outputs with `terraform output` shows `db_password = <sensitive>`. But querying the output **by name** (`terraform output db_password`), `terraform output -raw db_password` and `terraform output -json` all print the **real value**. The value is also stored in **plaintext** in `terraform.tfstate` and in saved plan files.
- **Propagation:** any expression derived from a sensitive value is also sensitive. `sensitive(value)` marks a value sensitive; `nonsensitive(value)` removes the mark (only when you are sure the result reveals nothing secret).
- **Supplying secrets safely:** `TF_VAR_db_password` environment variables, or a `secret.tfvars` file that is excluded from Git and passed with `-var-file` — never a committed `terraform.tfvars`. In HCP Terraform, mark workspace/variable-set variables **Sensitive** (write-only in the UI/API).
- **Protect state:** because state still contains the secret, use an encrypted remote backend with restricted access (HCP Terraform encrypts state at rest).

### 6.2 Injecting Secrets from HashiCorp Vault
The Vault provider lets Terraform **read** secrets from Vault at run time instead of keeping them in variables or code. Vault can even mint **short-lived dynamic credentials** (for example, AWS keys with a 15-minute TTL) for the run.
- A **`data` source** such as `data "vault_kv_secret_v2"` works, but the values it reads are saved in **state**. With dynamic credentials this matters less, because they expire soon after the run.
- An **`ephemeral` resource** such as `ephemeral "vault_kv_secret_v2"` (TF 1.10+) reads the same secret **without** saving it in plan or state:
```hcl
terraform {
  required_providers {
    vault      = { source = "hashicorp/vault" }
    postgresql = { source = "cyrilgdn/postgresql" } # community provider: must be declared explicitly
  }
}

ephemeral "vault_kv_secret_v2" "db" {
  mount = "kv"
  name  = "prod/postgres"
}

provider "postgresql" {
  host     = "db.prod.internal"
  username = "terraform"
  password = ephemeral.vault_kv_secret_v2.db.data["password"] # provider blocks are an ephemeral context
}
```

### 6.3 Ephemeral Values (`ephemeral = true` & `ephemeral` Blocks — TF 1.10+)
Ephemeral values exist only in memory during a Terraform run and are **never written to plan or state files**:
1. **Ephemeral input variables:**
   ```hcl
   variable "session_token" {
     type      = string
     ephemeral = true # Never written to state or to a saved plan file
   }
   ```
   Because a saved plan does not contain ephemeral values, you must supply the variable **again** when running `terraform apply tfplan`.
2. **Ephemeral outputs** (`ephemeral = true` on an `output`) pass ephemeral values from a **child module** to its parent. They are **not allowed in the root module**: Terraform fails with "Ephemeral outputs are not allowed in context of a root module".
3. **Ephemeral resources (`ephemeral "<TYPE>" "<NAME>"`)** fetch or generate a value for the duration of the run — for example `ephemeral "random_password"`, `ephemeral "aws_secretsmanager_secret_version"` or `ephemeral "vault_kv_secret_v2"`. Reference them as `ephemeral.<TYPE>.<NAME>.<ATTRIBUTE>`.
4. **Where ephemeral values may be used (ephemeral contexts):** other ephemeral variables, ephemeral outputs, `locals` (a local that references an ephemeral value becomes ephemeral), ephemeral resources, `provider` blocks, `provisioner` and `connection` blocks, and **write-only arguments**. Using one in a normal resource argument is an error.

### 6.4 Write-Only Arguments (TF 1.11+)
Managed resources normally persist all arguments in state. A **write-only argument** accepts an ephemeral (or regular) value, passes it to the provider, and is **always stored as `null` in state and plan**. Providers name them with a `_wo` suffix by convention (for example, `password_wo` on `aws_db_instance`). Terraform cannot tell whether a value it never stores has changed, so it sends write-only values on every operation. Providers often expose a separate version argument that Terraform stores. For `aws_db_instance.password_wo`, increment `password_wo_version` to request a password update. Consult the provider schema for its mechanism.

HashiCorp's documented pattern generates a password ephemerally, stores it in AWS Secrets Manager through a write-only argument, reads it back ephemerally, and hands it to the database. No copy of the password ever reaches plan or state:
```hcl
ephemeral "random_password" "db_password" {
  length           = 16
  override_special = "!#$%&*()-_=+[]{}<>:?"
}

resource "aws_secretsmanager_secret" "db_password" {
  name = "prod/postgres/master"
}

resource "aws_secretsmanager_secret_version" "db_password" {
  secret_id                = aws_secretsmanager_secret.db_password.id
  secret_string_wo         = ephemeral.random_password.db_password.result
  secret_string_wo_version = 1
}

ephemeral "aws_secretsmanager_secret_version" "db_password" {
  secret_id  = aws_secretsmanager_secret_version.db_password.secret_id
  version_id = aws_secretsmanager_secret_version.db_password.version_id
}

resource "aws_db_instance" "main" {
  identifier          = "prod-db"
  engine              = "postgres"
  instance_class      = "db.t3.micro"
  allocated_storage   = 20
  username            = "dbadmin"
  skip_final_snapshot = true
  password_wo         = ephemeral.aws_secretsmanager_secret_version.db_password.secret_string
  password_wo_version = aws_secretsmanager_secret_version.db_password.secret_string_wo_version
}
```
- Storing the generated value matters: an ephemeral `random_password` produces a **new** value on every run. If you fed it straight into `password_wo`, nobody could ever retrieve the database password.
- **To rotate:** bump `secret_string_wo_version` (1 → 2). A new password is written to Secrets Manager, and because `password_wo_version` follows that value, the database receives the new password in the same apply.

| Technique | Shown in CLI output? | In saved plan file? | In state? |
| :--- | :--- | :--- | :--- |
| `sensitive = true` variable/output | Redacted in normal output displays | Can contain the value | Contains it when persisted, e.g. a root output |
| `ephemeral = true` variable / ephemeral resource | Mark secret inputs `sensitive` as well for CLI redaction | No | No |
| Write-only argument (`*_wo`) | Not displayed | No (null) | No (null); a separate version argument may be stored |

---

## 7. Provisioners and `terraform_data` (`4a`, `4f`)

The following provisioner examples are optional operations background. The 004 content list focuses on resource and data blocks and their dependencies.

### 7.1 Provisioner Types
Provisioners execute scripts on a local or remote machine to bootstrap or configure a resource:
1. **`local-exec`:** Runs a local command on the machine executing Terraform (e.g., triggering an Ansible playbook or writing an endpoint to a local file).
2. **`remote-exec`:** Runs commands on the remote instance over SSH or WinRM via a nested `connection` block.
3. **`file`:** Copies files or directories from the local machine executing Terraform to the newly provisioned remote machine.

This example assumes a regional Ubuntu AMI, a subnet reachable from the runner, and a security group allowing SSH from that runner. Load the private key for the named EC2 key pair into the local SSH agent, and supply the trusted SSH host key or host-signing CA. The guest needs access to its package repositories.

```hcl
variable "ssh_lab" {
  type = object({
    ubuntu_ami        = string
    subnet_id         = string
    security_group_id = string
    key_pair_name     = string
    trusted_host_key  = string
  })
}

resource "aws_instance" "web" {
  ami                    = var.ssh_lab.ubuntu_ami
  subnet_id              = var.ssh_lab.subnet_id
  vpc_security_group_ids = [var.ssh_lab.security_group_id]
  key_name               = var.ssh_lab.key_pair_name
  instance_type          = "t3.micro"

  # Creation-time provisioner (default)
  provisioner "remote-exec" {
    inline = [
      "sudo apt-get update",
      "sudo apt-get install -y nginx"
    ]

    connection {
      type     = "ssh"
      user     = "ubuntu"
      agent    = true
      host_key = var.ssh_lab.trusted_host_key
      host     = self.private_ip
    }
  }

  # Destroy-time provisioner: Runs BEFORE the instance is terminated
  provisioner "local-exec" {
    when    = destroy
    command = "echo 'Decommissioning instance ${self.id}' >> deregister.log"
  }
}
```

### 7.2 Provisioner Execution Timing & Failure Handling
- **Creation-Time (Default):** Runs immediately after the resource is created in the cloud.
  - If a creation-time provisioner fails and `on_failure = fail` (the default), Terraform raises an error, halts, and **marks the resource as tainted (degraded) in state**. On the next apply, Terraform destroys and recreates the resource!
  - If `on_failure = continue`, Terraform logs the error and continues managing the resource normally.
- **Destroy-Time (`when = destroy`):** Runs *before* the resource is destroyed. If it fails, Terraform halts and the resource **is not destroyed**, allowing operators to resolve issues safely.

### 7.3 Why Provisioners Are a Measure of Last Resort
HashiCorp explicitly warns that provisioners should be used **only as a last resort** because:
1. They break Terraform's declarative model by introducing imperative procedural shell scripts.
2. Terraform cannot model the effects of arbitrary scripts or plan how to reconcile them.
3. Remote and file provisioners require connectivity and credentials to the guest.
4. **Preferred Alternatives:** Cloud-init (`user_data`), pre-baked Golden Images (Packer), or container orchestrators (Kubernetes / ECS).

### 7.4 The `terraform_data` Resource (TF 1.4+)
- **Built-in Resource:** Requires no provider declarations. Replaces the legacy `null_resource`.
- **Primary Use Case:** Managing arbitrary values in state and triggering provisioners or replacements via `triggers_replace`:
  ```hcl
  resource "terraform_data" "bootstrap" {
    triggers_replace = [
      aws_instance.web.id,
      filemd5("${path.module}/bootstrap.sh")
    ]

    provisioner "local-exec" {
      command = "bash ${path.module}/bootstrap.sh ${aws_instance.web.public_ip}"
    }
  }
  ```

---

## 8. Exam-Critical Details (Verified on the Terraform CLI)

- Some data sources compute a value locally. For example, `data.aws_iam_policy_document.access.json` returns policy text; producing that text does not create or attach an IAM policy. A managed object and a data source with the same local name have separate addresses (`aws_vpc.shared` and `data.aws_vpc.shared`).
- A reference through a local value still carries the underlying dependency. If `local.network_id` is defined as `terraform_data.network.id`, an input that uses that local value depends on the network ID.
- On conversion to an object type, Terraform discards additional attributes. Passing `{ name = "edge", zone = "east" }` to `object({ name = string })` exposes only `name` inside the module.
- Use public, plan-time identifiers for `for_each` and look up sensitive payloads separately by key. Instance keys appear in addresses and must be suitable for display.
- If a postcondition depends on an apply-time result, Terraform may already have created the object when the condition fails. The failure stops dependent operations and leaves completed actions in place. An output precondition runs before Terraform saves the new output value.

### 8.1 Variables: `nullable`, `optional()` and Precedence (`4c`, `4d`)

```hcl
variable "port" {
  type     = number
  default  = 8080
  nullable = false # a caller that passes null gets 8080 instead of null
}

variable "disk" {
  type = object({
    name = string
    size = optional(number, 50) # omitted → 50; optional(number) alone → null
  })
}
```

- Variables are **nullable by default**: a caller that explicitly passes `null` gets `null`. The default applies only when the argument is omitted, unless the variable sets `nullable = false`.
- Precedence, from lowest to highest:
  1. The default in the variable block
  2. `TF_VAR_` environment variables
  3. `terraform.tfvars`, then `terraform.tfvars.json`
  4. `*.auto.tfvars` and `*.auto.tfvars.json`, in lexical order of file name (the last file wins)
  5. `-var` and `-var-file`, in command-line order (the last one wins)
- `TF_VAR_` environment variables set only **root module** variables. Child modules receive values only through their `module` block.

### 8.2 Expressions That Trip People Up (`4b`, `4e`)

Resource `for_each` keys must be known when Terraform plans and suitable for display in instance addresses. A map can have apply-time values if its keys are already known.

| Need | Works | Fails, and why |
|---|---|---|
| Map value with a fallback | `lookup(var.amis, var.region, "ami-0default")` or `try(var.amis[var.region], "ami-0default")` | `var.amis[var.region]` fails with `Invalid index` when the key is missing, and `coalesce()` can't catch that |
| List of IDs from a `for_each` resource | `[for i in aws_instance.web : i.id]` or `values(aws_instance.web)[*].id` | `aws_instance.web[*].id` fails with `Unsupported attribute`: a splat treats a map as a single element |
| Group values that share a key | `{ for u in var.users : u.team => u.name... }` | Without `...`, Terraform fails with `Duplicate object key`, and `merge()` keeps only the last value |
| Create a resource conditionally | `count = var.env == "prod" ? 1 : 0` | `for_each` needs a map or a set of strings, and there is no `enabled` meta-argument |
| Pair `count` resources by position | `aws_instance.web[count.index].id` | `aws_instance.web.id[count.index]` fails because you must index the list first, then read the attribute |

- **A resource can't refer to itself.** `tags = { Name = "web-${aws_instance.web.id}" }` inside `aws_instance.web` fails at plan with `Self-referential block` (`validate` doesn't catch it). `self` exists only in provisioners, `connection` blocks and postconditions.
- **Cycles** (`Error: Cycle: aws_security_group.db, aws_security_group.app`) occur when objects depend on each other, for example two security groups whose inline rules reference each other. Fix the cycle by moving the rules into separate rule resources that depend on both groups. Neither `depends_on` nor `-target` breaks a cycle.
- **`depends_on` next to a reference is redundant (`4f`).** The reference already orders the two resources. Keep `depends_on` for hidden dependencies, including on `module` blocks whose code you can't change.
- **Destroy order** is the dependency graph in reverse: dependents go first, and objects that don't depend on each other are destroyed in parallel (10 operations at a time by default, set with `-parallelism`). Block order in files never matters.

### 8.3 Custom Conditions: Choosing the Right Construct (`4g`)

| Construct | Where it goes | Can use `self`? | When it is checked | Result on failure |
|---|---|---|---|---|
| `validation` | `variable` blocks only | No (it may reference other variables and objects since 1.9) | When inputs are known during plan or apply | Error |
| `precondition` | `lifecycle` of resources and data sources; directly inside `output` blocks | No (`Invalid "self" reference`) | Before the object is planned or applied | Error, reported against that object |
| `postcondition` | `lifecycle` of resources and data sources | Yes | After the object is planned or applied | Error |
| `check` block with `assert` (plus an optional scoped data source) | Top level of a module | No | At the end of plan and apply | **Warning only**; it never blocks |

- `output` blocks support `precondition` directly in the block. They have no `lifecycle` block and no `postcondition` (`Postconditions are not allowed`).
- Without capture groups, `regex()` returns the matched string. Unnamed capture groups produce a sequence, and named groups produce an object keyed by group name. It never returns a boolean, and raises an error when there is no match. A bare match such as `regex("^ami-", var.ami_id)` fails as a boolean condition even on a matching AMI string (`Invalid variable validation result`). Use `condition = can(regex("^ami-", var.ami_id))` or `startswith(var.ami_id, "ami-")`.
- To fail the plan *against a consuming resource* when a looked-up value is wrong (for example, an AMI with the wrong architecture), put a `precondition` in that resource's `lifecycle` block that references the data source.

### 8.4 Sensitive and Ephemeral Values (`4h`)

- A root output that derives from a sensitive value must set `sensitive = true`, or the plan fails with `Output refers to sensitive values`. The value is still stored in state in plaintext, and `terraform output -raw` or `-json` prints it. `nonsensitive()` removes the redaction, so use it only for values that are truly not secret.
- Ephemeral values are allowed in:
  - write-only arguments, such as `password_wo`. Its separate version number is a normal, persisted argument
  - `provider` blocks
  - provisioner and `connection` blocks
  - locals
  - ephemeral variables
  - ephemeral outputs of child modules
  - other ephemeral resources
- Anything derived from an ephemeral value is also ephemeral, even `sha256(var.session_token)`. In a normal argument it fails with `Invalid use of ephemeral value`. A root output can't take it (`Ephemeral value not allowed`), and a root output can't be declared ephemeral (`Ephemeral outputs are not allowed in context of a root module`).
- `ephemeral "vault_kv_secret_v2"` reads a secret from Vault on each run without storing it. Pass its `data["password"]` to a write-only argument or to a provider block, never to a normal argument.
- **Vault without a stored token in HCP Terraform:** use dynamic provider credentials. Set `TFC_VAULT_PROVIDER_AUTH = true`, `TFC_VAULT_ADDR` and `TFC_VAULT_RUN_ROLE` on the workspace. Each run exchanges a signed workload identity token for a short-lived Vault token through Vault's JWT auth method.

### 8.5 Data-Source Ownership (`4a`) and Optional Provisioner Reference

- A failed **creation-time** provisioner (with the default `on_failure = fail`) marks the resource **tainted**, so the next apply replaces it.
- A failed **destroy-time** provisioner returns an error, and Terraform runs it again on the next apply, so write destroy provisioners to be safe to run more than once.
- Destroy-time provisioners **don't run** when:
  - the resource sets `create_before_destroy = true`
  - the resource is tainted
  - the whole `resource` block has been deleted from the configuration, because the provisioner disappeared with it
- Replacing a `resource` block with a `data` block for the same object (for example, to hand a VPC over to another team) makes Terraform plan to **destroy** the managed object, because its address is still in state. Pair the change with a `removed` block setting `from = aws_vpc.shared` and `lifecycle { destroy = false }`, or run `terraform state rm`.
