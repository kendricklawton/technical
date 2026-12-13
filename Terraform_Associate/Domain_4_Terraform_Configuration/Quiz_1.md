# Domain 4 — Quiz 1: Terraform Configuration

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 20 exam-style questions (12 multiple choice · 4 multiple answer · 4 true/false) · about 1 minute each · answers hidden · full distractor analysis

---

### Question 1 (Objective 4a)

Another team manages a shared VPC, tagged `Name = shared-prod`, in its own state. Your configuration must launch instances into that VPC, must never be able to modify or destroy it, and cannot read the other team's state.

**Which block should your configuration use to get the VPC's ID?**

- **A.** `resource "aws_vpc" "shared"` with the same CIDR block and tags
- **B.** `data "aws_vpc" "shared"` filtered by `tags = { Name = "shared-prod" }`
- **C.** An `import` block for the VPC plus a matching `resource "aws_vpc"` block
- **D.** A `terraform_remote_state` data source that reads the other team's outputs

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What is the difference between a `data` block and a `resource` block? A `resource` block declares an object that this configuration owns, so Terraform creates, updates, and destroys it. A `data` block only reads an existing object through the provider's API, so your configuration has nothing to modify or destroy. The lookup calls the EC2 API, not the other team's state, so both requirements hold. Instances reference it as `data.aws_vpc.shared.id`.

#### Distractor Analysis
- **Why A is incorrect**: Terraform never matches existing objects by their attributes. A new `resource` block plans to create a second VPC.
- **Why C is incorrect**: Importing gives your state ownership of the VPC, so your plans could change or destroy it, and two states would then manage one object.
- **Why D is incorrect**: `terraform_remote_state` reads the other team's state snapshot, which your configuration is not allowed to access.
</details>

---

### Question 2 (Objective 4b)

A root module calls `module "app"`. Inside the child module, `aws_instance.web` uses `count = 2`. The root module declares:

```hcl
output "first_web_ip" {
  value = module.app.aws_instance.web[0].private_ip
}
```

`terraform validate` fails with `Unsupported attribute`.

**How should the root module get the IP address?**

- **A.** Quote the reference as a string so that Terraform resolves it like a CLI address
- **B.** Add `depends_on = [module.app]` to the root output
- **C.** Read it from the root module's own state with `terraform_remote_state`
- **D.** Declare an output in the child module and reference it as `module.app.<output_name>`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Why can `terraform state show 'module.app.aws_instance.web[0]'` find the instance when this expression cannot? That string is a resource *address*, the syntax CLI commands use. In an expression, `module.app` is an object that contains only the child module's output values. Modules are encapsulated, so their resources are not reachable from the parent. Add `output "web_ips" { value = aws_instance.web[*].private_ip }` to the child and use `module.app.web_ips[0]`.

#### Distractor Analysis
- **Why A is incorrect**: A quoted string is a literal. Terraform never parses addresses out of strings.
- **Why B is incorrect**: `depends_on` changes ordering only. It never widens what an expression can reference.
- **Why C is incorrect**: `terraform_remote_state` exposes root-module outputs only, and reading your own state this way is circular.
</details>

---

### Question 3 (Objective 4c)

`var.region` is set in all of these places:

- environment variable: `TF_VAR_region=us-east-2`
- `terraform.tfvars`: `region = "us-east-1"`
- `20-team.auto.tfvars`: `region = "eu-central-1"`
- `dr.tfvars`: `region = "eu-west-1"`

The command is `terraform plan -var="region=ap-southeast-2" -var-file=dr.tfvars`.

**Which value does `var.region` take?**

- **A.** `eu-west-1`
- **B.** `ap-southeast-2`
- **C.** `eu-central-1`
- **D.** `us-east-2`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
In what order does Terraform load values? Later sources override earlier ones: environment variables, then `terraform.tfvars`, then `terraform.tfvars.json`, then `*.auto.tfvars` files in lexical order of their names, and finally the `-var` and `-var-file` options in the order you typed them. Both options belong to that last tier, so the right-most one, `-var-file=dr.tfvars`, wins. Swapping the two flags would produce `ap-southeast-2`.

#### Distractor Analysis
- **Why B is incorrect**: `-var` and `-var-file` share one precedence tier and are applied in command-line order. Neither type beats the other.
- **Why C is incorrect**: `*.auto.tfvars` files load before any command-line option.
- **Why D is incorrect**: `TF_VAR_` environment variables have the lowest precedence of these sources.
</details>

---

### Question 4 (Objective 4c)

**True or False:** After an apply, `terraform output vpc_id` can print an output named `vpc_id` that is declared only inside a child module.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
Which outputs does `terraform output` read? Only the root module's, as recorded in state. A child module's outputs are values for its caller, available as `module.network.vpc_id`. To expose one to the CLI or a script, re-export it from the root with `output "vpc_id" { value = module.network.vpc_id }` and apply. After that, `terraform output -raw vpc_id` prints the ID.

#### Distractor Analysis
- **Why A (True) is incorrect**: The command fails with `Output "vpc_id" not found`. Neither `-json` nor a module address changes that, because only root outputs are available.
</details>

---

### Question 5 (Objective 4d)

A module declares:

```hcl
variable "services" {
  type = map(object({
    port     = number
    replicas = optional(number, 2)
    public   = optional(bool, false)
  }))
}

output "public_services" {
  value = [for name, svc in var.services : name if svc.public]
}

output "total_replicas" {
  value = sum([for svc in values(var.services) : svc.replicas])
}
```

The caller passes:

```hcl
services = {
  api    = { port = 8080 }
  web    = { port = 443, public = true }
  worker = { port = 9000, replicas = 5 }
}
```

**Which values do the outputs show?**

- **A.** `public_services = ["web"]` and an error for `total_replicas`, because `replicas` is null for two services
- **B.** `public_services = ["web"]` and `total_replicas = 5`
- **C.** `public_services = ["web"]` and `total_replicas = 9`
- **D.** No values, because `api` omits attributes that the object type requires

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
What does `optional(number, 2)` do when the caller leaves the attribute out? It makes the attribute optional and fills in the default during type conversion. After conversion, `api` is `{ port = 8080, replicas = 2, public = false }`, `web` has `replicas = 2`, and `worker` keeps `replicas = 5`. The `if` clause keeps only `web`, and `sum([2, 2, 5])` is `9`.

#### Distractor Analysis
- **Why A is incorrect**: An optional attribute is null only when no default is declared. Here the default `2` is filled in.
- **Why B is incorrect**: After conversion every element has a `replicas` value, so all three are summed.
- **Why D is incorrect**: `optional()` exists precisely so that callers may omit those attributes.
</details>

---

### Question 6 (Objective 4d)

A module must accept this value:

```hcl
alarm_rules = {
  cpu    = { threshold = 80, actions = ["arn:aws:sns:us-east-1:210987654321:ops-alerts"] }
  memory = { threshold = 75, actions = [] }
}
```

**Which type constraint accepts the value and supports `var.alarm_rules["cpu"].actions[0]`?**

- **A.** `map(map(string))`
- **B.** `map(object({ threshold = number, actions = list(string) }))`
- **C.** `object({ threshold = number, actions = list(string) })`
- **D.** `list(object({ threshold = number, actions = list(string) }))`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which part of the value has arbitrary keys, and which part has named fields? The top level has arbitrary keys (`cpu`, `memory`) that all hold the same shape, which makes it a map. Each element has fixed attributes of different types, a number and a list, which makes it an object. So the constraint is a map of objects, and `["cpu"].actions[0]` walks a map key, then an attribute, then a list index.

#### Distractor Analysis
- **Why A is incorrect**: `actions` is a list, and a list cannot convert to `string`.
- **Why C is incorrect**: This describes a single rule. The top-level value has no `threshold` or `actions` attributes.
- **Why D is incorrect**: A map with named keys cannot convert to a list.
</details>

---

### Question 7 (Objective 4e)

A configuration manages developer IAM users:

```hcl
variable "developers" {
  type    = list(string)
  default = ["amara", "bo", "chen", "dmitri"]
}

resource "aws_iam_user" "dev" {
  count = length(var.developers)
  name  = var.developers[count.index]
}
```

When `bo` is removed from the list, the plan renames two users in place and destroys a third.

**Which TWO statements explain or fix this? (Select TWO)**

- **A.** Setting `name = element(var.developers, count.index)` stops the shift
- **B.** `for_each = { for i, n in var.developers : i => n }` keys each user by name
- **C.** `count` identifies instances by position, so later elements move to new indexes
- **D.** `for_each = toset(var.developers)` with `name = each.key` keys each user by name
- **E.** `lifecycle { ignore_changes = [name] }` makes the removal affect only `bo`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: C, D**

#### Explanation
What identifies each instance? With `count`, the identity is the position (`dev[1]`), so removing an element shifts every later element onto a different instance. With `for_each` over a set of names, the identity is the name itself (`dev["chen"]`), so removing `bo` removes only `dev["bo"]`. To migrate without recreating anyone, add `moved` blocks such as `from = aws_iam_user.dev[2]` and `to = aws_iam_user.dev["chen"]`.

#### Distractor Analysis
- **Why A is incorrect**: `element(list, count.index)` is still positional, so the same shift occurs.
- **Why B is incorrect**: The keys of that map are the list indexes, so removing `bo` shifts names across keys exactly as `count` did.
- **Why E is incorrect**: `ignore_changes` stops the renames, but the list is shorter, so the last instance (Dmitri's user) is destroyed while `bo`'s user survives.
</details>

---

### Question 8 (Objective 4e)

A security group needs one `ingress` block per element of this variable:

```hcl
variable "ingress_rules" {
  type = list(object({
    port        = number
    cidr_blocks = list(string)
  }))
}

resource "aws_security_group" "web" {
  name = "web-sg"

  dynamic "ingress" {
    for_each = var.ingress_rules
    content {
      from_port   = _____
      to_port     = _____
      protocol    = "tcp"
      cidr_blocks = _____
    }
  }
}
```

**Which expressions complete the `content` block, in order?**

- **A.** `ingress.value.port`, `ingress.value.port`, `ingress.value.cidr_blocks`
- **B.** `each.value.port`, `each.value.port`, `each.value.cidr_blocks`
- **C.** `ingress.key.port`, `ingress.key.port`, `ingress.key.cidr_blocks`
- **D.** `var.ingress_rules.port`, `var.ingress_rules.port`, `var.ingress_rules.cidr_blocks`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What names the iterator inside a `dynamic` block? The block's label, which is the nested block type being generated (`ingress`). Unless you set `iterator`, the temporary variable takes the same name: `ingress.value` is the current element, and `ingress.key` is its index for a list or its key for a map.

#### Distractor Analysis
- **Why B is incorrect**: `each` exists only in a resource or module that uses `for_each`. The resource itself has no `for_each`, so `each` is not in scope.
- **Why C is incorrect**: For a list, `ingress.key` is the numeric index, which has no attributes.
- **Why D is incorrect**: `var.ingress_rules` is the whole list, which has no `port` attribute.
</details>

---

### Question 9 (Objective 4e)

```hcl
resource "aws_instance" "bastion" {
  count         = var.enable_bastion ? 1 : 0
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t3.micro"
}
```

A root output must return the bastion's public IP as a string when the bastion exists and `null` when it does not. It must never raise an error or return a list.

**Which `value` expression meets the requirement?**

- **A.** `aws_instance.bastion[0].public_ip`
- **B.** `aws_instance.bastion.public_ip`
- **C.** `try(aws_instance.bastion[*].public_ip, null)`
- **D.** `one(aws_instance.bastion[*].public_ip)`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What shape does the splat expression produce? A list with zero or one elements. `one()` converts that into exactly what the output needs: `null` for an empty list and the element itself for a one-element list. It raises an error only if the list has more than one element, which `count` rules out here.

#### Distractor Analysis
- **Why A is incorrect**: When `count` is `0`, there is no instance to index, so the expression fails with `Invalid index`.
- **Why B is incorrect**: A resource that uses `count` must be referenced by instance, so Terraform reports a missing resource instance key.
- **Why C is incorrect**: The splat never errors, so `try()` always returns its first argument, which is a list (`[]` or a one-element list).
</details>

---

### Question 10 (Objective 4f)

An instance's `user_data` script downloads a bundle from S3 at first boot. The S3 permission comes from `aws_iam_role_policy.s3_read`, which no argument of the instance or its instance profile references. Sometimes the script fails with `AccessDenied`.

**Which change makes Terraform finish creating the policy before it creates the instance?**

- **A.** Add `depends_on = [aws_instance.app]` to the policy
- **B.** Move the policy block above the instance block
- **C.** Add `depends_on = [aws_iam_role_policy.s3_read]` to the instance
- **D.** Add `create_before_destroy = true` to the policy's `lifecycle` block

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Why can't Terraform infer this dependency? The instance needs the policy's effect at boot, but no expression references the policy, so the graph has no edge between them and Terraform may create both at once. `depends_on` declares that hidden dependency explicitly, on the resource that needs the other to exist first. Use it only for hidden dependencies, because it makes plans more conservative.

#### Distractor Analysis
- **Why A is incorrect**: This reverses the edge. The policy would wait for the instance, so the instance would still boot without the permission.
- **Why B is incorrect**: Block order has no effect on the dependency graph.
- **Why D is incorrect**: `create_before_destroy` changes the order of a replacement. It creates no ordering edge during the initial create.
</details>

---

### Question 11 (Objective 4f)

```hcl
resource "aws_security_group" "app" {
  name_prefix = "app-"
  vpc_id      = var.vpc_id

  lifecycle {
    create_before_destroy = false
  }
}

resource "aws_launch_template" "app" {
  name_prefix            = "app-"
  image_id               = var.ami_id
  vpc_security_group_ids = [aws_security_group.app.id]

  lifecycle {
    create_before_destroy = true
  }
}
```

**True or False:** When a change to `var.vpc_id` forces the security group to be replaced, Terraform creates the new group before destroying the old one, even though the group sets `create_before_destroy = false`.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
Why doesn't the explicit `false` win? When a resource uses `create_before_destroy`, Terraform applies the same behaviour to every resource it depends on and records that in state. Destroying the dependency first while the dependent keeps the "create first" order would create a cycle in the graph. The plan shows the group as `+/-` (create the replacement, then destroy the old one) without raising an error, and `name_prefix` lets the old and new groups exist side by side.

#### Distractor Analysis
- **Why B (False) is incorrect**: You cannot override the propagated behaviour with `false`, so the old group is not destroyed first.
</details>

---

### Question 12 (Objective 4g)

In Terraform 1.12, `var.instance_count` must be at least 2 when `var.environment` is `"prod"`. Both values are supplied by the caller. An invalid combination must fail planning with the error attached to `instance_count`.

**Which construct meets the requirement?**

- **A.** A `check` block with an `assert` that tests both variables
- **B.** A `validation` block in `variable "instance_count"` that also references `var.environment`
- **C.** A `precondition` in the `lifecycle` block of the instance resource
- **D.** A `precondition` on an output that uses the instance count

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which custom condition is evaluated first, and where is its error attached? Variable validation runs as soon as the values are known, and a failure points at the variable (`Invalid value for variable`, followed by your `error_message`). Since Terraform 1.9, a validation condition may refer to other input variables, so the rule can be `var.environment != "prod" || var.instance_count >= 2`.

#### Distractor Analysis
- **Why A is incorrect**: A failed `check` assertion is only a warning. It never rejects the input.
- **Why C is incorrect**: A resource precondition fails while that resource is planned, so the error is attached to the resource.
- **Why D is incorrect**: An output precondition is evaluated with the output and reports against the output.
</details>

---

### Question 13 (Objective 4g)

**Which TWO statements about `check` blocks are true? (Select TWO)**

- **A.** A failed `assert` stops the apply before any resources change
- **B.** `check` blocks are evaluated only when you run `terraform validate`
- **C.** A failed `assert` blocks the resources that depend on the `check` block
- **D.** Errors from a data source scoped inside a `check` block are reported as warnings
- **E.** A failed `assert` is reported as a warning, and the plan or apply continues

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: D, E**

#### Explanation
Which custom condition never blocks a run? Only `check` blocks. They are evaluated as the last step of plan and apply, and a failed `assert` produces a warning. A data source nested inside the block, such as a `data "http"` call to a health endpoint, also has its errors reported as warnings. With health assessments enabled, HCP Terraform evaluates the same checks on a schedule.

#### Distractor Analysis
- **Why A is incorrect**: That describes a failed precondition or postcondition. A failed `check` never stops the run.
- **Why B is incorrect**: Checks run as part of `plan` and `apply`.
- **Why C is incorrect**: Nothing can depend on a `check` block, and its result never blocks other resources.
</details>

---

### Question 14 (Objective 4h)

A root module has a public set `var.service_names` and a sensitive map `var.passwords` keyed by those names. One resource instance is needed per service.

**Which TWO statements are true? (Select TWO)**

- **A.** Marking a related output `sensitive = true` makes `for_each = var.passwords` valid
- **B.** `for_each = var.passwords` fails, because sensitive values cannot be used in `for_each`
- **C.** `for_each = var.service_names` with `var.passwords[each.key]` keeps the passwords sensitive
- **D.** `for_each = toset(values(var.passwords))` keys each instance by its service name
- **E.** `for_each = nonsensitive(var.passwords)` keeps each password sensitive in `each.value`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: B, C**

#### Explanation
Which value identifies each instance? The `for_each` key becomes part of the resource address, which Terraform displays everywhere, so it rejects sensitive values with `Invalid for_each argument`. Iterating over the public names keeps the addresses readable. A lookup such as `var.passwords[each.key]` returns a value that is still sensitive, so the password stays redacted where it is used.

#### Distractor Analysis
- **Why A is incorrect**: Output settings do not change how Terraform evaluates instance keys.
- **Why D is incorrect**: The values are the passwords, so instances would be keyed by their secrets, and the collection is still sensitive.
- **Why E is incorrect**: `nonsensitive()` removes the sensitive marking from the whole map, so `each.value` is no longer sensitive.
</details>

---

### Question 15 (Objective 4h)

```hcl
ephemeral "aws_secretsmanager_secret_version" "db" {
  secret_id = "prod/orders/db-master"
}

resource "aws_db_instance" "orders" {
  identifier          = "orders-prod"
  engine              = "postgres"
  instance_class      = "db.r7g.large"
  allocated_storage   = 100
  username            = "orders_admin"
  password_wo         = ephemeral.aws_secretsmanager_secret_version.db.secret_string
  password_wo_version = 3
}
```

The current version of the secret now holds a new password, but `terraform plan` reports `No changes`.

**Which change makes Terraform send the new password without replacing the database?**

- **A.** Increment `password_wo_version` to 4 and apply
- **B.** Run `terraform apply -refresh-only`
- **C.** Run `terraform apply -replace=aws_db_instance.orders`
- **D.** Pin the ephemeral resource to the new secret version, leaving `password_wo_version` at 3

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Why does the plan show no changes? Write-only values are never stored, so Terraform has nothing to compare the new password against. The AWS provider pairs `password_wo` with `password_wo_version`, a normal argument that is stored in state. Incrementing it produces a visible diff (`3 -> 4`). When the provider applies that update, it sends the current `password_wo` value to RDS and changes the password in place.

#### Distractor Analysis
- **Why B is incorrect**: A refresh-only apply only updates state. Write-only values are always stored as null, so there is nothing to refresh.
- **Why C is incorrect**: Replacement destroys and recreates the production database, which is exactly what must be avoided.
- **Why D is incorrect**: Pinning the version only changes which password is read. The database resource still has no stored change that triggers sending it.
</details>

---

### Question 16 (Objective 4h)

```hcl
data "vault_kv_secret_v2" "github" {
  mount = "kv"
  name  = "ci/github"
}

provider "github" {
  owner = "acme-platform"
  token = data.vault_kv_secret_v2.github.data["token"]
}
```

A state audit finds the token in plain text. The token must still configure the provider but must never be stored in state or plan files.

**Which change meets the requirement?**

- **A.** Wrap the provider argument in `sensitive()`
- **B.** Add a root output for the token with `ephemeral = true`
- **C.** Replace the data source with an `ephemeral "vault_kv_secret_v2"` block
- **D.** Move the data source into a child module with a `sensitive` output

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Why is the token in state at all? Everything a data source returns is saved in state, including secrets. The `vault_kv_secret_v2` ephemeral resource takes the same `mount` and `name` arguments and returns the same `data` map, but Terraform reads it fresh during each run and never persists it. A `provider` block is one of the places that may use an ephemeral value, as `ephemeral.vault_kv_secret_v2.github.data["token"]`.

#### Distractor Analysis
- **Why A is incorrect**: `sensitive()` only affects display. The data source's own attributes still hold the token in state.
- **Why B is incorrect**: Root modules cannot declare ephemeral outputs, and an output would not remove the data source's copy anyway.
- **Why D is incorrect**: Data sources in child modules are stored in state too, and `sensitive` only redacts display.
</details>

---

### Question 17 (Objective 4a)

**True or False:** `terraform destroy` also deletes objects that the configuration only reads through `data` blocks.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
What does a `data` block own? Nothing. It reads an object, such as a VPC that another team manages, and Terraform has no managed instance of that object to delete. If a subnet in your configuration uses `data.aws_vpc.shared.id`, the destroy plan contains only the subnet. That is why data sources are the safe way to use infrastructure that someone else manages.

#### Distractor Analysis
- **Why A (True) is incorrect**: Dependencies on a data source only order operations. They never make the object a managed resource of this configuration.
</details>

---

### Question 18 (Objective 4a)

**True or False:** Applying a configuration that contains only an `aws_iam_policy_document` data source and an output creates no policy in IAM.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
Which block asks AWS to create something? Only a `resource` block. The `aws_iam_policy_document` data source builds a JSON policy document locally for other blocks to use. Creating or attaching a policy requires a managed resource such as `aws_iam_policy` or `aws_iam_role_policy`.

#### Distractor Analysis
- **Why B (False) is incorrect**: A data source never creates infrastructure, and this one does not even call an AWS API to produce its JSON.
</details>

---

### Question 19 (Objective 4b)

**Which TWO make Terraform create `aws_instance.b` only after `aws_s3_bucket.a` exists? (Select TWO)**

- **A.** An argument of `b` references `local.bucket`, where `local.bucket = aws_s3_bucket.a.id`
- **B.** `b` contains `depends_on = [aws_s3_bucket.a]`
- **C.** `a` is declared above `b` in the same file
- **D.** `a` and `b` use the same provider configuration
- **E.** `a` is defined in `a.tf`, which sorts before `b.tf`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, B**

#### Explanation
How does Terraform discover dependencies? From references in expressions, including indirect ones. A local value that references `aws_s3_bucket.a.id` carries that dependency to every expression that uses the local. `depends_on` declares the same edge explicitly. Either way, the dependency graph forces `b` to wait for `a`.

#### Distractor Analysis
- **Why C is incorrect**: Block order has no effect on the graph.
- **Why D is incorrect**: Sharing a provider configuration creates no dependency between resources.
- **Why E is incorrect**: All files in a module are loaded as one configuration, and file names do not affect ordering.
</details>

---

### Question 20 (Objective 4d)

A module input has type `object({ name = string })`. The caller passes `{ name = "edge", zone = "use1" }`.

**What value does the module see?**

- **A.** `{ name = "edge", zone = "use1" }`
- **B.** `{ name = "edge", zone = null }`
- **C.** An error, because `zone` is not declared in the type
- **D.** `{ name = "edge" }`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Which attributes survive conversion to the declared object type? Only the declared ones. Terraform converts the value to `object({ name = string })`, keeps `name`, and silently discards the extra `zone` attribute.

#### Distractor Analysis
- **Why A is incorrect**: The extra attribute is dropped at the module boundary.
- **Why B is incorrect**: The type does not declare `zone`, so there is no attribute to fill with null.
- **Why C is incorrect**: Extra attributes do not cause an error. Only a missing required attribute or a wrong type does.
</details>

---
