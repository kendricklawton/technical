# Domain 5 — Quiz 2: Terraform Modules

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 10 exam-style questions (6 multiple choice · 2 multiple answer · 2 true/false) · about 1 minute each · answers hidden · full distractor analysis

---

### Question 1 (Objective 5a)

A team publishes its GitHub repository `acme/terraform-google-network` to the public Terraform Registry under the namespace `acme`.

**Which `source` value consumes the module?**

- **A.** `acme/terraform-google-network`
- **B.** `registry.terraform.io/acme/terraform-google-network`
- **C.** `acme/network/google`
- **D.** `acme/google/network`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
How does the registry turn a repository name into a module address? The repository must be named `terraform-<PROVIDER>-<NAME>`, and the module is consumed as `<NAMESPACE>/<NAME>/<PROVIDER>`. For `terraform-google-network`, the name is `network` and the provider is `google`, so the source is `acme/network/google`, with a `version` argument to choose a release.

#### Distractor Analysis
- **Why A is incorrect**: The repository name is not the registry address. A registry address has three parts: namespace, name and provider.
- **Why B is incorrect**: Adding the public registry's hostname is allowed, as in `registry.terraform.io/acme/network/google`, but the name and provider must still be separate parts of the address.
- **Why D is incorrect**: The order is namespace, then name, then provider.
</details>

---

### Question 2 (Objective 5b)

`modules/app` declares `variable "port" { type = number }`. The root module calls the module with `port = "eighty"`.

**What happens when you run `terraform plan`?**

- **A.** The child receives `0`, because a string that cannot be converted becomes the zero value
- **B.** The child ignores the argument and uses the variable's default value, if it has one
- **C.** Planning succeeds, and the error appears only when a resource in the child reads `var.port`
- **D.** Planning fails with `Invalid value for input variable` on the root's `module` block

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Where are module inputs type-checked? At the module boundary. Terraform converts each argument in the `module` block to the type that the child declares, and `"eighty"` cannot become a number. The error points at the `port` line of `module "app"` in the root and names `module.app.var.port`, so the caller knows which value to fix.

#### Distractor Analysis
- **Why A is incorrect**: Terraform never substitutes a zero value. A failed conversion is an error.
- **Why B is incorrect**: A default applies only when the caller omits the argument. An invalid value is an error, not a reason to fall back.
- **Why C is incorrect**: Conversion happens when the value enters the module, whether or not anything in the module uses it.
</details>

---

### Question 3 (Objective 5c)

The module `network` declares two outputs, `vpc_id` and `subnet_ids`. The root module declares:

```hcl
output "network" {
  value = module.network
}
```

**What does the `network` output contain after an apply?**

- **A.** An object with one attribute per output, `vpc_id` and `subnet_ids`
- **B.** An error, because a module must be referenced through one of its outputs
- **C.** A list of every resource that the module manages, with all of its attributes
- **D.** The address `module.network` as a string, because modules have no value

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What is `module.network` on its own? An object whose attributes are the module's outputs, so `module.network.vpc_id` is just one attribute of it. Returning the whole object passes every output at once, which is handy when another module needs several of them. Resources inside the module stay hidden unless an output exposes them.

#### Distractor Analysis
- **Why B is incorrect**: The whole module object is a valid value. Referencing a single output is only one way to use it.
- **Why C is incorrect**: Only outputs are visible from outside a module. Its resources never appear in the object.
- **Why D is incorrect**: `module.network` evaluates to the object of outputs, not to a string.
</details>

---

### Question 4 (Objective 5d)

One configuration calls the registry module `terraform-aws-modules/vpc/aws` twice: `module "legacy"` with `version = "~> 4.0"`, and `module "main"` with `version = "~> 5.0"`.

**What does `terraform init` do?**

- **A.** It fails, because one configuration can use only one version of a module
- **B.** It installs a 4.x release for `legacy` and a 5.x release for `main`
- **C.** It installs the newest 5.x release for both blocks and prints a warning
- **D.** It installs a release that satisfies the first block and reuses it for the second

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
How does Terraform resolve module versions? Separately for each `module` block. Every call gets its own copy under `.terraform/modules`, chosen by its own constraint, so `legacy` can stay on 4.x while `main` uses 5.x. Providers work differently: one version of each provider serves the whole configuration, so both module releases must accept the same AWS provider version.

#### Distractor Analysis
- **Why A is incorrect**: That rule applies to providers, not modules. Two blocks can call different releases of the same module.
- **Why C is incorrect**: `~> 4.0` excludes every 5.x release, and Terraform honours each block's constraint.
- **Why D is incorrect**: Each `module` block is installed and checked on its own, so a release chosen for one block is not reused for another.
</details>

---

### Question 5 (Objective 5a)

**True or False:** A module cannot come from a private Git repository, because `terraform init` downloads module sources only from public locations.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
How does `terraform init` fetch a Git source? It runs `git` on the local machine, so any credentials that Git can use work for private repositories, such as an SSH key for `git@github.com:acme/terraform-aws-vpc.git` or an HTTPS credential helper. CI runners need the same access, for example a deploy key.

#### Distractor Analysis
- **Why A (True) is incorrect**: Private repositories are a common module source. Terraform relies on Git's own authentication instead of requiring public access.
</details>

---

### Question 6 (Objective 5b)

The root module calls `module "network"` and `module "app"`. Resources in `app` must use the ID of a subnet that `network` creates.

**What is required?**

- **A.** Reference `module.network.aws_subnet.app.id` directly from the resources inside `app`
- **B.** Declare `variable "subnet_id"` in `network`, then read it from `app` as `var.subnet_id`
- **C.** An output in `network`, a variable in `app`, and `subnet_id = module.network.subnet_id` on `app`
- **D.** Store the ID in a `locals` block in the root module, which both child modules can then read as a local value

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
How do two sibling modules share a value? Only through their parent. `network` exposes the ID with an output, `app` accepts it with an input variable, and the root connects them with `subnet_id = module.network.subnet_id` in the `module "app"` block. The reference also makes the resources in `app` that use the ID wait for the subnet.

#### Distractor Analysis
- **Why A is incorrect**: Code inside a module can refer only to its own objects. `module.network` does not exist inside `app`.
- **Why B is incorrect**: Variables carry values into a module, not out of it, and `app` cannot see the variables of `network`.
- **Why D is incorrect**: Local values are private to the module that declares them, so the child modules cannot read the root's locals.
</details>

---

### Question 7 (Objective 5c)

**Which TWO meta-arguments can a `module` block use? (Select TWO)**

- **A.** `for_each`
- **B.** `lifecycle`
- **C.** `provider`
- **D.** `alias`
- **E.** `depends_on`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, E**

#### Explanation
Which meta-arguments do module blocks share with resources? `count`, `for_each` and `depends_on`. Module blocks also accept `source`, `version` and the `providers` map, which passes provider configurations to the child.

#### Distractor Analysis
- **Why B is incorrect**: In Terraform 1.12, `lifecycle` is a reserved block name in module blocks and is rejected.
- **Why C is incorrect**: A resource selects a configuration with `provider`. A module block passes configurations with the plural `providers` map.
- **Why D is incorrect**: `alias` belongs in `provider` blocks.
</details>

---

### Question 8 (Objective 5d)

A module is published to the public Terraform Registry from its GitHub repository.

**Which Git tag makes the registry publish a new release?**

- **A.** `v1.3.0`
- **B.** `release-1.3`
- **C.** `1.3`
- **D.** `latest`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
How does the registry find releases? From Git tags that are valid semantic versions, `X.Y.Z` with an optional leading `v`, such as `v1.3.0` or `1.3.0`. Commits and other tags publish nothing. Callers then choose a release with the `version` argument.

#### Distractor Analysis
- **Why B is incorrect**: `release-1.3` is not a semantic version.
- **Why C is incorrect**: A semantic version needs three parts: major, minor and patch.
- **Why D is incorrect**: `latest` is not a version, and the registry reads versions only from semantic version tags.
</details>

---

### Question 9 (Objective 5c)

**True or False:** Each child module keeps its resources in a state file separate from the root module's state.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
Where do module resources live? In the same state as the rest of the configuration, under addresses that start with the module path, such as `module.network.aws_vpc.main`. A configuration has one state for each workspace, however many modules it calls.

#### Distractor Analysis
- **Why A (True) is incorrect**: Modules organize configuration, not state. Their resources are recorded in the root configuration's state.
</details>

---

### Question 10 (Objective 5a)

**Which TWO module sources does `terraform init` download into `.terraform/modules`? (Select TWO)**

- **A.** `./modules/vpc`
- **B.** `terraform-aws-modules/vpc/aws`
- **C.** `../shared/vpc`
- **D.** `git::https://github.com/acme/terraform-aws-vpc.git?ref=v1.0.0`
- **E.** `./vendor/terraform-aws-vpc`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: B, D**

#### Explanation
Which sources need to be downloaded? Remote ones, such as registry modules, Git repositories, HTTP archives and S3 or GCS buckets. `terraform init` fetches them into `.terraform/modules`. Local paths that start with `./` or `../` are read where they are, so edits to them take effect on the next plan without running `init` again.

#### Distractor Analysis
- **Why A is incorrect**: A local path is read in place. It is never copied.
- **Why C is incorrect**: `../` also marks a local path, which is read in place.
- **Why E is incorrect**: A vendored copy in the repository is still a local path, read in place.
</details>

---
