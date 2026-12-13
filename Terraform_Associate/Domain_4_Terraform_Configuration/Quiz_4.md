# Domain 4 — Quiz 4: Terraform Configuration

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 20 exam-style questions (12 multiple choice · 4 multiple answer · 4 true/false) · about 1 minute each · answers hidden · full distractor analysis

---

### Question 1 (Objective 4a)

`data "aws_vpc" "app"` filters on the tag `Environment = "prod"`, and two VPCs in the region carry that tag.

**What happens during the plan?**

- **A.** Terraform picks the VPC that was created most recently
- **B.** The data source returns an error, because a singular lookup must match exactly one VPC
- **C.** Terraform returns both VPCs as a list, and `data.aws_vpc.app.id` returns the first one that matched
- **D.** Terraform creates a third VPC, because the lookup was ambiguous

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What does a singular data source promise? Exactly one object. When the filters match more than one VPC, the AWS provider fails the read and asks for more specific constraints, such as another tag or the VPC ID. Use a plural data source, such as `aws_vpcs`, when several matches are expected.

#### Distractor Analysis
- **Why A is incorrect**: The provider does not guess which match you meant. Some data sources, such as `aws_ami`, offer `most_recent`, but `aws_vpc` does not.
- **Why C is incorrect**: Singular data sources return one object. Plural data sources return lists of IDs.
- **Why D is incorrect**: Data sources never create objects.
</details>

---

### Question 2 (Objective 4b)

`aws_instance.app` and `aws_eip.app` both use `for_each = var.servers`, a map keyed by server name.

**Which value of `instance` in `aws_eip.app` attaches each Elastic IP to the instance with the same key?**

- **A.** `aws_instance.app.id`
- **B.** `aws_instance.app[count.index].id`
- **C.** `values(aws_instance.app)[*].id`
- **D.** `aws_instance.app[each.key].id`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
How do two `for_each` resources pair up? By key. Inside `aws_eip.app`, `each.key` is the current server name, and `aws_instance.app` is a map keyed by the same names, so `aws_instance.app[each.key].id` selects the matching instance. Adding or removing a server affects only that key in both resources.

#### Distractor Analysis
- **Why A is incorrect**: A `for_each` resource is a map of instances with no single `id`.
- **Why B is incorrect**: `count.index` exists only in resources that use `count`.
- **Why C is incorrect**: That is a list of every ID, but `instance` takes one ID.
</details>

---

### Question 3 (Objective 4c)

A root module calls `module "db"`, which declares `variable "instance_class"`. A CI job exports `TF_VAR_instance_class=db.r7g.large`, but the module still uses its default value.

**Why?**

- **A.** `TF_VAR_` sets only root module variables; a child module gets values from its `module` block
- **B.** Environment variables have lower precedence than every default value
- **C.** The variable name must be uppercase, as in `TF_VAR_INSTANCE_CLASS`
- **D.** `TF_VAR_` environment variables are read only by `terraform apply`, and `terraform plan` ignores them

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
How does a child module receive input? Only through the arguments of the `module` block that calls it. `TF_VAR_instance_class` sets a root module variable with that name, if one exists, and nothing more. To pass the value on, declare `variable "instance_class"` in the root and write `instance_class = var.instance_class` in the module block.

#### Distractor Analysis
- **Why B is incorrect**: Environment variables override defaults, so precedence is not the problem.
- **Why C is incorrect**: The part after `TF_VAR_` must match the variable name exactly, and here the name is lowercase.
- **Why D is incorrect**: Both `plan` and `apply` read `TF_VAR_` variables.
</details>

---

### Question 4 (Objective 4d)

A module input receives `{ name = "web", port = 8080, public = true }`. The module needs `port` as a number and `public` as a bool.

**Which type constraint fits?**

- **A.** `map(string)`
- **B.** `map(any)`
- **C.** `object({ name = string, port = number, public = bool })`
- **D.** `map(object({ name = string, port = number, public = bool }))`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Can a map hold a string, a number and a bool? Only by converting them all to one type. A `map(string)` accepts this value but turns `8080` into `"8080"` and `true` into `"true"`. An `object` type gives each attribute its own type, so `port` stays a number and `public` stays a bool, and a missing attribute is reported as an error.

#### Distractor Analysis
- **Why A is incorrect**: The value is accepted only after every attribute is converted to a string.
- **Why B is incorrect**: `map(any)` still needs one element type, so Terraform converts all three values to strings.
- **Why D is incorrect**: That type describes a map whose values are objects, such as `{ web = { name = "web", port = 8080, public = true } }`. Here `"web"`, `8080` and `true` would each have to be an object, so the value is rejected.
</details>

---

### Question 5 (Objective 4e)

```hcl
variable "networks" {
  default = {
    app  = ["10.0.1.0/24", "10.0.2.0/24"]
    data = ["10.0.9.0/24"]
  }
}

locals {
  subnets = flatten([
    for net, cidrs in var.networks : [
      for cidr in cidrs : { network = net, cidr = cidr }
    ]
  ])
}
```

**What is `local.subnets`?**

- **A.** A list of three objects, one for each CIDR block, each with `network` and `cidr`
- **B.** A list of two lists, one for each network, each containing that network's objects
- **C.** A map with the keys `app` and `data`
- **D.** A list of three CIDR strings, because `flatten()` also removes the object wrappers

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What does `flatten()` do to nested lists? It removes the nesting. The outer `for` produces one list per network, and `flatten()` merges them into a single list of three objects. That is exactly the shape you can then turn into a `for_each` map, for example `{ for s in local.subnets : s.cidr => s }`.

#### Distractor Analysis
- **Why B is incorrect**: That is the value before `flatten()` runs.
- **Why C is incorrect**: Square brackets build lists. A map would need braces and keys.
- **Why D is incorrect**: `flatten()` removes only list nesting. Each element is still an object that keeps its `network` attribute.
</details>

---

### Question 6 (Objective 4f)

An engineer writes `depends_on = [aws_iam_role_policy.s3_read.id]` in an instance block.

**What happens?**

- **A.** The instance waits only until the policy's ID is known, not until the policy is fully created
- **B.** The plan fails with an `Invalid depends_on reference` error
- **C.** Terraform ignores the dependency and shows a warning
- **D.** The instance is replaced whenever the policy's ID changes

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What can `depends_on` point at? Whole objects: resources, data sources and modules, such as `aws_iam_role_policy.s3_read` or `module.network`. An attribute reference such as `.id` fails with `Invalid depends_on reference`. Drop the attribute: `depends_on = [aws_iam_role_policy.s3_read]`.

#### Distractor Analysis
- **Why A is incorrect**: Terraform rejects the attribute instead of interpreting it.
- **Why C is incorrect**: It is an error, not a warning.
- **Why D is incorrect**: Replacement triggered by another resource's change is `replace_triggered_by`, a different lifecycle argument.
</details>

---

### Question 7 (Objective 4g)

After an instance is created, the apply must fail if AWS did not assign the instance a public DNS name.

**Which block expresses this?**

- **A.** A `precondition` in the instance's `lifecycle` block that tests `self.public_dns != ""`
- **B.** A `validation` block on the variable that holds the instance's subnet ID
- **C.** A `validation` block inside the instance's `lifecycle` block that tests `self.public_dns != ""`
- **D.** A `postcondition` in the instance's `lifecycle` block that tests `self.public_dns != ""`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Which construct can test the object's real attributes? A `postcondition`, which runs after Terraform plans and applies the resource and can refer to it as `self`. `self.public_dns` is known only after creation, so Terraform evaluates the condition after the apply and reports an error, skipping dependent resources, if the value is empty.

#### Distractor Analysis
- **Why A is incorrect**: A precondition runs before the instance exists and cannot use `self` (`Invalid "self" reference`).
- **Why B is incorrect**: A variable validation checks inputs, not values that AWS assigns.
- **Why C is incorrect**: `validation` blocks belong to input variables. Inside a resource's `lifecycle` block, Terraform rejects one with `Unsupported block type`.
</details>

---

### Question 8 (Objective 4h)

`var.api_key` is sensitive. A root output must show only the key's length, which is not secret, without marking the output `sensitive`.

**Which value works?**

- **A.** `length(var.api_key)`
- **B.** `sensitive(length(var.api_key))`
- **C.** `nonsensitive(length(var.api_key))`
- **D.** `tostring(length(var.api_key))`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Is the length of a sensitive value sensitive? To Terraform, yes. Anything derived from a sensitive value inherits the marking, so a plain `length(var.api_key)` makes the output fail with `Output refers to sensitive values`. When you know that a derived value reveals nothing secret, `nonsensitive()` removes the marking. Never use it on the secret itself.

#### Distractor Analysis
- **Why A is incorrect**: The derived length is still marked sensitive, so the output would need `sensitive = true`.
- **Why B is incorrect**: `sensitive()` adds the marking, the opposite of what is needed.
- **Why D is incorrect**: Converting the type does not remove the sensitive marking.
</details>

---

### Question 9 (Objective 4a)

**Which TWO statements about data sources are true? (Select TWO)**

- **A.** A data source can use `count` or `for_each` to read several objects
- **B.** The results of a data source are recorded in state
- **C.** A data source creates the object it describes if that object does not exist
- **D.** `terraform destroy` deletes the objects that data sources read
- **E.** Data sources are read only during `terraform apply`, never during `terraform plan`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, B**

#### Explanation
How do data sources behave? Like read-only resources. They support `count`, `for_each` and `depends_on`. They are read during planning, or during apply when their arguments are unknown until then, and their latest results are stored in state with the mode `data`. They never create, change or delete anything.

#### Distractor Analysis
- **Why C is incorrect**: A data source that finds nothing returns an error. It never creates the object.
- **Why D is incorrect**: Destroy affects only managed resources. Objects that data sources read are left alone.
- **Why E is incorrect**: Data sources are normally read during planning.
</details>

---

### Question 10 (Objective 4b)

`module "app"` is called with `for_each = toset(["web", "api"])`, and the module declares `output "url"`.

**Which TWO expressions are valid? (Select TWO)**

- **A.** `module.app.web.url`
- **B.** `module.app[*].url`
- **C.** `module.app["web"].url`
- **D.** `module.app.url["web"]`
- **E.** `[for m in module.app : m.url]`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: C, E**

#### Explanation
What is `module.app` when the call uses `for_each`? A map of module instances keyed by `"web"` and `"api"`. Select one instance with `module.app["web"]` and then read its output, or iterate over the map with a `for` expression to collect every URL.

#### Distractor Analysis
- **Why A is incorrect**: Instance keys are selected with brackets, not with attribute syntax.
- **Why B is incorrect**: As with a `for_each` resource, a map of module instances cannot be splatted directly. Use `values(module.app)[*].url`.
- **Why D is incorrect**: Select the instance first, then the output.
</details>

---

### Question 11 (Objective 4c)

A root output `db_password` is declared with `sensitive = true`.

**Which TWO commands print its plaintext value? (Select TWO)**

- **A.** `terraform output`
- **B.** `terraform output -raw db_password`
- **C.** `terraform apply`
- **D.** `terraform output -json`
- **E.** `terraform plan`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: B, D**

#### Explanation
What does `sensitive = true` protect against? Accidental display in normal listings. `terraform output` with no arguments shows `<sensitive>`, and plan and apply output redact the value too. It is not access control: asking for the value explicitly, with `terraform output -raw db_password`, `terraform output db_password` or `terraform output -json`, prints it, and anyone who can read the state can read it.

#### Distractor Analysis
- **Why A is incorrect**: The full listing redacts the value as `<sensitive>`.
- **Why C is incorrect**: The apply output shows the value as `<sensitive>`.
- **Why E is incorrect**: The plan shows the value as `(sensitive value)`.
</details>

---

### Question 12 (Objective 4c)

**True or False:** A value declared in a `locals` block can be overridden for one run with `-var`.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
What is the difference between a local and a variable? A local value is an internal name for an expression, computed from the configuration, with no external input. `-var`, variable files and `TF_VAR_` set only input variables, and `-var` with a name that no variable declares fails with `Value for undeclared variable`. If callers need to change the value, make it a variable.

#### Distractor Analysis
- **Why A (True) is incorrect**: Locals cannot be set from outside the module.
</details>

---

### Question 13 (Objective 4d)

A variable has `type = tuple([string, number, bool])`.

**Which value satisfies the type?**

- **A.** `["web", 2, true]`
- **B.** `["web", true, 2]`
- **C.** `["web", 2]`
- **D.** `{ name = "web", count = 2, public = true }`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What does a tuple type fix? Both the number of elements and the type at each position. `["web", 2, true]` has three elements whose types match string, number and bool, in that order.

#### Distractor Analysis
- **Why B is incorrect**: The second position must be a number and the third a bool, and `true` cannot become a number. Terraform rejects the value.
- **Why C is incorrect**: The tuple requires exactly three elements.
- **Why D is incorrect**: An object is not a tuple. Tuples are sequences, written with brackets.
</details>

---

### Question 14 (Objective 4e)

**What does `cidrsubnet("10.0.0.0/16", 8, 2)` return?**

- **A.** `"10.0.0.2/24"`
- **B.** `"10.2.0.0/16"`
- **C.** `"10.0.8.0/24"`
- **D.** `"10.0.2.0/24"`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
How do the arguments work? The second argument adds 8 bits to the `/16` prefix, producing `/24` subnets, and the third selects subnet number 2 among them. Counting from `10.0.0.0/24` (0) and `10.0.1.0/24` (1), subnet 2 is `10.0.2.0/24`. Combined with `count.index`, this carves one subnet per instance out of a VPC range.

#### Distractor Analysis
- **Why A is incorrect**: That looks like a host address. `cidrsubnet()` returns subnet network addresses, and `cidrhost()` returns host addresses.
- **Why B is incorrect**: The prefix grows by 8 bits. It does not stay `/16`.
- **Why C is incorrect**: `8` is the number of new bits, not the subnet number.
</details>

---

### Question 15 (Objective 4e)

**True or False:** When `for_each` is set to a set of strings, `each.key` and `each.value` are the same value.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
What are the key and the value of a set element? A set has no separate keys, so Terraform uses each element as both. With `for_each = toset(["web", "api"])`, the instance `["web"]` has `each.key = "web"` and `each.value = "web"`. With a map, `each.value` is the map value instead.

#### Distractor Analysis
- **Why B (False) is incorrect**: For a set, both refer to the element itself.
</details>

---

### Question 16 (Objective 4f)

An instance's software is configured from `terraform_data.app_config`, whose `input` holds the application configuration. The instance must be replaced whenever that configuration changes, even though no argument of the instance changes.

**Which setting does this?**

- **A.** `depends_on = [terraform_data.app_config]` in the instance
- **B.** `lifecycle { replace_triggered_by = [terraform_data.app_config] }` in the instance
- **C.** `lifecycle { create_before_destroy = true }` in the `terraform_data.app_config` resource
- **D.** `lifecycle { ignore_changes = all }` in the instance

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
How do you tie one resource's replacement to a change in another? With `replace_triggered_by`. When a listed resource is updated or replaced, or a listed attribute changes, Terraform plans to replace this instance too. A `terraform_data` resource is a common target, because changing its `input` updates it.

#### Distractor Analysis
- **Why A is incorrect**: `depends_on` orders operations but never causes replacement.
- **Why C is incorrect**: That changes how the configuration resource itself is replaced, not the instance.
- **Why D is incorrect**: `ignore_changes = all` prevents updates. It never causes replacement.
</details>

---

### Question 17 (Objective 4f)

**Which TWO statements about `lifecycle { prevent_destroy = true }` are true? (Select TWO)**

- **A.** It stops anyone from deleting the resource in the cloud provider's console
- **B.** It makes `terraform destroy` skip the resource and destroy everything else
- **C.** It blocks in-place updates to the resource's arguments
- **D.** Any plan that would destroy the resource fails with an error
- **E.** Deleting the whole resource block also removes the protection, so the next apply can destroy the object

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: D, E**

#### Explanation
What does the setting guard? Plans. Any plan that includes destroying the resource, including a replacement, fails, and the whole operation stops. The protection lives in the resource block itself, so removing the block removes it, and the object is then destroyed like any other undeclared resource. It has no effect outside Terraform.

#### Distractor Analysis
- **Why A is incorrect**: Terraform cannot block actions taken outside it, such as deleting the resource in a console.
- **Why B is incorrect**: The whole plan fails. Terraform does not skip the resource and continue.
- **Why C is incorrect**: In-place updates are allowed. Only destruction is blocked.
</details>

---

### Question 18 (Objective 4g)

After each apply, the team wants Terraform to call the application's health endpoint and report a problem, but a failing endpoint must never block a plan or apply.

**Which construct fits?**

- **A.** A `postcondition` on the load balancer that calls the endpoint and tests its HTTP status code
- **B.** A `validation` block on the variable that holds the endpoint URL
- **C.** A `check` block with a scoped `http` data source and an `assert` on its status code
- **D.** A `precondition` in an output that exposes the endpoint URL

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Which custom condition only warns? The `check` block. Its scoped data source, such as a `data "http" "health"` block declared inside it, is read at the end of plan and apply, and a failing `assert`, or a failing read, is reported as a warning. That makes it suitable for ongoing health checks, and HCP Terraform can also evaluate checks continuously.

#### Distractor Analysis
- **Why A is incorrect**: A failed postcondition is an error that stops dependent operations.
- **Why B is incorrect**: A validation checks input values and cannot call the endpoint, and its failures are errors.
- **Why D is incorrect**: A failed output precondition is an error that blocks the run.
</details>

---

### Question 19 (Objective 4g)

**True or False:** A variable's `error_message` can include the value that failed validation, as in `error_message = "${var.env} is not allowed."`.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
Must `error_message` be a fixed string? No. It is a string template that can refer to the variable being validated, so a failing run prints a message such as `Production is not allowed.`. Showing the rejected value makes the error easier to fix, especially when the value comes from a CI pipeline.

#### Distractor Analysis
- **Why B (False) is incorrect**: `error_message` accepts a template, and the template can refer to the variable that it validates.
</details>

---

### Question 20 (Objective 4h)

**True or False:** Terraform stores a hash of a write-only argument's value in state so that it can detect when the value changes.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
How does Terraform know when to send a new write-only value? It doesn't compare values at all. Write-only arguments such as `password_wo` are sent to the provider during apply and never persisted. A companion version argument, such as `password_wo_version`, is a normal stored argument, and incrementing it is what makes Terraform send the new value.

#### Distractor Analysis
- **Why A (True) is incorrect**: Nothing derived from a write-only value is persisted, not even a hash.
</details>

---
