# Domain 2 — Quiz 4: Terraform Fundamentals

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 11 exam-style questions (7 multiple choice · 2 multiple answer · 2 true/false) · about 1 minute each · answers hidden · full distractor analysis

---

### Question 1 (Objective 2a)

A CI runner runs `terraform init` in 40 working directories that all use the same AWS provider version, and it downloads the same provider package every time.

**Which setting lets the working directories reuse one downloaded copy?**

- **A.** Set `TF_DATA_DIR` to one shared directory for all of the working directories
- **B.** Run `terraform init -upgrade` once, before the other directories are initialized
- **C.** Set `TF_PLUGIN_CACHE_DIR`, or `plugin_cache_dir` in the CLI configuration file
- **D.** Commit one working directory's `.terraform` folder and copy it into the others

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Where can Terraform look before downloading a provider? In a plugin cache directory. With `TF_PLUGIN_CACHE_DIR` or `plugin_cache_dir` set, `terraform init` saves each provider package to the cache once and then links or copies it into every working directory that needs it. The lock file's checksums still verify each cached package.

#### Distractor Analysis
- **Why A is incorrect**: `TF_DATA_DIR` relocates one working directory's `.terraform` data, which also records backend settings and installed modules. Sharing it across 40 configurations mixes their settings.
- **Why B is incorrect**: `-upgrade` changes which versions are selected. It caches nothing for other directories.
- **Why D is incorrect**: `.terraform` holds platform-specific binaries and per-directory metadata. It is not meant to be committed or shared.
</details>

---

### Question 2 (Objective 2b)

A CI pipeline needs AWS credentials for Terraform, and the security team forbids long-lived access keys in code.

**Which approach follows HashiCorp's guidance?**

- **A.** Leave credentials out of the provider block and let the provider read short-lived credentials from its environment
- **B.** Set `access_key` and `secret_key` in the provider block from input variables marked `sensitive`
- **C.** Store the keys in a `terraform.tfvars` file on the runner and add that file to `.gitignore` so that it is never committed
- **D.** Put the keys in the `backend` block so that the provider and the backend can share them

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Where should provider credentials come from? From outside the configuration. Providers read standard sources such as environment variables, shared configuration files, instance or workload identity, and OIDC federation, so the provider block can stay free of secrets. Credentials issued per run, such as a role assumed with the CI system's OIDC token or HCP Terraform dynamic provider credentials, leave nothing long-lived to leak.

#### Distractor Analysis
- **Why B is incorrect**: The keys are still long-lived static secrets that someone must store, pass in and rotate, which is exactly what the security team forbids. Marking the variables `sensitive` does not change the kind of credential.
- **Why C is incorrect**: The keys are still long-lived static secrets on disk, which is exactly what is forbidden, and an ignored file is easy to leak.
- **Why D is incorrect**: Backend settings configure only state storage. They never configure the provider, and they cannot use variables, so the keys would be hard-coded.
</details>

---

### Question 3 (Objective 2c)

A root module calls `module "app"` with `for_each = toset(["us-east-1", "us-west-2"])`, and each instance must deploy to its own region.

**How can this be done in Terraform 1.12?**

- **A.** Set `providers = { aws = aws[each.key] }` in the module block
- **B.** Write one module block per region, each passing its own aliased configuration in `providers`
- **C.** Add `for_each` to the root's `provider "aws"` block, and select a configuration by key
- **D.** Add a `provider "aws"` block to the child module, with its `region` taken from an input variable

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Can provider configurations differ between the instances of one module block? Not in Terraform 1.12. The `providers` map takes static references, such as `aws.west`, so every instance created by `for_each` receives the same configurations. Declare an aliased provider configuration for each region, and write one module block per region that passes it.

#### Distractor Analysis
- **Why A is incorrect**: Provider references must be static. Indexing one with `each.key` fails with `Invalid provider configuration reference`.
- **Why C is incorrect**: In Terraform 1.12, `for_each` is a reserved argument name in provider blocks.
- **Why D is incorrect**: A module that contains its own provider configuration cannot be called with `for_each`.
</details>

---

### Question 4 (Objective 2d)

**Which TWO are recorded in a Terraform state file? (Select TWO)**

- **A.** The provider versions and checksums selected by `terraform init`
- **B.** The root module's output values
- **C.** Resource attribute values, including those marked `sensitive`, in plain text
- **D.** Values returned by ephemeral resources during the run
- **E.** The contents of the `.tfvars` files used for the last apply

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: B, C**

#### Explanation
What must state remember between runs? Everything Terraform needs to plan the next change: each resource instance's attributes (sensitive ones included, in plain text), its dependencies and its provider configuration. It also stores the root module's output values, so that `terraform output` and `terraform_remote_state` can read them. Values from ephemeral resources are deliberately never written to state or plan files.

#### Distractor Analysis
- **Why A is incorrect**: Provider versions and checksums live in `.terraform.lock.hcl`.
- **Why D is incorrect**: Ephemeral values exist only during a run, and Terraform never persists them.
- **Why E is incorrect**: State stores the resulting attributes of resources, not input variables or the files that set them.
</details>

---

### Question 5 (Objective 2a)

**Which TWO statements about the dependency lock file are true? (Select TWO)**

- **A.** It records registry module versions so that `init` installs exactly the same modules again
- **B.** Each child module directory gets its own `.terraform.lock.hcl` file
- **C.** Deleting it before each CI run is recommended so that providers stay current
- **D.** It records the selected version and package checksums of each provider
- **E.** It lives in the root module's directory and also covers providers that child modules require

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: D, E**

#### Explanation
What does the lock file cover? Provider selections for the whole configuration: one version per provider, with the checksums used to verify its packages. It lives in the root module's directory, because the root makes the final selection after combining every child module's constraints. Module versions are not locked, so pin exact module versions when you need repeatable installs.

#### Distractor Analysis
- **Why A is incorrect**: Modules are not recorded. A fresh `init` installs the newest module version that matches each constraint.
- **Why B is incorrect**: Only the root module has a lock file. The child modules' constraints are merged into it.
- **Why C is incorrect**: Deleting the file throws away reviewed selections and checksums, so each run might install different versions. Upgrade deliberately with `terraform init -upgrade` and commit the result.
</details>

---

### Question 6 (Objective 2b)

You change the `ami` argument of an existing `aws_instance`, and the plan shows `-/+` for the instance with `# forces replacement` next to `ami`.

**Which component decided that this change needs a new instance?**

- **A.** Terraform core, which replaces a resource whenever any of its arguments changes
- **B.** The dependency lock file, which records the arguments that cannot be changed
- **C.** The AWS API, which rejected an in-place update request that Terraform sent while the plan was running
- **D.** The AWS provider, whose response to the plan marks `ami` as requiring replacement

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Who knows whether an instance's image can change in place? The AWS provider. During planning, Terraform core asks the provider how to reach the new configuration, and the provider's answer marks `ami` as requiring replacement. Core then schedules a destroy and a create (`-/+`) instead of an update. For arguments the API can change in place, such as tags, the provider plans an ordinary update.

#### Distractor Analysis
- **Why A is incorrect**: Core plans an in-place update whenever the provider says one is possible. Replacement is the exception.
- **Why B is incorrect**: The lock file holds provider versions and checksums only.
- **Why C is incorrect**: Planning never sends the update to AWS. The decision comes from the provider's schema and planning logic.
</details>

---

### Question 7 (Objective 2c)

**True or False:** A `provider` block can set `region = var.region`, so the same configuration can target a different region in each environment.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
What can a provider block's arguments reference? Values that are known before apply, such as input variables, locals built from them, and data sources that can be read during planning. Setting the region from a variable is a common way to reuse one configuration across environments. A provider block should not depend on a resource attribute that is known only after apply.

#### Distractor Analysis
- **Why B (False) is incorrect**: Provider arguments accept expressions. The restriction is on values that stay unknown until apply, and an input variable is known at plan time.
</details>

---

### Question 8 (Objective 2a)

A `required_providers` entry sets `source = "hashicorp/aws"`.

**Which full source address does Terraform use?**

- **A.** `github.com/hashicorp/terraform-provider-aws`
- **B.** `app.terraform.io/hashicorp/aws`
- **C.** `registry.terraform.io/hashicorp/aws`
- **D.** `releases.hashicorp.com/hashicorp/aws`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
What fills in a missing hostname? A source address has the form `[HOSTNAME/]NAMESPACE/TYPE`, and when the hostname is omitted, Terraform uses the public Terraform Registry at `registry.terraform.io`. A private registry, such as HCP Terraform's, must be named explicitly, for example `app.terraform.io/acme/internal`.

#### Distractor Analysis
- **Why A is incorrect**: GitHub hosts the provider's source code, but Terraform installs providers by registry address, not from repositories.
- **Why B is incorrect**: `app.terraform.io` is the hostname of HCP Terraform's private registry, used only when written explicitly.
- **Why D is incorrect**: Packages may be downloaded from that site, but it is not part of any provider source address.
</details>

---

### Question 9 (Objective 2b)

**True or False:** Every provider used in a configuration must have its own `provider` block.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
What happens to a provider that has no `provider` block? Terraform creates an implied empty configuration for it. Providers such as `hashicorp/random` need no settings, and others, such as `hashicorp/aws`, can take everything they need from environment variables and shared configuration files. Write a `provider` block only when you need settings such as a region or an alias.

#### Distractor Analysis
- **Why A (True) is incorrect**: Provider blocks are optional. Without one, Terraform uses an empty default configuration, and the provider falls back to its own defaults and environment.
</details>

---

### Question 10 (Objective 2c)

```hcl
provider "aws" {
  region = "us-east-1"
}

provider "aws" {
  alias  = "west"
  region = "us-west-2"
}

data "aws_ami" "al2023" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-2023.*-x86_64"]
  }
}

resource "aws_instance" "web" {
  provider      = aws.west
  ami           = data.aws_ami.al2023.id
  instance_type = "t3.micro"
}
```

The apply fails because the image ID cannot be found.

**Why?**

- **A.** `most_recent = true` cannot be combined with a `filter` block
- **B.** The data source uses the default `us-east-1` configuration, so it returns an image ID from the wrong region
- **C.** The instance needs `depends_on = [data.aws_ami.al2023]` so that the image lookup finishes before the instance is created
- **D.** Aliased provider configurations work only for resources, not for data sources

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which configuration does each block use? Each resource and data source chooses its own. The data source has no `provider` argument, so it queries `us-east-1` and returns an AMI ID that exists only there. The instance launches in `us-west-2` through `aws.west`, where that ID does not exist. Adding `provider = aws.west` to the data source fixes it.

#### Distractor Analysis
- **Why A is incorrect**: `most_recent` is designed to pick the newest of several images that match the filters.
- **Why C is incorrect**: The reference to `data.aws_ami.al2023.id` already creates the dependency. The problem is the region, not the order.
- **Why D is incorrect**: Data sources accept the `provider` meta-argument just as resources do, and that is the fix here.
</details>

---

### Question 11 (Objective 2d)

`terraform destroy` completes successfully for a configuration that uses an S3 backend.

**What remains in the backend?**

- **A.** Nothing, because `destroy` deletes the state object along with the infrastructure
- **B.** A state file that lists the destroyed resources as tainted
- **C.** A new, empty state with serial 0 and a new lineage
- **D.** The same state, with a higher serial and no resource instances

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Is the state itself part of the infrastructure? No. `destroy` removes the managed objects and writes a new version of the same state with no resource instances and no outputs. The lineage stays the same and the serial increases, so the state's history continues, and the next apply can create the resources again from it.

#### Distractor Analysis
- **Why A is incorrect**: Terraform never deletes the state object during a destroy. Deleting a workspace is a separate operation.
- **Why B is incorrect**: Tainting marks objects that should be replaced. Destroyed objects are simply removed from state.
- **Why C is incorrect**: The lineage identifies the state for its whole life and does not change, and the serial keeps increasing.
</details>

---
