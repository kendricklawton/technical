# Domain 4 — Quiz 1: Terraform Configuration

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 20 scenario questions · answers hidden · full distractor analysis

---

### Question 1: Using a VPC you do not own (Objective 4a)

The networking team manages a shared VPC in its own configuration and state. The VPC carries the tag `Name = shared-prod`. The payments team's new configuration must launch instances into that VPC.

Two requirements apply: the payments configuration must never be able to modify or destroy the VPC, and the payments pipeline has no read access to the networking team's state bucket.

**Which approach meets both requirements?**

- **A.** Declare `resource "aws_vpc" "shared"` with the same CIDR block and tags, so Terraform matches the existing VPC by its attributes
- **B.** Declare `data "aws_vpc" "shared"` with `tags = { Name = "shared-prod" }` and reference `data.aws_vpc.shared.id` in the instances
- **C.** Add an `import` block for the VPC's ID plus a matching `resource "aws_vpc"` block, so payments can reference it directly
- **D.** Read the VPC ID from the networking team's outputs with a `terraform_remote_state` data source that points at their bucket

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What is the difference between a `data` block and a `resource` block? A `resource` block declares an object that this configuration owns: Terraform creates, updates, and destroys it. A `data` block only reads an existing object through the provider's API, so there is nothing for payments to modify or destroy. The lookup uses the EC2 API (it needs `ec2:DescribeVpcs`), not the networking team's state, so both requirements hold. Downstream resources reference it as `data.aws_vpc.shared.id`.

#### Distractor Analysis
- **Why A is incorrect**: Terraform never matches existing objects by attributes. A new `resource` block plans to create a second VPC.
- **Why C is incorrect**: Importing hands ownership of the VPC to the payments state, so a payments plan could change or destroy it, and two states would then manage one object.
- **Why D is incorrect**: `terraform_remote_state` reads the other team's state snapshot, which this pipeline is not allowed to access.
</details>

---

### Question 2: Reaching inside a child module (Objective 4b)

A root module calls `module "app" { source = "./modules/app" }`. Inside the child module, `aws_instance.web` uses `count = 2`. An engineer adds this to the root module:

```hcl
output "first_web_ip" {
  value = module.app.aws_instance.web[0].private_ip
}
```

`terraform validate` fails with `Unsupported attribute`, although `terraform state show 'module.app.aws_instance.web[0]'` prints the instance without any problem.

**Which change exposes the IP address to the root module?**

- **A.** Quote it as `value = "module.app.aws_instance.web[0].private_ip"`, so Terraform resolves it the way the CLI does
- **B.** Add `depends_on = [module.app]` to the root output, so that the child's resources become visible to the root
- **C.** Read the root's own state with a `terraform_remote_state` data source and take the child's attributes from it
- **D.** Add `output "web_ips" { value = aws_instance.web[*].private_ip }` to the child and use `module.app.web_ips[0]`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Why does the CLI accept the address while the expression fails? `module.app.aws_instance.web[0]` is a resource address, the syntax that CLI commands such as `terraform state show` use. In an expression, `module.app` evaluates to an object that contains only the child module's output values; modules are encapsulated, so their resources are not reachable from the parent. Exposing the data through an output in the child is the supported interface.

#### Distractor Analysis
- **Why A is incorrect**: A quoted string is just a literal string. Terraform does not parse addresses out of strings.
- **Why B is incorrect**: `depends_on` changes ordering only. It never widens what an expression can reference.
- **Why C is incorrect**: `terraform_remote_state` exposes root-module outputs only, so the child's resource attributes are not there either, and reading your own state this way is circular.
</details>

---

### Question 3: Which value wins (Objective 4c)

When an engineer runs a plan, `var.region` is set in all of these places:

- shell environment: `TF_VAR_region=us-east-2`
- `terraform.tfvars`: `region = "us-east-1"`
- `10-base.auto.tfvars`: `region = "ca-central-1"`
- `20-team.auto.tfvars`: `region = "eu-central-1"`
- `dr.tfvars`: `region = "eu-west-1"`

The command is `terraform plan -var="region=ap-southeast-2" -var-file=dr.tfvars`.

**Which value does `var.region` take in this plan?**

- **A.** `eu-west-1`, because `-var` and `-var-file` are processed in command-line order and the file comes last
- **B.** `ap-southeast-2`, because a `-var` flag always overrides any `-var-file`, whatever order they appear in
- **C.** `eu-central-1`, because `*.auto.tfvars` files load after command-line flags and the last file name wins
- **D.** `us-east-2`, because `TF_VAR_` environment variables take precedence over every file and every flag

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
In what order does Terraform load values? Later sources override earlier ones: environment variables, then `terraform.tfvars`, then `terraform.tfvars.json`, then `*.auto.tfvars` files in lexical order of their names, and finally the `-var` and `-var-file` options in the order you typed them. Both options belong to the last tier, so the right-most one, `-var-file=dr.tfvars`, wins with `eu-west-1`. Swapping the two flags would produce `ap-southeast-2`.

#### Distractor Analysis
- **Why B is incorrect**: `-var` and `-var-file` share one precedence tier and are applied in command-line order. Neither type beats the other.
- **Why C is incorrect**: `*.auto.tfvars` files load before command-line options. Among themselves, `20-team` would beat `10-base`, but both lose to the flags.
- **Why D is incorrect**: `TF_VAR_` environment variables have the lowest precedence of all these sources.
</details>

---

### Question 4: An output the CLI cannot find (Objective 4c)

The root module calls `module "network"`, whose `outputs.tf` declares `output "vpc_id" { value = aws_vpc.main.id }`. After a successful apply, a deployment script runs `terraform output -raw vpc_id` and fails with `Output "vpc_id" not found`.

**Which change lets the script read the value with that same command?**

- **A.** Run `terraform output -raw module.network.vpc_id` instead, the full address of the child module's output
- **B.** Set `sensitive = false` explicitly on the child's output, because child outputs are hidden from the CLI by default
- **C.** Add `output "vpc_id" { value = module.network.vpc_id }` to the root module and run `terraform apply` again
- **D.** Run `terraform output -json` instead, because the JSON form includes the outputs of every module in the configuration

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Which outputs does `terraform output` read? Only the root module's, as recorded in state. A child module's outputs are values its caller can use as `module.network.vpc_id`; to expose one to the CLI, scripts, or other configurations, re-export it with a root output. After the next apply records the new root output in state, `terraform output -raw vpc_id` prints the ID.

#### Distractor Analysis
- **Why A is incorrect**: The command takes root output names, not module addresses.
- **Why B is incorrect**: There is no default hiding of child outputs. They are simply not root outputs, whatever their `sensitive` setting.
- **Why D is incorrect**: `-json` changes the format only. It still lists root-module outputs only.
</details>

---

### Question 5: Optional attributes with defaults (Objective 4d)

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

**Which values do the two outputs show in the plan?**

- **A.** `public_services = ["web"]`, and an error for `total_replicas` because `replicas` is null for `api` and `web`
- **B.** `public_services = ["web"]` and `total_replicas = 5`, because only explicitly set replicas are counted
- **C.** No values: the plan fails because `api` omits `replicas` and `public`, which the object type requires
- **D.** `public_services = ["web"]` and `total_replicas = 9`, because omitted attributes take their declared defaults

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What does `optional(number, 2)` do when the caller leaves the attribute out? It makes the attribute optional and substitutes the default during type conversion. After conversion, `api` is `{ port = 8080, replicas = 2, public = false }`, `web` has `replicas = 2` and `public = true`, and `worker` keeps `replicas = 5`. The `for` expression with an `if` clause keeps only `web`, and `sum([2, 2, 5])` is `9`.

#### Distractor Analysis
- **Why A is incorrect**: An optional attribute becomes null only when no default is given. Here the default `2` is filled in.
- **Why B is incorrect**: After conversion every element has a `replicas` value, so all three are summed.
- **Why C is incorrect**: `optional()` exists precisely so callers may omit those attributes.
</details>

---

### Question 6: Choosing a type constraint (Objective 4d)

A monitoring module must accept this value and evaluate `var.alarm_rules["cpu"].actions[0]` in a resource argument:

```hcl
alarm_rules = {
  cpu    = { threshold = 80, actions = ["arn:aws:sns:us-east-1:210987654321:ops-alerts"] }
  memory = { threshold = 75, actions = [] }
}
```

**Which type constraint for `variable "alarm_rules"` accepts this value and supports that expression?**

- **A.** `map(map(string))`
- **B.** `map(object({ threshold = number, actions = list(string) }))`
- **C.** `object({ threshold = number, actions = list(string) })`
- **D.** `list(object({ threshold = number, actions = list(string) }))`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which part of the value has arbitrary keys, and which part has named fields? The top level has arbitrary keys (`cpu`, `memory`) that all hold the same shape, which is a map. Each element has a fixed set of attributes of different types, a number and a list, which is an object. So the constraint is a map of objects, and `["cpu"].actions[0]` walks map key, then attribute, then list index.

#### Distractor Analysis
- **Why A is incorrect**: `actions` is a list, and a list cannot convert to `string`, so the value is rejected.
- **Why C is incorrect**: This describes a single rule. The top-level value has no `threshold` or `actions` attributes, so Terraform reports that they are required, and this schema does not contain an attribute named `cpu`.
- **Why D is incorrect**: A map with named keys cannot convert to a list, so Terraform reports "list of object required".
</details>

---

### Question 7: Removing one user without collateral damage (Objective 4e)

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

When `bo` leaves and is removed from the list, the plan renames two users in place and destroys a third, so `chen` would end up with the IAM user and access keys that belonged to `bo`.

**Which refactor makes removing a developer affect only that developer's user?**

- **A.** Keep `count`, but set `name = element(var.developers, count.index)` so that each index resolves by value
- **B.** Use `for_each = { for i, name in var.developers : i => name }` and set `name = each.value`
- **C.** Use `for_each = toset(var.developers)` with `name = each.key`, plus `moved` blocks for the existing users
- **D.** Keep `count`, and add `lifecycle { ignore_changes = [name] }` so that existing users are never renamed

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
What identifies each instance? With `count`, the identity is the position (`dev[1]`), so deleting an element shifts every later element onto a different instance. With `for_each` over a set of names, the identity is the name itself (`dev["chen"]`), so removing `bo` removes exactly `dev["bo"]`. For the migration, `moved` blocks such as `from = aws_iam_user.dev[2]` and `to = aws_iam_user.dev["chen"]` map existing objects to their new keys, so the refactor does not recreate anyone.

#### Distractor Analysis
- **Why A is incorrect**: `element(list, count.index)` is still positional, so the same shift occurs.
- **Why B is incorrect**: The map's keys are the list indexes (`"0"`, `"1"`, and so on), so removing `bo` shifts names across keys exactly as `count` did.
- **Why D is incorrect**: `ignore_changes` stops the renames, but the list shrinks, so index 3 (Dmitri's user) is destroyed while `bo`'s user survives under its old name.
</details>

---

### Question 8: Generating nested blocks (Objective 4e)

A security group must contain one `ingress` block per element of this variable, with `protocol = "tcp"` and the rule's port used for both `from_port` and `to_port`:

```hcl
variable "ingress_rules" {
  type = list(object({
    port        = number
    cidr_blocks = list(string)
  }))
  default = [
    { port = 443, cidr_blocks = ["0.0.0.0/0"] },
    { port = 22, cidr_blocks = ["10.20.0.0/16"] },
  ]
}
```

**Which `dynamic` block inside `aws_security_group.web` produces the required blocks?**

- **A.** `dynamic "ingress"` with `for_each = var.ingress_rules`, and inside `content`, `from_port = ingress.value.port`
- **B.** `dynamic "ingress"` with `for_each = var.ingress_rules`, and inside `content`, `from_port = each.value.port`
- **C.** `dynamic "ingress_rules"` with `for_each = var.ingress_rules`, and in `content`, `ingress_rules.value.port`
- **D.** `dynamic "ingress"` with `for_each = var.ingress_rules`, and `from_port = ingress.value.port` set without `content`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What names the iterator inside a `dynamic` block? The block's label, which must be the nested block type you want to generate (`ingress`). Unless you set `iterator`, the temporary variable takes the same name, so each element is `ingress.value` (and its position is `ingress.key`). The generated arguments go inside `content`:

```hcl
resource "aws_security_group" "web" {
  name   = "web-sg"
  vpc_id = var.vpc_id

  dynamic "ingress" {
    for_each = var.ingress_rules
    content {
      from_port   = ingress.value.port
      to_port     = ingress.value.port
      protocol    = "tcp"
      cidr_blocks = ingress.value.cidr_blocks
    }
  }
}
```

#### Distractor Analysis
- **Why B is incorrect**: The enclosing resource has no `for_each`, so no resource-level `each` is in scope. The nested block’s iterator is `ingress`.
- **Why C is incorrect**: The label must be a nested block type of the resource. `aws_security_group` has no `ingress_rules` block.
- **Why D is incorrect**: A `dynamic` block requires a `content` block. Arguments placed beside `for_each` are invalid.
</details>

---

### Question 9: An optional instance in an output (Objective 4e)

A bastion host is optional:

```hcl
resource "aws_instance" "bastion" {
  count         = var.enable_bastion ? 1 : 0
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t3.micro"
}
```

A root output, `bastion_ip`, must be the bastion's public IP as a single string when `enable_bastion` is `true` and `null` when it is `false`. It must never raise an error and must never return a list.

**Which `value` expression meets the requirement?**

- **A.** `aws_instance.bastion[0].public_ip`, which always selects the first and only bastion instance
- **B.** `aws_instance.bastion.public_ip`, since a resource with at most one instance is referenced like a single one
- **C.** `aws_instance.bastion[*].public_ip`, which yields the IP when the instance exists and nothing when it does not
- **D.** `one(aws_instance.bastion[*].public_ip)`, which returns the only element, or `null` for an empty list

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What shape does the splat expression produce? A list with zero or one elements. `one()` turns that into exactly what the output needs: `null` for an empty list, the element itself for a one-element list, and an error only if the list somehow has more than one element. (A conditional such as `var.enable_bastion ? aws_instance.bastion[0].public_ip : null` also works, but it is not among the options.)

#### Distractor Analysis
- **Why A is incorrect**: When `count` is `0`, `aws_instance.bastion` is an empty tuple, and indexing it fails with `Invalid index`.
- **Why B is incorrect**: A resource that sets `count` must be referenced by instance, so Terraform reports a missing resource instance key.
- **Why C is incorrect**: The splat returns `[]` or a one-element list, which violates the rule that the output must never be a list.
</details>

---

### Question 10: A dependency Terraform cannot see (Objective 4f)

An EC2 instance downloads its application bundle from S3 in its `user_data` script at first boot, using the instance profile `aws_iam_instance_profile.app`. The S3 read permission comes from `aws_iam_role_policy.s3_read`, which is attached to the same role but is not referenced by the instance or the instance profile. About one deploy in five, the boot script fails with `AccessDenied`.

**Which change ensures Terraform completes the policy creation before it starts creating the instance?**

- **A.** Add `depends_on = [aws_iam_role_policy.s3_read]` to the instance, so that the policy is created before it
- **B.** Add `depends_on = [aws_instance.app]` to the policy resource, so that the two resources become linked
- **C.** Move the policy block above the instance block in the file, so that Terraform reads and creates it first
- **D.** Add `create_before_destroy = true` to the policy's `lifecycle`, so it always exists before its dependents

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Why can Terraform not infer this dependency? The instance needs the policy's effect at boot time, but no expression in the instance (or its profile) references the policy, so the graph has no edge between them and Terraform may create both concurrently. `depends_on` declares that hidden dependency explicitly, on the resource that needs the other one to exist first. Use it only for hidden dependencies like this, because it makes plans more conservative.

#### Distractor Analysis
- **Why B is incorrect**: This reverses the edge: the policy would wait for the instance, so Terraform could start the instance before the policy exists.
- **Why C is incorrect**: Block order has no effect on the dependency graph.
- **Why D is incorrect**: `create_before_destroy` changes the order of a replacement. It does not create an ordering edge to the instance during the initial create.
</details>

---

### Question 11: `create_before_destroy` on a dependency (Objective 4f)

A launch template uses a security group:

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

A change to `var.vpc_id` forces the security group to be replaced. An engineer set `create_before_destroy = false` on the group explicitly, expecting Terraform to delete the old group first.

**How does Terraform replace the security group?**

- **A.** It destroys the old group first, as configured, then creates the new group and updates the launch template
- **B.** It creates the new group first and destroys the old one last, because the template's setting propagates to it
- **C.** It stops with an error about the conflicting `create_before_destroy` settings until one of them is removed
- **D.** It replaces the launch template first, then destroys and recreates the group, since the rule covers the template only

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Why does an explicit `false` not win? When a resource uses `create_before_destroy`, Terraform applies the same behaviour to every resource it depends on and records that in state; destroying a dependency first while the dependent keeps the "create first" order would produce a cycle. The plan shows the group as `+/-` (create replacement, then destroy), and `name_prefix` lets old and new groups exist side by side without a name collision.

#### Distractor Analysis
- **Why A is incorrect**: The explicit `false` cannot override the propagated behaviour, so the old group is not destroyed first.
- **Why C is incorrect**: Terraform does not raise an error. It silently applies the propagated setting.
- **Why D is incorrect**: The setting propagates to dependencies, and the group is still created before the old one is destroyed.
</details>

---

### Question 12: Rejecting a bad input combination early (Objective 4g)

A module has `variable "environment"` (string) and `variable "instance_count"` (number). When `environment` is `"prod"`, `instance_count` must be at least 2. The caller supplies both values as literals. An invalid combination must fail planning with the error attached to `instance_count`. The team runs Terraform 1.12.

**Which implementation meets the requirement?**

- **A.** A `check` block whose `assert` condition is `var.environment != "prod" || var.instance_count >= 2`
- **B.** A `precondition` inside the `lifecycle` block of `aws_instance.app` that uses that same condition
- **C.** An output `precondition` on `output "instance_ids"` that uses that condition, failing the plan at the output
- **D.** A `validation` block in `variable "instance_count"` with that condition, referencing `var.environment` too

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Which custom condition runs first, and where is its error attached? These inputs are known during planning, and a failed validation points at the variable declaration or call argument (`Invalid value for variable`, followed by your `error_message`). Since Terraform 1.9, a validation condition may refer to other input variables, so `instance_count`'s rule can read `var.environment`.

#### Distractor Analysis
- **Why A is incorrect**: A failed `check` assertion is only a warning. It never rejects the input.
- **Why B is incorrect**: A resource precondition fails while that resource is being planned, so the error is attached to the resource rather than to the variable.
- **Why C is incorrect**: An output precondition is evaluated with the output, late in planning, and reports against the output.
</details>

---

### Question 13: Watching a health endpoint without blocking runs (Objective 4g)

After every apply, the team wants Terraform to verify that `https://shop.example.com/healthz` returns HTTP 200. A failure must appear in the run output and in HCP Terraform health assessments, but a transient outage must never block or fail a plan or an apply.

**Which construct meets these requirements?**

- **A.** A `postcondition` in the `lifecycle` block of `aws_lb.shop` that tests a top-level `data "http"` status code
- **B.** A `precondition` on `output "shop_url"` that tests the status code returned by a top-level `data "http"`
- **C.** A `check` block containing a scoped `data "http"` source and an `assert` on its `status_code`
- **D.** A `validation` block on `variable "health_url"` that tests the status code from a top-level HTTP data source

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Which validation never blocks? Only `check` blocks. They run as the last step of plan and apply, a failed `assert` produces a warning, and even errors from the nested (scoped) data source are reported as warnings. With health assessments enabled, HCP Terraform's continuous validation evaluates the same checks on a schedule.

```hcl
check "shop_health" {
  data "http" "healthz" {
    url = "https://shop.example.com/healthz"
  }

  assert {
    condition     = data.http.healthz.status_code == 200
    error_message = "shop.example.com/healthz returned ${data.http.healthz.status_code}."
  }
}
```

#### Distractor Analysis
- **Why A is incorrect**: A failed postcondition is an error that halts the run and blocks dependent resources, and a failing top-level data source also errors.
- **Why B is incorrect**: A failed output precondition is also an error, so a transient outage would fail the run.
- **Why D is incorrect**: A failed variable validation blocks the run. A failed read from its top-level HTTP data source also raises an error.
</details>

---

### Question 14: Keeping secret values out of instance addresses (Objective 4h)

A root module has two inputs. `var.service_names` is a public set of unique service names, and `var.passwords` is a sensitive map from those names to passwords. A resource must have one instance per service. A reviewer rejects using `for_each = var.passwords`.

**Which TWO statements explain the problem and how to fix it? (Select TWO)**

- **A.** Terraform displays instance keys in addresses and rejects a sensitive collection as the value of `for_each`
- **B.** Declaring a sensitive resource output allows a sensitive collection to be used for `for_each`
- **C.** Setting `for_each = toset(values(var.passwords))` keys each instance by its public service name
- **D.** Wrapping the entire map in `nonsensitive()` preserves its sensitivity markings for later use through `each.value`
- **E.** Use `for_each = var.service_names` and read `var.passwords[each.key]` only where the password is needed

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, E**

#### Explanation
Which value actually identifies each instance? With the public names as keys, addresses identify services and resource arguments can look up their corresponding sensitive passwords. Sensitivity carries through those lookups. The password argument’s storage behavior still depends on whether it is write-only.

#### Distractor Analysis
- **Why B is incorrect**: Output redaction does not change how Terraform evaluates instance addresses.
- **Why C is incorrect**: The values are passwords. Using them as keys would identify instances by their secrets, and the collection remains sensitive.
- **Why D is incorrect**: Removing sensitivity from the whole input map drops its top-level protection. Keeping the original sensitive map for lookups preserves it.
</details>

---

### Question 15: Rotating a write-only password (Objective 4h)

A database receives its password through a write-only argument:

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

The security team stores a new password as the current version of `prod/orders/db-master`. `terraform plan` reports `No changes`, and the database still accepts only the old password.

**Which change makes Terraform send the new password without replacing the database?**

- **A.** Request a replacement of the DB instance and keep the existing write-only version number
- **B.** Approve a refresh-only apply after the upstream secret value changes in Secrets Manager
- **C.** Increment `password_wo_version` and apply the resulting change to the existing DB instance
- **D.** Pin the ephemeral read to the new secret version and leave `password_wo_version` at three

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Why does the plan show no changes? Write-only values are never stored, so Terraform has nothing to compare the new password against. For this RDS password, the AWS provider exposes a separate version argument that is stored in state. Incrementing `password_wo_version` produces a visible diff (`3 -> 4`), and when the AWS provider applies that update it sends the current `password_wo` value to RDS, changing the password in place.

#### Distractor Analysis
- **Why A is incorrect**: Replacing the instance destroys and recreates the production database, which is exactly what must be avoided.
- **Why B is incorrect**: Refresh-only mode never persists ephemeral or write-only values; write-only arguments are always stored as null.
- **Why D is incorrect**: Selecting a specific secret version chooses which password to read. The DB resource still has no persisted version change to trigger sending that value.
</details>

---

### Question 16: Secrets from Vault for a provider (Objective 4h)

A configuration reads a GitHub token from Vault's KV v2 engine and uses it to configure the GitHub provider:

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

A state audit finds the token in plaintext under the data source's attributes. The token must still configure the provider, but it must never be persisted in state or plan files.

**Which change meets the requirement?**

- **A.** Keep the data source and wrap the provider argument as `token = sensitive(data.vault_kv_secret_v2.github.data["token"])`
- **B.** Switch to `ephemeral "vault_kv_secret_v2" "github"` and set `token = ephemeral.vault_kv_secret_v2.github.data["token"]`
- **C.** Keep the data source and add a root output for the token with `ephemeral = true` so the value is stripped from state
- **D.** Move the data source into a child module and pass the token up to the root through an output marked `sensitive = true`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Why is the token in state at all? Everything a data source returns is saved in state, and the Vault provider documents that its data sources write secrets there in cleartext. The `vault_kv_secret_v2` ephemeral resource reads the same secret (same `mount` and `name` arguments, same `data` map) during each run without persisting it, and a `provider` block is one of the contexts that may use ephemeral values. The KV v2 read returns the stored token; the issuing system controls that token's lifetime.

#### Distractor Analysis
- **Why A is incorrect**: `sensitive()` only affects display. The data source's own attributes still hold the token in state.
- **Why C is incorrect**: Root modules cannot declare ephemeral outputs (Terraform reports that ephemeral outputs are not allowed in a root module), and an output would not remove the data source's copy anyway.
- **Why D is incorrect**: Data sources in child modules are stored in state too, and `sensitive = true` only redacts output.
</details>

---

### Question 17: Destroying next to a data source (Objective 4a)

```hcl
data "aws_vpc" "shared" {
  tags = {
    Name = "shared-services"
  }
}

resource "aws_subnet" "app" {
  vpc_id     = data.aws_vpc.shared.id
  cidr_block = "10.40.8.0/24"
}
```

Another team manages the VPC. An engineer runs `terraform destroy` in this configuration.

**What happens to the VPC?**

- **A.** Nothing, because Terraform destroys only managed resources and the data source only reads the VPC
- **B.** Terraform destroys it after the subnet, because the subnet depends on it
- **C.** Terraform removes it from the other team's state, so that the other team must import it again
- **D.** The destroy fails, because a resource that depends on a data source can't be destroyed

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What does a `data` block own? Nothing. It reads the VPC and can appear as a read in a plan. Terraform has no managed VPC instance to delete. The destroy plan here is `0 to add, 0 to change, 1 to destroy`: only `aws_subnet.app`. That is why data sources are the safe way to use infrastructure that another team manages.

#### Distractor Analysis
- **Why B is incorrect**: The dependency only orders operations. It doesn't make the VPC a managed resource of this configuration.
- **Why C is incorrect**: One configuration never edits another configuration's state.
- **Why D is incorrect**: Depending on a data source is completely normal, and the subnet is destroyed without trouble.
</details>

---

### Question 18: Building a policy document (Objective 4a)

A configuration uses only the AWS provider’s `aws_iam_policy_document` data source. A root output returns its JSON. The first apply succeeds. What should an engineer expect to find in IAM as a result?

- **A.** A customer-managed policy named after the data block
- **B.** No new policy, because the data source constructs a document
- **C.** An inline policy attached to the active IAM principal
- **D.** A policy version waiting for a managed policy attachment

<details><summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which block asks AWS to create a policy? The data source produces JSON for consumers. Creating or attaching a policy requires a separate managed resource or API operation.

#### Distractor Analysis
- **Why A is incorrect**: The Terraform data source name identifies the expression used to read its result.
- **Why C is incorrect**: Authenticating the provider does not attach the document to the caller.
- **Why D is incorrect**: Producing JSON does not create a policy version in IAM.
</details>

---

### Question 19: Tracing an indirect resource reference (Objective 4b)

A root module sets `local.archive_id` to `terraform_data.archive.id`. A second resource assigns `input = local.archive_id`. Neither block has `depends_on`. What determines when Terraform can populate the second input?

- **A.** The position of the local value above the resource blocks
- **B.** The relative filenames containing the two resource blocks
- **C.** Whether both resources use the same provider configuration
- **D.** The reference through the local value to the archive ID

<details><summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Where does the local value come from? Its expression depends on the archive ID. Terraform tracks that relationship through the local value to the consuming resource.

#### Distractor Analysis
- **Why A is incorrect**: Declaration position does not control dependency order.
- **Why B is incorrect**: Files in a module form one configuration.
- **Why C is incorrect**: Sharing a provider does not create this dependency between resources.
</details>

---

### Question 20: A caller supplies an extra object attribute (Objective 4d)

A module input has type `object({ name = string })`. Its caller supplies `{ name = "edge", zone = "use1" }`. Inside the module, an output returns the entire converted input. Which value does it expose?

- **A.** `{ name = "edge" }`
- **B.** `{ name = "edge", zone = "use1" }`
- **C.** `{ name = "edge", zone = null }`
- **D.** An input type error before planning

<details><summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Which attributes survive conversion to the declared object type? Terraform retains the required name and discards extra attributes.

#### Distractor Analysis
- **Why B is incorrect**: The caller’s extra attribute is lost at the module input boundary.
- **Why C is incorrect**: The type declares no optional zone attribute to fill with null.
- **Why D is incorrect**: The supplied object satisfies the required name attribute and can be converted.
</details>

---
