# Domain 4 — Quiz 2: Terraform Configuration

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 20 exam-style questions (12 multiple choice · 4 multiple answer · 4 true/false) · about 1 minute each · answers hidden · full distractor analysis

---

### Question 1 (Objective 4a)

Your configuration manages `aws_vpc.shared`. Ownership is moving to another team, so you replace the `resource "aws_vpc" "shared"` block with a `data "aws_vpc" "shared"` block that looks up the same VPC.

**What does the next plan propose for the VPC?**

- **A.** No changes, because the data source now tracks the same VPC ID that the resource recorded in state
- **B.** An import of the VPC into `data.aws_vpc.shared`
- **C.** Destroying the VPC, because `aws_vpc.shared` is in state but no longer in the configuration
- **D.** An error, because a data source cannot read an object that is still recorded in state as a managed resource

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Are `aws_vpc.shared` and `data.aws_vpc.shared` the same address? No. The data block is a new, read-only lookup, while the managed resource `aws_vpc.shared` is still in state with no configuration, so the plan proposes destroying it. To hand the VPC over safely, add a `removed` block with `from = aws_vpc.shared` and `lifecycle { destroy = false }` in the same change, or run `terraform state rm`.

#### Distractor Analysis
- **Why A is incorrect**: The data source has its own address, `data.aws_vpc.shared`. It does not take over the managed resource's entry in state.
- **Why B is incorrect**: Data sources are never imported. They are read on every plan.
- **Why D is incorrect**: A data source can read any existing object, whether or not something else manages it.
</details>

---

### Question 2 (Objective 4b)

`aws_instance.web` uses `count = 2`. A root module output declares `value = aws_instance.web.id`.

**What happens when you run `terraform plan`?**

- **A.** It fails with `Missing resource instance key`
- **B.** The output is the ID of `aws_instance.web[0]`
- **C.** The output is a list that contains both instance IDs
- **D.** The output is `null` until both instances exist

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What does `aws_instance.web` refer to when the resource uses `count`? A list of instances, not a single instance. The list has no `id` attribute, so Terraform stops with `Missing resource instance key` and explains that the attributes "must be accessed on specific instances". Use `aws_instance.web[0].id` for one instance, or `aws_instance.web[*].id` for a list of both IDs.

#### Distractor Analysis
- **Why B is incorrect**: Terraform never picks an instance for you. You must give the index, as in `aws_instance.web[0].id`.
- **Why C is incorrect**: Returning every ID needs a splat, `aws_instance.web[*].id`, or a `for` expression.
- **Why D is incorrect**: This is an error in the configuration itself, so `terraform validate` reports it before any instance exists.
</details>

---

### Question 3 (Objective 4c)

The root module declares `variable "db_name"` with no default. A CI job on a Linux runner exports `TF_VAR_DB_NAME=orders` and then runs `terraform plan -input=false`.

**What happens?**

- **A.** The plan uses `orders`, because Terraform ignores case when it matches `TF_VAR_` names to variables
- **B.** It fails with `No value for required variable`, because the `TF_VAR_` name is case-sensitive
- **C.** Terraform prompts for `db_name`, because no environment variable matches it and a value is required
- **D.** The plan sets `db_name` to `null`, because an unset variable that has no default value is `null`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
How does Terraform match `TF_VAR_` environment variables? On systems where environment variable names are case-sensitive, such as Linux, the part after `TF_VAR_` must match the variable name exactly. `TF_VAR_DB_NAME` sets nothing, so `db_name` has no value, and with `-input=false` Terraform cannot ask for one. The plan fails with `No value for required variable`. Exporting `TF_VAR_db_name=orders` works.

#### Distractor Analysis
- **Why A is incorrect**: The match is exact, so this variable needs `TF_VAR_db_name`, in lower case.
- **Why C is incorrect**: `-input=false` disables interactive prompts, so a missing required value is an error.
- **Why D is incorrect**: A variable with no default is required. Terraform never fills a missing required value with `null`.
</details>

---

### Question 4 (Objective 4d)

A variable has `type = list(string)`, and a caller passes `["web", 8080, true]`.

**What value does the module see?**

- **A.** An error, because the list mixes types
- **B.** `["web"]`, because elements that are not strings are dropped
- **C.** `["web", "8080", "true"]`
- **D.** `["web", 8080, true]`, because list elements keep their original types

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Can Terraform convert the elements to fit the type? Yes. A number and a bool both have string forms, so every element becomes a string: `["web", "8080", "true"]`. A collection type such as `list(string)` holds one element type, and automatic conversion is how mixed literals fit it. Conversion fails only when no conversion exists, such as `"web"` into `list(number)`.

#### Distractor Analysis
- **Why A is incorrect**: Mixed literals are converted whenever every element can become a string.
- **Why B is incorrect**: Terraform never drops elements silently.
- **Why D is incorrect**: All elements of a collection share one type. Keeping mixed types would need a tuple type.
</details>

---

### Question 5 (Objective 4e)

`aws_subnet.app` uses `count = 4`, and `var.azs` is `["us-east-1a", "us-east-1b"]`. The four subnets must alternate between the two zones.

**Which TWO expressions for `availability_zone` work for every value of `count.index`? (Select TWO)**

- **A.** `var.azs[count.index]`
- **B.** `element(var.azs, count.index)`
- **C.** `lookup(var.azs, count.index)`
- **D.** `var.azs[count.index - 1]`
- **E.** `var.azs[count.index % length(var.azs)]`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: B, E**

#### Explanation
What happens when `count.index` reaches 2 and the list has only two elements? `element()` wraps around, so `element(var.azs, 2)` returns `"us-east-1a"` and index 3 returns `"us-east-1b"`. The modulo expression wraps the same way, because `2 % 2` is 0 and `3 % 2` is 1. Both give zones a, b, a, b.

#### Distractor Analysis
- **Why A is incorrect**: Index brackets do not wrap. `var.azs[2]` fails with `Invalid index`.
- **Why C is incorrect**: `lookup()` works only on maps. On a list it fails with `Invalid function argument`.
- **Why D is incorrect**: The first subnet asks for index `-1`, which is not a valid list index, and the fourth asks for index 2, which does not exist.
</details>

---

### Question 6 (Objective 4f)

A smoke-test resource must run only after every resource in `module.network` has been created. It references none of the module's outputs, and you cannot change the module.

**What should the smoke-test resource declare?**

- **A.** `depends_on = [module.network]`
- **B.** `depends_on = [module.network.vpc_id]`
- **C.** Nothing; place its block after the `module` block in the same file
- **D.** `lifecycle { create_before_destroy = true }`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
How do you wait for a whole module? `depends_on` accepts a reference to a module block, and the dependent resource then waits for every resource in that module. Use it only for hidden dependencies like this one. When a resource references a module output, the reference already creates the ordering.

#### Distractor Analysis
- **Why B is incorrect**: Terraform accepts a reference to one output, but the resource then waits only for the objects that `vpc_id` depends on, not for every resource in the module.
- **Why C is incorrect**: Block order in files never affects the order of operations.
- **Why D is incorrect**: `create_before_destroy` changes the order of a replacement, not the order of creation.
</details>

---

### Question 7 (Objective 4g)

`var.cidrs` has `type = list(string)`. A `validation` block must reject the value if any element is not a valid CIDR block, such as `"10.0.0.0/33"`.

**Which `condition` works?**

- **A.** `can(cidrhost(var.cidrs, 0))`
- **B.** `alltrue([for c in var.cidrs : can(cidrhost(c, 0))])`
- **C.** `anytrue([for c in var.cidrs : can(cidrhost(c, 0))])`
- **D.** `alltrue([for c in var.cidrs : cidrhost(c, 0)])`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
How do you test every element of a list? Turn each element into `true` or `false`, then combine the results. `can(cidrhost(c, 0))` is `true` only when `c` is a valid CIDR block, the `for` expression collects one result per element, and `alltrue()` passes only when every element passed.

#### Distractor Analysis
- **Why A is incorrect**: `cidrhost()` expects one string, not a list, so the call always fails and `can()` always returns `false`. Even a valid list is rejected.
- **Why C is incorrect**: `anytrue()` passes when at least one element is valid, so a list with one bad CIDR block still passes.
- **Why D is incorrect**: Without `can()`, `cidrhost()` returns an IP address string, and `alltrue()` fails with `a bool is required`. An invalid element would also raise the function's own error instead of the `error_message`.
</details>

---

### Question 8 (Objective 4h)

`var.session_token` is declared with `ephemeral = true`. A resource sets `tags = { token_hash = sha256(var.session_token) }`.

**What happens when you plan?**

- **A.** The plan succeeds, because a hash no longer reveals the token
- **B.** The plan succeeds, and Terraform stores the tag in state as `(sensitive value)`
- **C.** The plan succeeds, but the tag is left out of state
- **D.** The plan fails with `Invalid use of ephemeral value`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Is a value computed from an ephemeral value still ephemeral? Yes. Ephemerality carries through every expression, including functions such as `sha256()`. A normal resource argument such as `tags` is saved in plan and state, so Terraform rejects it with `Invalid use of ephemeral value`. Ephemeral values may flow only into places that are never persisted, such as write-only arguments, provider blocks, provisioners, locals and other ephemeral contexts.

#### Distractor Analysis
- **Why A is incorrect**: Terraform does not judge whether a transformation hides the secret. Every derived value stays ephemeral.
- **Why B is incorrect**: That describes `sensitive`, which still saves the value. Ephemeral values cannot be saved at all.
- **Why C is incorrect**: Terraform never drops an argument silently. It rejects the configuration.
</details>

---

### Question 9 (Objective 4b)

**True or False:** A configuration can reference an attribute that the provider sets after creation, such as `aws_s3_bucket.logs.arn`, even though the resource block never sets `arn`.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
Which attributes can you reference? Any attribute in the resource type's schema, whether you set it as an argument or the provider computes it, such as `arn` or `id`. A computed attribute shows `(known after apply)` in the plan until the object exists, and every resource that references it waits for that object.

#### Distractor Analysis
- **Why B (False) is incorrect**: References are not limited to arguments you wrote. Exported attributes are what cross-resource references usually use.
</details>

---

### Question 10 (Objective 4c)

A shell script needs the value of the root output `bucket_name` as a bare string, without quotes, to use in an `aws s3 cp` command.

**Which command prints it that way?**

- **A.** `terraform output bucket_name`
- **B.** `terraform output -no-color bucket_name`
- **C.** `terraform state show bucket_name`
- **D.** `terraform output -raw bucket_name`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What does each form print? `terraform output bucket_name` prints the value in HCL syntax, so a string appears wrapped in quotes. `-raw` prints a string, number or bool exactly as it is, with no quotes and no trailing newline, which is what shell scripts need. For complex values, use `-json` and a JSON parser.

#### Distractor Analysis
- **Why A is incorrect**: The string is printed with quotes, such as `"acme-logs"`.
- **Why B is incorrect**: `-no-color` removes terminal color codes, but the string is still printed with quotes.
- **Why C is incorrect**: `state show` takes a resource address, and outputs are not resources.
</details>

---

### Question 11 (Objective 4e)

An instance's `user_data` must come from `templates/init.sh.tftpl`, with `${db_host}` and `${port}` in the file replaced by values from the configuration.

**Which expression renders it?**

- **A.** `file("${path.module}/templates/init.sh.tftpl")`
- **B.** `format("${path.module}/templates/init.sh.tftpl", local.db_host, var.port)`
- **C.** `templatefile("${path.module}/templates/init.sh.tftpl", { db_host = local.db_host, port = var.port })`
- **D.** `jsonencode({ db_host = local.db_host, port = var.port })`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Which function treats a file as a template? `templatefile()` reads the file and renders it with the map of variables you pass, so `${db_host}` and `${port}` become real values, and directives such as `%{ for }` work too. `file()` returns the contents exactly as written, with the placeholders untouched.

#### Distractor Analysis
- **Why A is incorrect**: `file()` returns the text unchanged, so the instance receives literal `${db_host}` strings.
- **Why B is incorrect**: `format()` takes a format string, not a file path, and uses `%s`-style verbs.
- **Why D is incorrect**: That builds a JSON string from the values. It never reads the template.
</details>

---

### Question 12 (Objective 4g)

**True or False:** An `output` block can contain a `postcondition` that checks the output's value after apply.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
Which custom conditions does an output support? Only `precondition`, written directly in the `output` block, which Terraform checks before it saves the new value. Outputs have no `lifecycle` block and no `postcondition` (`Postconditions are not allowed`). To check a value after it is computed, put a `postcondition` on the resource or data source that produces it.

#### Distractor Analysis
- **Why A (True) is incorrect**: Output blocks accept `precondition` only.
</details>

---

### Question 13 (Objective 4a)

An instance sets `ami = data.aws_ami.al2023.id`, and the data source uses `most_recent = true`. Amazon then publishes a newer image that matches the filter.

**What does the next `terraform plan` propose?**

- **A.** Replacing the instance, because the data source now returns a different AMI ID
- **B.** No changes, because data sources are read only during the first apply
- **C.** An in-place update of the instance's `ami` attribute
- **D.** No changes until someone runs `terraform apply -refresh-only` to read the data source

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
When are data sources read? On every plan. The lookup now returns the newer image's ID, so the instance's desired `ami` changes. Because `ami` cannot be updated in place, the plan proposes a `-/+` replacement. Teams that do not want this pin the AMI with a variable or add `ignore_changes = [ami]`.

#### Distractor Analysis
- **Why B is incorrect**: Data sources are read again on every plan, which is why they pick up new images.
- **Why C is incorrect**: Changing an instance's `ami` forces replacement. It cannot be updated in place.
- **Why D is incorrect**: A normal plan reads data sources itself.
</details>

---

### Question 14 (Objective 4d)

**True or False:** `variable "zone" { type = optional(string) }` declares a variable that callers may leave out.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
Where can `optional()` appear? Only as a modifier for an attribute inside an `object()` type, such as `object({ zone = optional(string) })`. At the top level of a type, `terraform validate` fails with `Invalid type specification`. To let callers leave out a whole variable, give the variable a `default`, for example `default = null`.

#### Distractor Analysis
- **Why A (True) is incorrect**: Terraform rejects the type with `Keyword "optional" is valid only as a modifier for object type attributes`. A variable becomes optional when it has a `default`.
</details>

---

### Question 15 (Objective 4e)

```hcl
variable "buckets" {
  type = list(object({
    name       = string
    versioning = bool
  }))
}
```

Each bucket must be created with `for_each`, keyed by its `name`.

**Which `for_each` expression works?**

- **A.** `for_each = var.buckets`
- **B.** `for_each = toset(var.buckets)`
- **C.** `for_each = { for i, b in var.buckets : tostring(i) => b }`
- **D.** `for_each = { for b in var.buckets : b.name => b }`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What does `for_each` accept? A map, or a set of strings. A list of objects is neither, so you turn it into a map with stable, meaningful keys: `{ for b in var.buckets : b.name => b }`. Each instance is then addressed as, for example, `aws_s3_bucket.this["logs"]`, and `each.value.versioning` reads the object.

#### Distractor Analysis
- **Why A is incorrect**: `for_each` does not accept a list.
- **Why B is incorrect**: `toset()` turns the objects into a set of objects, but `for_each` needs a set of strings.
- **Why C is incorrect**: The map is valid, but it is keyed by list position (`"0"`, `"1"` and so on), so removing one bucket shifts the keys of the others, which is the problem `for_each` is meant to avoid.
</details>

---

### Question 16 (Objective 4f)

An Auto Scaling group is created with `desired_capacity = 2`. A scaling policy later raises the real capacity to 6, and every plan now proposes setting it back to 2.

**Which change stops Terraform from fighting the scaling policy?**

- **A.** `lifecycle { prevent_destroy = true }`
- **B.** `lifecycle { ignore_changes = [desired_capacity] }`
- **C.** `lifecycle { create_before_destroy = true }`
- **D.** `depends_on = [aws_autoscaling_policy.scale_out]`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Who should own `desired_capacity` after creation? The scaling policy. `ignore_changes` tells Terraform to use the configured value when it creates the group and then ignore any difference in that attribute, so plans stop proposing to reset it. The rest of the group stays fully managed.

#### Distractor Analysis
- **Why A is incorrect**: `prevent_destroy` blocks destruction. It does not stop updates.
- **Why C is incorrect**: `create_before_destroy` changes the order of a replacement, and this is an in-place update.
- **Why D is incorrect**: Ordering the group after the policy does not change the value Terraform wants.
</details>

---

### Question 17 (Objective 4b)

```hcl
resource "aws_instance" "web" {
  for_each      = toset(["api", "web"])
  ami           = var.ami_id
  instance_type = "t3.micro"
}

resource "aws_eip" "web" {
  for_each = aws_instance.web
  domain   = "vpc"
}
```

An engineer must add an `instance` argument to `aws_eip.web` that attaches each Elastic IP to the instance with the same key.

**Which TWO expressions can `instance` use? (Select TWO)**

- **A.** `each.value.id`
- **B.** `each.key.id`
- **C.** `aws_instance.web[each.key].id`
- **D.** `aws_instance.web[count.index].id`
- **E.** `aws_instance.web[each.value].id`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, C**

#### Explanation
What does `for_each = aws_instance.web` iterate over? The resource's map of instances, so `each.key` is `"api"` or `"web"`, and `each.value` is the matching instance object. `each.value.id` reads the ID directly, and `aws_instance.web[each.key].id` looks up the same instance by its key. Chaining `for_each` this way keeps each Elastic IP paired with its instance.

#### Distractor Analysis
- **Why B is incorrect**: `each.key` is a string, such as `"api"`, and a string has no `id` attribute.
- **Why D is incorrect**: `count.index` exists only in blocks that set `count`, and `aws_instance.web` is a map keyed by name, not a list.
- **Why E is incorrect**: `each.value` is an instance object, not a key, so the lookup fails with `Invalid index`.
</details>

---

### Question 18 (Objective 4c)

**True or False:** If `terraform.tfvars` assigns a value to a variable that no `variable` block declares, Terraform reports a warning, not an error.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
Why is this only a warning? Variable files are often shared across configurations, so Terraform warns with `Value for undeclared variable` when a file sets something that the configuration does not declare. The same mistake on the command line, such as `-var="nope=1"`, is an error, because there it can only be a typo.

#### Distractor Analysis
- **Why B (False) is incorrect**: For values in variable files, Terraform warns and continues. Only `-var` turns an undeclared name into an error.
</details>

---

### Question 19 (Objective 4g)

**Which TWO make `terraform plan` fail with an error? (Select TWO)**

- **A.** A `check` block's `assert` condition evaluates to `false`
- **B.** A resource with `prevent_destroy = true` has an in-place update in the plan
- **C.** A resource's `precondition` condition evaluates to `false`
- **D.** A root module variable's `validation` condition evaluates to `false`
- **E.** A data source declared inside a `check` block fails to read its object

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: C, D**

#### Explanation
Which conditions block a run? Variable `validation` blocks and resource `precondition` blocks are hard checks: a `false` result is an error, and the plan stops. (A precondition whose values are unknown until apply is checked during the apply instead.) `check` blocks are soft checks. A false `assert`, or an error from a data source scoped inside the `check` block, is reported as a warning, and the run continues.

#### Distractor Analysis
- **Why A is incorrect**: A failed `check` assertion is reported as a warning, so it never blocks a plan or an apply.
- **Why B is incorrect**: `prevent_destroy` only blocks plans that would destroy the resource. An in-place update is allowed.
- **Why E is incorrect**: Errors from a data source scoped inside a `check` block are reported as warnings, like the assertion itself.
</details>

---

### Question 20 (Objective 4h)

`variable "db_password"` is declared with `sensitive = true`.

**Which TWO statements about the variable are true? (Select TWO)**

- **A.** `terraform plan` shows `(sensitive value)` wherever a resource argument uses it
- **B.** Terraform encrypts the value before it writes the value to the state file
- **C.** A plan saved with `terraform plan -out=tfplan` does not contain the value
- **D.** An output derived from it can never be printed by `terraform output`
- **E.** A value built from it, such as `"postgres://app:${var.db_password}@db"`, is also sensitive

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, E**

#### Explanation
What does `sensitive = true` change? Only how Terraform displays the value. The plan prints `(sensitive value)` instead of the password, and the marking follows the value into every expression built from it, so an interpolated connection string is sensitive too. The value itself is still stored in plain text in state and in saved plan files.

#### Distractor Analysis
- **Why B is incorrect**: State holds the value in plain text. Protect it with an encrypted backend and access controls, or keep it out of state with ephemeral values and write-only arguments.
- **Why C is incorrect**: A saved plan stores the variable values it needs for the apply, sensitive ones included, without encryption.
- **Why D is incorrect**: `terraform output -raw` and `terraform output -json` print sensitive outputs in plain text.
</details>

---
