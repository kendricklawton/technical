# Domain 4 — Quiz 3: Terraform Configuration

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 20 exam-style questions (12 multiple choice · 4 multiple answer · 4 true/false) · about 1 minute each · answers hidden · full distractor analysis

---

### Question 1 (Objective 4a)

A configuration creates `aws_iam_role.app` with `name = "app-role"`. Elsewhere in the same configuration, `data "aws_iam_role" "app" { name = "app-role" }` supplies the role's ARN to an instance profile. The first plan fails because the role is not found.

**What is the best fix?**

- **A.** Add `depends_on = [aws_iam_role.app]` to the data source so that it is read during apply
- **B.** Run `terraform apply -target=aws_iam_role.app` first in every new environment
- **C.** Add `count = 1` to the data source so that it is read after the role is created
- **D.** Remove the data source and reference `aws_iam_role.app.arn` directly

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Why look up something that the configuration itself creates? A data source reads an object that already exists. Unless it references a resource, it is read during planning, before the role exists. Referencing the managed resource's own attribute, `aws_iam_role.app.arn`, supplies the value directly and creates the right dependency. Data sources are for objects managed elsewhere.

#### Distractor Analysis
- **Why A is incorrect**: `depends_on` postpones the read until apply whenever the role has pending changes. That works, but it leaves the ARN unknown during those plans and keeps a lookup you do not need. The managed resource already provides the ARN.
- **Why B is incorrect**: A two-step targeted apply is a workaround for exceptional cases, not a design.
- **Why C is incorrect**: `count` controls how many instances exist. It does not delay the read.
</details>

---

### Question 2 (Objective 4b)

`aws_instance.web` used `count = 2` and set `tags = { Name = "web-${count.index}" }`. An engineer removes the `count` argument but leaves `tags` unchanged.

**What does `terraform validate` report?**

- **A.** An error: `Reference to "count" in non-counted context`
- **B.** No error; `count.index` evaluates to `0` when `count` is not set
- **C.** No error; `count.index` is `null`, so the tag becomes `web-`
- **D.** No error until the apply, when the single instance is created

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Where does the `count` object exist? Only in `resource`, `data` and `module` blocks that set the `count` argument. Without `count`, the reference to `count.index` is invalid, and `terraform validate` stops with `Reference to "count" in non-counted context`. Replace the expression with a literal, such as `"web"`.

#### Distractor Analysis
- **Why B is incorrect**: Terraform does not give `count.index` a default. Without `count`, the `count` object does not exist at all.
- **Why C is incorrect**: The reference is an error, not `null`. A `null` inside a string template would also be an error.
- **Why D is incorrect**: The mistake is in the configuration itself, so `terraform validate` reports it without contacting AWS.
</details>

---

### Question 3 (Objective 4c)

`prod.tfvars` contains `size = "medium"`. An engineer runs `terraform plan -var="size=large" -var-file=prod.tfvars`.

**Which value does `var.size` get?**

- **A.** `large`, because `-var` values always take precedence over values loaded with `-var-file`
- **B.** `large`, because the first value given on the command line wins and later values are ignored
- **C.** `medium`, because the last `-var` or `-var-file` option on the command line wins
- **D.** An error, because the same variable is set twice

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
How does Terraform rank `-var` against `-var-file`? It doesn't. They share one precedence level, and Terraform processes them in the order they appear, so the last one wins. Here `-var-file=prod.tfvars` comes last and sets `medium`. Reversing the two options would give `large`.

#### Distractor Analysis
- **Why A is incorrect**: The two options share one precedence level.
- **Why B is incorrect**: Later options override earlier ones.
- **Why D is incorrect**: Setting a variable in several places is normal, and precedence decides the result.
</details>

---

### Question 4 (Objective 4d)

**What does `length(toset(["us-east-1a", "us-east-1b", "us-east-1a"]))` return?**

- **A.** `3`
- **B.** `2`
- **C.** `1`
- **D.** An error, because a set cannot be built from a list that contains duplicates

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What makes a set different from a list? A set holds each value only once and has no order. `toset()` drops the duplicate `"us-east-1a"`, leaving two elements. That is why `for_each = toset(var.zones)` creates one instance per distinct zone.

#### Distractor Analysis
- **Why A is incorrect**: That is the length of the original list. The set removes the duplicate.
- **Why C is incorrect**: Only exact duplicates are removed, and the two zones are different.
- **Why D is incorrect**: Converting a list with duplicates into a set is valid. The duplicates are simply merged.
</details>

---

### Question 5 (Objective 4e)

`var.ports` is `{ web = 80, api = 8080, db = 5432 }`.

**What does `keys(var.ports)` return?**

- **A.** `["web", "api", "db"]`
- **B.** `[80, 8080, 5432]`
- **C.** `[8080, 5432, 80]`
- **D.** `["api", "db", "web"]`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
In what order does Terraform keep map keys? Lexical order, whatever order the map was written in. `keys()` returns the keys in that order, `["api", "db", "web"]`. The same ordering applies when `for_each` or a `for` expression iterates over a map.

#### Distractor Analysis
- **Why A is incorrect**: Maps do not remember the order in which their elements were written.
- **Why B is incorrect**: Those are values, not keys, and no function returns them in the order they were written.
- **Why C is incorrect**: That is `values(var.ports)`, which orders the values by their keys. `keys()` returns the keys themselves.
</details>

---

### Question 6 (Objective 4f)

`aws_launch_template.app` has `lifecycle { create_before_destroy = true }` and references `aws_security_group.app.id`. The security group has no `lifecycle` block. A change forces Terraform to replace both resources.

**How does Terraform replace the security group?**

- **A.** It creates the new group first, because `create_before_destroy` on the template extends to its dependencies
- **B.** It destroys the old group first, because the security group does not set `create_before_destroy` itself
- **C.** It stops with a cycle error until `create_before_destroy = true` is also added to the security group
- **D.** It destroys both old objects first, because `create_before_destroy` works only when every resource in a chain sets it

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Why must the group follow the template's order? The old group cannot be destroyed while the old template still uses it, and the old template is destroyed only after the new template exists, which needs the new group. Destroying the group first would create a cycle. Terraform therefore applies `create_before_destroy` to the dependencies of a resource that sets it, and records this in state. The plan shows `+/-` (create replacement and then destroy) for both resources.

#### Distractor Analysis
- **Why B is incorrect**: A dependency of a `create_before_destroy` resource gets the same behaviour without its own setting. Even `create_before_destroy = false` on the group cannot turn it off.
- **Why C is incorrect**: Terraform avoids the cycle by applying the behaviour to the group automatically, so no error is raised.
- **Why D is incorrect**: The template's setting is honoured, and it extends to its dependencies instead of being cancelled by them.
</details>

---

### Question 7 (Objective 4g)

```hcl
variable "env" {
  type = string

  validation {
    condition     = contains(["dev", "prod"], var.env)
    error_message = "env must be dev or prod."
  }

  validation {
    condition     = lower(var.env) == var.env
    error_message = "env must be lower case."
  }
}
```

A run sets `-var="env=Production"`, which fails both conditions.

**What does `terraform plan` report?**

- **A.** Only `env must be dev or prod.`, because validation stops at the first block that fails
- **B.** Only `env must be lower case.`, because the last `validation` block takes precedence
- **C.** Both messages, as two separate `Invalid value for variable` errors
- **D.** No error, because `lower()` normalizes the value before the first condition is checked

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
How are several `validation` blocks evaluated? Each block is checked on its own, and every failing block adds its own error. `Production` is neither in the list nor lower case, so the plan shows two `Invalid value for variable` errors, one with each `error_message`.

#### Distractor Analysis
- **Why A is incorrect**: Validation does not stop at the first failure. Every block is checked, so the caller sees every problem at once.
- **Why B is incorrect**: No block takes precedence over another. Each failing block reports its own error.
- **Why D is incorrect**: A condition never changes the variable's value. `lower(var.env) == var.env` only compares the value with its lower-case form.
</details>

---

### Question 8 (Objective 4h)

```hcl
locals {
  api_token = file("${path.module}/token.txt")
}
```

An `aws_lambda_function` passes `local.api_token` as one of its `environment` variables, and `terraform plan` prints the token in plain text.

**Which change hides the token in plan output everywhere `local.api_token` is used?**

- **A.** Add `sensitive = true` as another entry in the `locals` block
- **B.** Set `api_token = sensitive(file("${path.module}/token.txt"))`
- **C.** Reference the token as `nonsensitive(local.api_token)` in the function
- **D.** Add an `output` that returns `local.api_token` and set `sensitive = true` on it

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
How do you mark a value that does not come from a sensitive variable? Wrap it in `sensitive()`. The function returns the same value with a sensitive marking, and the marking follows the value into every expression that uses it, so the plan shows `(sensitive value)` for the environment variable. The token is still stored in state in plain text.

#### Distractor Analysis
- **Why A is incorrect**: A `locals` block only assigns names. `sensitive = true` there just declares another local value, named `sensitive`.
- **Why C is incorrect**: `nonsensitive()` removes a sensitive marking. It never adds one.
- **Why D is incorrect**: `sensitive = true` on an output affects only that output. The Lambda function's plan still shows the token.
</details>

---

### Question 9 (Objective 4a)

**True or False:** A `data` block can contain a `lifecycle` block with a `postcondition`, for example to check that the VPC it reads has DNS support enabled.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
Which `lifecycle` arguments does a data source accept? Only `precondition` and `postcondition` blocks. A data source's `postcondition` runs after Terraform reads the object, and `self` refers to the result, so `condition = self.enable_dns_support` works. Arguments that control an object's creation and deletion, such as `create_before_destroy`, are rejected with `Invalid data resource lifecycle argument`.

#### Distractor Analysis
- **Why B (False) is incorrect**: Data sources accept `lifecycle` blocks that contain conditions. Only the arguments for managed resources, such as `create_before_destroy` and `prevent_destroy`, are rejected.
</details>

---

### Question 10 (Objective 4b)

`aws_subnet.private` uses `count = 3`. An `aws_lb` resource needs all three subnet IDs as a list in its `subnets` argument.

**Which expression supplies them?**

- **A.** `aws_subnet.private.id`
- **B.** `[aws_subnet.private.id]`
- **C.** `aws_subnet.private[count.index].id`
- **D.** `aws_subnet.private[*].id`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What does a splat do on a `count` resource? `aws_subnet.private` is a list of instances, and `[*].id` takes the `id` of each one, producing a list of three IDs in index order. The load balancer then depends on all three subnets.

#### Distractor Analysis
- **Why A is incorrect**: A `count` resource has no single `id`. Select an instance, or use a splat.
- **Why B is incorrect**: Wrapping an invalid reference in brackets does not fix it.
- **Why C is incorrect**: `count.index` exists only inside a resource that itself uses `count`, and the load balancer does not.
</details>

---

### Question 11 (Objective 4c)

A CI job must set the root module variable `image_tag` for one run, without editing any file in the repository.

**Which TWO approaches work? (Select TWO)**

- **A.** Export `TERRAFORM_VAR_image_tag=v1.4.2`
- **B.** Export `TF_VAR_image_tag=v1.4.2`
- **C.** Run `terraform plan -backend-config="image_tag=v1.4.2"`
- **D.** Run `terraform plan -var="image_tag=v1.4.2"`
- **E.** Run `terraform plan -var-file=image_tag=v1.4.2`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: B, D**

#### Explanation
Which inputs set variables from outside the files? An environment variable named `TF_VAR_` followed by the variable name, and the `-var` option. Both work only for root module variables, and if both are set, `-var` takes precedence over `TF_VAR_`.

#### Distractor Analysis
- **Why A is incorrect**: Terraform reads only the `TF_VAR_` prefix.
- **Why C is incorrect**: `-backend-config` supplies backend settings to `init`. It does not set variables.
- **Why E is incorrect**: `-var-file` takes the path of a variable file, not a `name=value` pair.
</details>

---

### Question 12 (Objective 4d)

**True or False:** When a caller omits an attribute declared as `optional(number)` with no default, the attribute is `null` inside the module.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
What does `optional()` fill in? Its second argument, if you give one: `optional(number, 50)` fills in `50`. Without a default, an omitted attribute is set to `null`, so expressions that use it must handle `null`, for example with `coalesce()`.

#### Distractor Analysis
- **Why B (False) is incorrect**: Terraform does not invent a zero value. A missing optional attribute without a default is `null`.
</details>

---

### Question 13 (Objective 4e)

**Which TWO statements about `count` and `for_each` are true? (Select TWO)**

- **A.** `for_each` accepts a list of strings directly, without any conversion
- **B.** Removing the first element of a `for_each` set changes the addresses of the remaining instances
- **C.** A resource block cannot use `count` and `for_each` at the same time
- **D.** `count` instances are identified by string keys, such as `aws_instance.web["0"]`
- **E.** `for_each` accepts a map or a set of strings

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: C, E**

#### Explanation
How do the two meta-arguments identify instances? `count` by integer position, such as `[0]` and `[1]`, and `for_each` by the keys of a map or the values of a set of strings, such as `["web"]`. Positions shift and keys do not, so `for_each` is safer when items can be removed. A resource can use only one of them; combining them fails with `Invalid combination of "count" and "for_each"`.

#### Distractor Analysis
- **Why A is incorrect**: A list must be converted first, for example with `toset()`.
- **Why B is incorrect**: `for_each` keys do not depend on position, so the other instances keep their addresses.
- **Why D is incorrect**: `count` instances use integer indexes, such as `aws_instance.web[0]`.
</details>

---

### Question 14 (Objective 4f)

**True or False:** `lifecycle { replace_triggered_by = [var.ami_version] }` replaces the resource whenever the value of `var.ami_version` changes.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
What can `replace_triggered_by` refer to? Only managed resources and their attributes, plus `count.index` and `each.key`. A variable fails with `Invalid reference in replace_triggered_by expression`. To replace a resource when a variable changes, store the variable in the `input` of a `terraform_data` resource and list that resource in `replace_triggered_by`.

#### Distractor Analysis
- **Why A (True) is incorrect**: Variables are not allowed in `replace_triggered_by`. Route the value through a `terraform_data` resource and reference that resource instead.
</details>

---

### Question 15 (Objective 4g)

An `aws_instance` has a `postcondition` requiring `self.public_ip != ""`. During apply, the instance is created without a public IP.

**What happens?**

- **A.** The instance stays in state, the apply fails with an error, and dependent resources are not created
- **B.** Terraform automatically destroys the instance and rolls back the apply, because its postcondition failed
- **C.** Terraform reports a warning and continues with every remaining resource
- **D.** Nothing, because postconditions are checked only during `terraform plan`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
When is this postcondition checked? After the instance is applied, because `public_ip` is known only then. By that time the instance exists, so Terraform keeps it in state, reports the failed condition as an error, and skips the operations that depend on the instance. Completed actions are never rolled back, and later plans keep reporting the failure until the cause is fixed.

#### Distractor Analysis
- **Why B is incorrect**: Terraform never destroys an object or rolls back completed actions to undo a failed condition.
- **Why C is incorrect**: A failed postcondition is an error. Only `check` assertions produce warnings.
- **Why D is incorrect**: Postconditions are checked after planning and, for values that are known only then, after apply.
</details>

---

### Question 16 (Objective 4h)

**True or False:** A root module output can be declared with `ephemeral = true`, so that a secret is shown after apply without being stored in state.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
Where can ephemeral outputs be used? Only in child modules, to pass ephemeral values up to the calling module. A root module output is saved in state for later reads, so Terraform rejects `ephemeral = true` there with `Ephemeral outputs are not allowed in context of a root module`.

#### Distractor Analysis
- **Why A (True) is incorrect**: Root outputs are always persisted. Ephemeral outputs exist only between modules.
</details>

---

### Question 17 (Objective 4a)

**Which TWO statements about the built-in `terraform_data` resource are true? (Select TWO)**

- **A.** It needs no provider to be installed, because it is built into Terraform
- **B.** It runs shell commands by itself, without any provisioner
- **C.** It requires the `hashicorp/null` provider in `required_providers`
- **D.** A change to its `triggers_replace` value makes Terraform replace it
- **E.** It is a data source and must be referenced with the `data.` prefix

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, D**

#### Explanation
What is `terraform_data` for? It is a managed resource from Terraform's built-in `terraform` provider, so nothing needs to be installed. It stores its `input` value as `output`, and a change to `triggers_replace` replaces it. That makes it useful for attaching provisioners and as a target for other resources' `replace_triggered_by`. It replaces most uses of `null_resource`.

#### Distractor Analysis
- **Why B is incorrect**: It executes nothing on its own. Commands run only through provisioners attached to it.
- **Why C is incorrect**: `null_resource` comes from `hashicorp/null`, but `terraform_data` does not.
- **Why E is incorrect**: Despite the name, it is a managed resource, referenced as `terraform_data.<name>`.
</details>

---

### Question 18 (Objective 4d)

**Which TWO are structural types, whose elements or attributes can each have a different type? (Select TWO)**

- **A.** `list(string)`
- **B.** `object({ name = string, port = number })`
- **C.** `map(number)`
- **D.** `set(string)`
- **E.** `tuple([string, number, bool])`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: B, E**

#### Explanation
What separates the two families of types? Collection types (`list`, `map` and `set`) hold any number of elements of one type. Structural types describe a fixed shape: an `object` has named attributes, and a `tuple` has a fixed sequence of positions, each with its own type.

#### Distractor Analysis
- **Why A is incorrect**: `list(string)` is a collection, and every element is a string.
- **Why C is incorrect**: `map(number)` is a collection, and every value is a number.
- **Why D is incorrect**: `set(string)` is a collection of unique strings.
</details>

---

### Question 19 (Objective 4f)

A resource has `lifecycle { ignore_changes = [tags] }`. Later, an engineer edits the `tags` argument in the configuration to add `CostCenter = "42"`.

**What does the next plan propose for the existing resource?**

- **A.** An in-place update that adds the new tag, because changes made in the configuration always take effect
- **B.** Replacing the resource, because ignored attributes can change only through replacement
- **C.** No change to the tags, because `ignore_changes` also ignores edits to the configuration
- **D.** An error, because an ignored attribute cannot be changed in the configuration

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
What exactly is ignored? Any difference between the configured value and the real one, whichever side changed. `ignore_changes` uses the configured value only when the resource is created. Afterward, neither drift nor edits to `tags` in the configuration produce an update. To roll out the new tag, remove `tags` from `ignore_changes`.

#### Distractor Analysis
- **Why A is incorrect**: The configuration edit is ignored, just as drift would be.
- **Why B is incorrect**: Ignoring an attribute never forces replacement.
- **Why D is incorrect**: Editing an ignored attribute is allowed. It just has no effect on existing objects.
</details>

---

### Question 20 (Objective 4h)

A teammate commits this variable to the team's Git repository:

```hcl
variable "api_key" {
  type      = string
  default   = "demo-4f9a2c71e0b5"
  sensitive = true
}
```

Plans now show `(sensitive value)` wherever the key is used.

**What is the problem?**

- **A.** None, because `sensitive = true` keeps the default value out of version control
- **B.** The key is readable in the repository, because `sensitive` only hides values in output
- **C.** Terraform rejects a `default` on a sensitive variable, so every plan fails with an error
- **D.** Terraform encrypts the key in state but not in plan files, so only saved plans are at risk

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What does `sensitive = true` protect? Only Terraform's CLI output, such as plans and applies. It does nothing to the file that declares the value, so anyone who can read the repository can read the key. Remove it from the code, rotate it, and supply it at run time, for example from Vault or a sensitive HCP Terraform variable.

#### Distractor Analysis
- **Why A is incorrect**: The default is plain text in the `.tf` file, and `sensitive = true` does not change the file.
- **Why C is incorrect**: A sensitive variable can have a default. Terraform accepts it, which is why this mistake is easy to make.
- **Why D is incorrect**: State stores the value in plain text too. Marking a value sensitive never encrypts it.
</details>

---
