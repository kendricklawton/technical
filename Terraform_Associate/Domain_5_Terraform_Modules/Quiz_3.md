# Domain 5 — Quiz 3: Terraform Modules

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 10 exam-style questions (6 multiple choice · 2 multiple answer · 2 true/false) · about 1 minute each · answers hidden · full distractor analysis

---

### Question 1 (Objective 5a)

To load a different module directory in each environment, an engineer writes `source = "./modules/${var.env}"`.

**What happens?**

- **A.** Terraform uses the default value of `var.env` when it installs the module
- **B.** Terraform reports an error, because a module `source` must be a literal string
- **C.** Terraform installs the module during `terraform plan`, after it has evaluated the variables
- **D.** The configuration works only when `env` is set with `-var` on the command line

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
When are modules installed? During `terraform init`, before Terraform evaluates any variables, so `source` must be known from the configuration text alone. In Terraform 1.12, a variable reference in `source` or `version` is an error. To vary the module by environment, use a separate root configuration for each environment, or write one module block per option and enable the right one with `count`.

#### Distractor Analysis
- **Why A is incorrect**: Terraform does not evaluate variables, even their defaults, when it reads `source`.
- **Why C is incorrect**: Modules are installed only by `terraform init` or `terraform get`, never by `plan`.
- **Why D is incorrect**: No way of setting the variable makes a variable reference in `source` valid.
</details>

---

### Question 2 (Objective 5b)

```hcl
module "queue" {
  source   = "./modules/queue"
  for_each = toset(["orders", "billing"])
}
```

Inside `modules/queue`, a resource sets `name = "queue-${each.key}"`.

**What happens when you run `terraform validate`?**

- **A.** It succeeds, and each module instance names its queue after its own key
- **B.** It succeeds, but both queues are named `queue-`, because `each.key` is empty in a child module
- **C.** It succeeds, but both queues use the key of the first instance, `billing`
- **D.** It fails with `Reference to "each" in context without for_each`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Where does `each` exist? Only in the block that sets `for_each`, here the `module "queue"` block in the root. Code inside the module cannot see it, so validation fails. Declare `variable "name"` in the module, pass `name = each.key` in the `module` block, and use `"queue-${var.name}"` inside the module.

#### Distractor Analysis
- **Why A is incorrect**: That is the intended result, but the child module cannot read the caller's `each` object. It must receive the key as an input.
- **Why B is incorrect**: `each` is not empty in the child module. It does not exist there at all, which is an error.
- **Why C is incorrect**: Instances never share each other's `each` values, and the child cannot read `each` anyway.
</details>

---

### Question 3 (Objective 5c)

The module `network` contains `aws_subnet.private` with `count = 2`.

**Which address does `terraform state list` show for the first subnet?**

- **A.** `module.network.aws_subnet.private[0]`
- **B.** `aws_subnet.private[0]`
- **C.** `network.aws_subnet.private[0]`
- **D.** `module.network[0].aws_subnet.private`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
How are resources inside a module addressed? The module path comes first, then the resource: `module.<NAME>.<TYPE>.<NAME>[<INDEX>]`. You use the same address with `-target`, `-replace`, the `terraform state` commands and `import` blocks.

#### Distractor Analysis
- **Why B is incorrect**: That address refers to a resource in the root module.
- **Why C is incorrect**: A module path starts with the keyword `module`.
- **Why D is incorrect**: That would be an instance of a module called with `count`. Here the index belongs to the resource, not the module.
</details>

---

### Question 4 (Objective 5d)

Every new machine and CI runner must install exactly release 1.4.2 of a registry module until someone changes the configuration.

**Which `version` argument does this?**

- **A.** `version = "~> 1.4.2"`
- **B.** `version = ">= 1.4.2"`
- **C.** `version = "1.4.2"`
- **D.** `version = "~> 1.4"`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Can the dependency lock file pin a module? No. `.terraform.lock.hcl` records providers only, so each fresh `terraform init` selects the newest release that the constraint allows. Only an exact version, written as `"1.4.2"` or `"= 1.4.2"`, gives every machine the same release.

#### Distractor Analysis
- **Why A is incorrect**: It allows later 1.4.x patch releases, such as 1.4.3.
- **Why B is incorrect**: It allows every newer release, including 2.0.0.
- **Why D is incorrect**: It allows any later 1.x release.
</details>

---

### Question 5 (Objective 5a)

**Which of the following is NOT a supported module source?**

- **A.** An Amazon S3 bucket that holds a zip archive of the module's files
- **B.** A Git repository accessed over SSH, pinned with `?ref=`
- **C.** The HCP Terraform private registry
- **D.** A state file stored in another configuration's backend

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What can a module source point to? A location that holds module code: a local path, the public or a private registry, GitHub, Bitbucket, a generic Git or Mercurial repository, an HTTP URL, or an S3 or GCS bucket. State holds data, not configuration. To read another configuration's outputs, use the `terraform_remote_state` data source, or `tfe_outputs` with HCP Terraform.

#### Distractor Analysis
- **Why A is incorrect**: S3 buckets are supported, with addresses such as `s3::https://s3-eu-west-1.amazonaws.com/examplecorp-terraform-modules/vpc.zip`.
- **Why B is incorrect**: Git over SSH is supported, with addresses such as `git::ssh://git@github.com/acme/vpc.git?ref=v1.2.0`.
- **Why C is incorrect**: Private registry modules are sourced as `<HOSTNAME>/<ORG>/<NAME>/<PROVIDER>`.
</details>

---

### Question 6 (Objective 5b)

**Which TWO statements about a child module's input variables are true? (Select TWO)**

- **A.** A variable with no default must be set in every `module` block that calls the module
- **B.** A child automatically receives values for variables whose names match the root module's variables
- **C.** If a `module` block omits a variable that has a default, the child uses that default
- **D.** A child's variables can be set with `TF_VAR_` environment variables
- **E.** A `module` block can pass any argument, and Terraform ignores the ones the child does not declare

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, C**

#### Explanation
Where does a child's input come from? Only from the arguments of the `module` block that calls it. A variable without a default is required, so leaving it out fails with `Missing required argument`. A variable with a default is optional, and the default applies when the argument is omitted.

#### Distractor Analysis
- **Why B is incorrect**: Matching names mean nothing across modules. Every value must be passed explicitly.
- **Why D is incorrect**: `TF_VAR_` sets root module variables only.
- **Why E is incorrect**: An argument that the child does not declare fails with `Unsupported argument`.
</details>

---

### Question 7 (Objective 5d)

**True or False:** If a `module` block for a registry module has no `version` argument, `terraform init` in a new working directory installs the newest release, even if it is a new major version.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
What does a missing constraint allow? Every release. Without `version`, Terraform selects the latest available release when it installs the module, including a major release with breaking changes. That is why registry modules should always have a version constraint.

#### Distractor Analysis
- **Why B (False) is incorrect**: Terraform does not stay within a major version unless a constraint tells it to.
</details>

---

### Question 8 (Objective 5c)

**True or False:** Two `module` blocks in one configuration cannot use the same `source`; each block needs its own copy of the module's directory.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
How do you build two VPCs from one module? Write two module blocks with different labels, such as `module "vpc_east"` and `module "vpc_west"`, that use the same `source` with different inputs. Each block is a separate instance with its own resource addresses. One block with `count` or `for_each` is an alternative.

#### Distractor Analysis
- **Why A (True) is incorrect**: Reusing one module in many places is the main reason modules exist. Only the block labels must be unique.
</details>

---

### Question 9 (Objective 5d)

A module's latest release is 1.4.2.

**Which TWO changes call for releasing 2.0.0 instead of a minor or patch release? (Select TWO)**

- **A.** Adding an optional input variable with a default value
- **B.** Renaming a required input variable
- **C.** Fixing a typo in a variable's description
- **D.** Adding a new output
- **E.** Removing an output that callers reference

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: B, E**

#### Explanation
What does semantic versioning promise callers? Patch releases fix bugs, minor releases add backward-compatible features, and a new major version signals breaking changes. Renaming a required input breaks every module block that sets it, and removing an output breaks every reference to it. Callers using `~> 1.4` stay on 1.x until they choose to upgrade.

#### Distractor Analysis
- **Why A is incorrect**: Existing callers keep working, because the default applies. That is a minor release.
- **Why C is incorrect**: Nothing changes for callers. That is a patch release at most.
- **Why D is incorrect**: A new output is backward compatible. That is a minor release.
</details>

---

### Question 10 (Objective 5c)

```hcl
module "site" {
  source        = "./modules/site"
  for_each      = var.sites
  instance_type = each.value.instance_type
}
```

`var.sites` is a map keyed by city, such as `paris` and `tokyo`. You change only the `instance_type` of the `paris` entry.

**What does the next plan propose?**

- **A.** Destroying and recreating every instance of the module, because `var.sites` changed
- **B.** Changes only to the resources in `module.site["paris"]` that use `instance_type`
- **C.** Replacing `module.site["paris"]` with a new module instance under a new address
- **D.** An error, because the values in a `for_each` map cannot change after the first apply

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What identifies each module instance? Its map key. The key `paris` has not changed, so `module.site["paris"]` keeps its address, and only the resources inside it that depend on `instance_type` change. `module.site["tokyo"]` is not touched.

#### Distractor Analysis
- **Why A is incorrect**: Each instance depends only on its own entry. The other keys did not change.
- **Why C is incorrect**: An instance's address comes from its key, not from its values.
- **Why D is incorrect**: Changing the values for existing keys is normal. Only keys that cannot be known until apply cause errors.
</details>

---
