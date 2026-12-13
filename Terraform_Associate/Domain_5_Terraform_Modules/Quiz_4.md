# Domain 5 — Quiz 4: Terraform Modules

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 10 exam-style questions (6 multiple choice · 2 multiple answer · 2 true/false) · about 1 minute each · answers hidden · full distractor analysis

---

### Question 1 (Objective 5a)

A module archive, `vpc.zip`, is stored in the private S3 bucket `acme-modules` in `eu-west-1`. CI runners have AWS credentials that can read the bucket.

**Which `source` makes `terraform init` download the archive with those credentials?**

- **A.** `s3::https://s3-eu-west-1.amazonaws.com/acme-modules/vpc.zip`
- **B.** `https://s3-eu-west-1.amazonaws.com/acme-modules/vpc.zip`
- **C.** `git::https://s3-eu-west-1.amazonaws.com/acme-modules/vpc.zip`
- **D.** `acme-modules/vpc/s3`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What does the `s3::` prefix change? It makes Terraform fetch the object with AWS-style authentication, using the usual AWS credential sources, such as environment variables, the shared credentials file or an instance role. The object must be an archive, such as a `.zip` file, which Terraform extracts into `.terraform/modules`.

#### Distractor Analysis
- **Why B is incorrect**: A plain HTTPS URL is fetched without AWS authentication, so the private bucket refuses the request.
- **Why C is incorrect**: `git::` makes Terraform run `git clone`, and an S3 object is not a Git repository.
- **Why D is incorrect**: A three-part address is a registry source, so Terraform looks for `acme-modules/vpc/s3` in the public registry, not in S3.
</details>

---

### Question 2 (Objective 5b)

A child module reads a short-lived database token with an `ephemeral` resource. The root module needs the token to configure the `postgresql` provider.

**How must the child declare the output that returns the token?**

- **A.** With `sensitive = true`, so that the token is redacted in all CLI output
- **B.** With no extra arguments, because module outputs carry ephemeral values automatically
- **C.** With `ephemeral = true`, which is allowed in child module outputs
- **D.** It cannot; an ephemeral value can never leave the module that reads it

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
How does an ephemeral value cross a module boundary? Through an output declared with `ephemeral = true`, which only child modules may have. The caller can then use the value only in ephemeral contexts, such as a provider block, another ephemeral resource or a write-only argument, so it never reaches the plan or state.

#### Distractor Analysis
- **Why A is incorrect**: A sensitive output is still saved in state, so Terraform rejects an ephemeral value in it with `Ephemeral value not allowed`.
- **Why B is incorrect**: The output must declare `ephemeral = true`. Without it, Terraform reports that the output is not declared as returning an ephemeral value.
- **Why D is incorrect**: Ephemeral outputs exist for this purpose. Only root module outputs cannot be ephemeral.
</details>

---

### Question 3 (Objective 5c)

You rename `module "vpc"` to `module "network"` without changing its `source` or inputs, add nothing else, and run `terraform init`.

**What does the next plan propose?**

- **A.** No changes, because the module's source and inputs are unchanged
- **B.** An error, because a module's label cannot change after its first apply
- **C.** Moving each resource to its new address in state automatically, without changing any real infrastructure
- **D.** Destroying every resource under `module.vpc` and creating the same resources under `module.network`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Is the module label part of each resource's address? Yes, as in `module.vpc.aws_vpc.this`. After the rename, state holds `module.vpc` resources that are no longer configured, and the configuration declares `module.network` resources that are not in state, so the plan destroys and recreates everything. Adding a `moved` block with `from = module.vpc` and `to = module.network` records the rename instead, and the plan shows only moves.

#### Distractor Analysis
- **Why A is incorrect**: The source did not change, but every address did.
- **Why B is incorrect**: Labels can change. Without a `moved` block, the change means destroying and recreating.
- **Why C is incorrect**: That happens only after you add a `moved` block. Terraform never infers a rename.
</details>

---

### Question 4 (Objective 5d)

A module is sourced from `git::https://github.com/acme/terraform-aws-vpc.git?ref=v1.4.0`, and the team wants release v1.5.0.

**What should they do?**

- **A.** Add `version = "1.5.0"` to the module block and run `terraform init`
- **B.** Change `?ref=v1.4.0` to `?ref=v1.5.0` and run `terraform init`
- **C.** Run `terraform init -upgrade`, which moves Git sources to their newest tag
- **D.** Run `terraform get -update`, which moves Git sources to their newest tag

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Where is a Git module's version recorded? In its source address, as `?ref=`. Change the reference, run `terraform init` to fetch the new tag, and then review the plan for any changes that the new release introduces.

#### Distractor Analysis
- **Why A is incorrect**: `version` works only with registry sources. With a Git source, `terraform init` fails with `Invalid registry module source address`.
- **Why C is incorrect**: `-upgrade` downloads modules again, but a Git source still checks out the reference in its address, v1.4.0.
- **Why D is incorrect**: `get -update` also downloads the source as written, so it stays at v1.4.0.
</details>

---

### Question 5 (Objective 5a)

**True or False:** `source = "github.com/acme/terraform-aws-vpc"` is a valid module source, even without a `git::` prefix.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
Does Terraform recognize GitHub addresses? Yes. A `github.com` address without a prefix is treated as a Git repository automatically. Add `?ref=` to pin a tag, branch or commit, for example `github.com/acme/terraform-aws-vpc?ref=v1.2.0`.

#### Distractor Analysis
- **Why B (False) is incorrect**: The `git::` prefix is needed for other Git hosts, but GitHub addresses are recognized without it.
</details>

---

### Question 6 (Objective 5d)

**True or False:** `version = ">= 2.0.0"` does not select the prerelease `3.0.0-rc1`; only an exact constraint, such as `version = "3.0.0-rc1"`, can select it.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
How does Terraform treat prerelease versions, which have a suffix such as `-rc1`? It selects them only through an exact version constraint, written with `=` or with no operator. Inexact operators, such as `>=` and `~>`, never match a prerelease, so a team cannot pick up a release candidate by accident.

#### Distractor Analysis
- **Why B (False) is incorrect**: `3.0.0-rc1` is higher than `2.0.0`, but prereleases are excluded from every inexact constraint. Only `version = "3.0.0-rc1"` selects it.
</details>

---

### Question 7 (Objective 5b)

**Which TWO statements about child module outputs are true? (Select TWO)**

- **A.** Marking a child output `sensitive = true` keeps its value out of state
- **B.** After apply, `terraform output` lists the outputs of every child module
- **C.** A root output that returns a child's sensitive output must also set `sensitive = true`
- **D.** A child output can return any value from inside the child, such as a resource attribute, a local value or an input variable
- **E.** Output blocks must be placed in a file named `outputs.tf`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: C, D**

#### Explanation
What do outputs do at a module boundary? They are a child's only interface to its caller, and they can expose anything that the child can reference. The sensitive marking travels with the value, so a root output that exposes a sensitive child output fails with `Output refers to sensitive values` unless it also sets `sensitive = true`.

#### Distractor Analysis
- **Why A is incorrect**: `sensitive` only redacts the value in CLI output. The value is still stored in state.
- **Why B is incorrect**: `terraform output` shows root module outputs only. To expose a child's value, return it from a root output.
- **Why E is incorrect**: File names are a convention. Terraform reads every `.tf` file in the module's directory.
</details>

---

### Question 8 (Objective 5d)

**Which TWO statements about registry module versions are true? (Select TWO)**

- **A.** `version` accepts the same operators as provider constraints, such as `~>` and `!=`
- **B.** `version = "~> 2.1"` selects 3.0.0 as soon as it is published
- **C.** `terraform plan` installs a newer matching release when the registry publishes one
- **D.** `.terraform.lock.hcl` records provider versions only, so module versions are not locked
- **E.** `required_version` in the `terraform` block also constrains registry module versions

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, D**

#### Explanation
How are module versions controlled? Only by each `module` block's `version` constraint, which uses the same syntax as provider constraints, such as `~> 2.1` or `>= 2.1.0, != 2.4.0`. The dependency lock file covers providers only, so a fresh `terraform init` can install a newer module release that still matches the constraint. Pin an exact version when you need every run to use the same release.

#### Distractor Analysis
- **Why B is incorrect**: `~> 2.1` means at least 2.1 and below 3.0, so 3.0.0 is excluded.
- **Why C is incorrect**: Modules are installed only by `terraform init` (or `terraform get`). A plan uses what is already installed.
- **Why E is incorrect**: `required_version` constrains the Terraform CLI version, not modules or providers.
</details>

---

### Question 9 (Objective 5c)

The root module calls `module "app"`, and `app` calls `module "db"`. The `db` module declares `output "endpoint"`.

**How can the root module use the endpoint?**

- **A.** Reference `module.app.module.db.endpoint`
- **B.** Reference `module.db.endpoint` directly, because the outputs of nested modules are visible to the root module
- **C.** Add `output "db_endpoint" { value = module.db.endpoint }` to `app`, then reference `module.app.db_endpoint`
- **D.** Add `depends_on = [module.app]` to the root output, then reference `module.db.endpoint`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Which outputs can a module see? Only those of the modules it calls directly. The root sees `app`'s outputs but nothing inside `app`, so `app` must pass the value up with an output of its own. Nesting works the same way at every level.

#### Distractor Analysis
- **Why A is incorrect**: Terraform reports `Unsupported attribute`, because `module.app` has no attribute named `module`.
- **Why B is incorrect**: The root has no module named `db`. That module is called inside `app`.
- **Why D is incorrect**: `depends_on` changes the order of operations. It never makes values visible.
</details>

---

### Question 10 (Objective 5a)

A configuration uses `source = "app.terraform.io/acme/vpc/aws"`. On a new workstation, `terraform init` fails because it is not authorized to download the module.

**Which command fixes this?**

- **A.** `terraform login`
- **B.** `terraform init -upgrade`
- **C.** `terraform get -update`
- **D.** `terraform login registry.terraform.io`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
How does the CLI authenticate to a private registry? With an API token for that hostname. `terraform login` defaults to `app.terraform.io`, opens a browser to create a token, and saves it in the CLI credentials file, and `terraform init` then uses it to download the module. In automation, set the `TF_TOKEN_app_terraform_io` environment variable instead.

#### Distractor Analysis
- **Why B is incorrect**: Asking for newer versions does not help when the CLI has no credentials.
- **Why C is incorrect**: `terraform get -update` needs the same credentials and fails the same way.
- **Why D is incorrect**: The module is hosted on `app.terraform.io`, so the token must be for that hostname. The public registry needs no login.
</details>

---
