# Terraform Associate (004) — Practice Exam 1: IaC, Fundamentals, Core Workflow & Configuration

**Difficulty:** Advanced practice for the 004 objectives. Use the scenario’s constraints to distinguish plausible answers.
**Format:** 25 questions · multiple choice, multiple answer ("Select TWO") and true/false
**Time Allowed:** 30 minutes
**Passing Target:** 20 / 25 (80%)
**Objectives:** 1a–1c ×3 · 2a–2d ×5 · 3a–3g ×8 · 4a–4h ×9 (Terraform 1.12)

**How to use:** Answer all 25 questions before opening the answer key at the end. Mark every question you guessed, and read the explanation for it even if you got it right.

---

## Question 1 (Objective 1a)

A team replaced an hourly Python script with Terraform. The script counted EC2 instances tagged `role=worker` and launched or terminated instances until exactly four existed. The configuration now declares `aws_instance.worker` with `count = 4`, all tagged `role=worker`, and has been applied. An engineer then launches a fifth instance with the same `role=worker` tag from the console.

**What does the next `terraform plan` propose for the fifth instance?**

- A. Terminating it, because Terraform enforces exactly four instances that carry the `role=worker` tag
- B. Adopting it as `aws_instance.worker[4]`, because Terraform imports matching tagged instances
- C. Nothing, because Terraform manages only the objects recorded in its state, and this one is not
- D. An error, because the number of tagged instances no longer matches `count` until it is imported

---

## Question 2 (Objective 1b)

After a failed recovery drill, auditors want to know which changes to the recovery environment reviewers approved and whether engineers can recreate that environment next quarter. The team is moving its configuration into Git.

**Which TWO benefits does managing this infrastructure as code with Terraform provide? (Select TWO)**

- A. Each change can be reviewed as a code diff and an execution plan before anything is modified
- B. Each apply becomes transactional, so a failed change rolls back all the resources it touched
- C. The same versioned code can rebuild an environment consistently, for example during disaster recovery
- D. Configuration written for one cloud's resources runs unchanged against another cloud's provider
- E. Changes in the cloud console become impossible once Terraform manages a resource

---

## Question 3 (Objective 1c)

A platform team's onboarding process creates an AWS Application Load Balancer, a VMware vSphere virtual machine in the company data center, and a GitHub repository whose description includes the load balancer's DNS name.

**True or False:** One Terraform configuration can create all three in a single `terraform apply`, and Terraform creates the load balancer before the repository because the repository references the load balancer's attribute.

- A. True
- B. False

---

## Question 4 (Objective 2a)

A shared module must work with every `hashicorp/aws` 5.x release from 5.20 onward. Version 6.0 contains breaking changes, so the module must never be used with 6.0 or later.

**Which version constraint expresses exactly this requirement?**

- A. `version = "~> 5.20.0"`
- B. `version = ">= 5.20"`
- C. `version = "5.20"`
- D. `version = "~> 5.20"`

---

## Question 5 (Objective 2a)

A reviewer notices that a pull request modifies `.terraform.lock.hcl`.

**Which TWO kinds of information does that file record? (Select TWO)**

- A. The exact version selected for each provider
- B. The exact version selected for each registry module
- C. The Terraform CLI version that last ran `terraform init`
- D. Checksums of the provider packages that are trusted
- E. The backend settings supplied with `-backend-config`

---

## Question 6 (Objective 2b)

A CI runner in an air-gapped network (`linux_amd64`) cannot reach `registry.terraform.io`. Its pipeline must still install the exact providers that the configuration and lock file require.

**Which approach lets `terraform init` succeed on the runner?**

- A. Copy the `.terraform` directory from an engineer's macOS laptop into the runner's working directory
- B. Mirror with `terraform providers mirror -platform=linux_amd64 packages`, copy the packages in, and configure a `filesystem_mirror`
- C. Run `terraform init -backend=false`, which installs providers without contacting any registry
- D. Run `terraform providers lock -platform=linux_amd64` on the runner to download the Linux packages

---

## Question 7 (Objective 2c)

A configuration deploys everything to `eu-west-1` through its default AWS provider. It also declares:

```hcl
provider "aws" {
  alias  = "us_east_1"
  region = "us-east-1"
}
```

CloudFront requires its ACM certificate to be created in `us-east-1`.

**Which argument in the `aws_acm_certificate` resource block creates the certificate in `us-east-1`?**

- A. `provider = aws.us-east-1`, naming the region that the aliased configuration targets
- B. `provider = aws`, selecting the root’s unaliased provider configuration
- C. `tags = { Region = "us-east-1" }`, recording the destination region on the certificate
- D. `provider = aws.us_east_1`, referencing the aliased configuration by `<NAME>.<ALIAS>`

---

## Question 8 (Objective 2d)

Two resources have the same display name in different accounts. Later both resource blocks and the reference between them are removed. An engineer asks what Terraform retained from the last apply that lets it destroy the intended objects in order.

**Which TWO are purposes of Terraform state? (Select TWO)**

- A. Letting Terraform skip all provider API calls during planning whenever a state file exists
- B. Mapping each resource instance in the configuration to the real object it manages
- C. Keeping each object's previous configuration so that a failed apply can be rolled back
- D. Preventing changes made outside Terraform by locking managed objects in the cloud
- E. Recording dependency data so that objects removed from code are destroyed in a safe order

---

## Question 9 (Objective 3a)

An engineer changes a variable default that an existing resource uses. The change requires an update. In an initialized directory, the engineer runs `terraform apply` interactively without a saved plan.

**Which statement describes what happens?**

- A. Terraform creates a new plan, shows it, and waits for the engineer to type `yes` before making changes
- B. Terraform skips planning and immediately applies the changed configuration to the infrastructure
- C. Terraform refuses to run until a plan file created with `terraform plan -out` is provided
- D. Terraform runs `init`, `fmt` and `validate` automatically, then applies without asking for confirmation

---

## Question 10 (Objective 3b)

A working directory was initialized yesterday, and nothing has been installed since then.

**Which change makes the next `terraform plan` fail until `terraform init` runs again?**

- A. Changing the `instance_type` argument of an existing `aws_instance` resource block
- B. Adding `cloudflare/cloudflare` to `required_providers` and writing a `cloudflare_dns_record` resource
- C. Adding a new `variable` block and setting its value in the existing `terraform.tfvars` file
- D. Adding an `output` block that returns an attribute of an existing managed resource

---

## Question 11 (Objective 3c)

A module's pull-request job runs `terraform init -backend=false` and then `terraform validate`. The module declares `variable "vpc_id"` with no default, and the job supplies no variable values.

**True or False:** `terraform validate` fails because `var.vpc_id` has no value.

- A. True
- B. False

---

## Question 12 (Objective 3d)

A configuration manages about 4,000 objects, and every plan spends 20 minutes refreshing them. While iterating on a tagging change, an engineer wants a fast preview of what the configuration change alone would do, and accepts that changes made outside Terraform will not be detected in this preview.

**Which command fits this need?**

- A. `terraform plan -refresh-only`
- B. `terraform plan -target=module.tags`
- C. `terraform plan -refresh=false`
- D. `terraform plan -parallelism=50`

---

## Question 13 (Objective 3d)

A plan contains this line:

```text
+/- resource "aws_lb_target_group" "app" {
```

It is preceded by `# aws_lb_target_group.app must be replaced`.

**What will Terraform do with this resource during the apply?**

- A. Create the replacement target group first, then destroy the old one
- B. Destroy the existing target group first, then create the replacement
- C. Update the target group in place, re-creating only the changed attributes
- D. Create a second target group and keep the old one until it is unreferenced

---

## Question 14 (Objective 3e)

A pipeline runs `terraform plan -var-file=prod.tfvars -out=tfplan`. During the approval step, an engineer edits `prod.tfvars` to fix a typo in `instance_count`, and then the pipeline runs `terraform apply -var-file=prod.tfvars tfplan`. The apply fails before changing anything.

**Why does it fail?**

- A. Applying a saved plan requires `-auto-approve`, and the pipeline omitted that flag
- B. Variable files must be passed to `terraform init`, which saves the values for later commands
- C. Editing a variable file changes the state serial and makes a previously saved plan stale
- D. A saved plan already contains its variable values; applying different values requires a new plan

---

## Question 15 (Objective 3f)

A temporary load-test environment must be torn down by a pipeline. The approval job must record the exact destroy actions before a separate unattended execution job starts.

**Which sequence meets the requirement?**

- A. `terraform plan -destroy -out=teardown.tfplan`, approval, then `terraform apply teardown.tfplan`
- B. `terraform destroy` in the pipeline, with someone typing `yes` once the approver signs the ticket
- C. `terraform plan -out=teardown.tfplan`, approval, then `terraform destroy teardown.tfplan`
- D. `terraform apply -refresh-only`, approval, then `terraform destroy -auto-approve`

---

## Question 16 (Objective 3g)

A repository contains `main.tf`, `variables.tf`, and `prod.tfvars`, and each file has inconsistent indentation. An engineer runs `terraform fmt` in that directory.

**True or False:** `terraform fmt` rewrites `prod.tfvars` into canonical style as well as the `.tf` files.

- A. True
- B. False

---

## Question 17 (Objective 4a)

```hcl
resource "aws_s3_bucket" "logs" {
  bucket = "acme-app-logs-prod"
}

data "aws_iam_policy_document" "logs_write" {
  statement {
    actions   = ["s3:PutObject"]
    resources = ["${aws_s3_bucket.logs.arn}/*"]
  }
}
```

On the very first plan, before the bucket exists, the data source's `json` attribute appears as `(known after apply)`.

**Why?**

- A. Data sources are always read during apply, so a plan never shows their results
- B. The bucket ARN is still unknown, so Terraform defers the data-source read
- C. It lacks `depends_on = [aws_s3_bucket.logs]`, which would let Terraform read it during the plan
- D. Data sources cannot reference managed resources, so Terraform substitutes an unknown value

---

## Question 18 (Objective 4b)

A configuration creates `aws_subnet.app` and `aws_instance.app`. After the first apply, an engineer copied the subnet's ID from the console and hard-coded it: `subnet_id = "subnet-0a1b2c3d4e5f67890"`. Building a second, identical environment from the same code now fails with `InvalidSubnetID.NotFound`.

**Which change fixes the configuration?**

- A. Add `depends_on = [aws_subnet.app]` to the instance, and keep the hard-coded subnet ID
- B. Move the subnet's block above the instance's block, so that Terraform creates the subnet first
- C. Apply with `-parallelism=1`, so that Terraform creates the resources one at a time in order
- D. Set `subnet_id = aws_subnet.app.id`, which supplies the right ID and orders the two creates

---

## Question 19 (Objective 4c)

The root module declares `output "private_subnet_ids"`, whose value is a list of strings. A deployment script needs the list as a JSON array, but `terraform output -raw private_subnet_ids` fails with `Unsupported value for raw output`.

**Which command gives the script what it needs?**

- A. `terraform output -raw` again, after wrapping the output's value in `tostring()`
- B. `terraform state show private_subnet_ids`, which prints the list in JSON form
- C. `terraform output -json private_subnet_ids`, which prints the list as a JSON array
- D. `terraform output private_subnet_ids` with no flags, whose default format is JSON

---

## Question 20 (Objective 4d)

```hcl
variable "azs" {
  type    = set(string)
  default = ["us-east-1a", "us-east-1b"]
}
```

A resource sets `availability_zone = var.azs[0]`, and `terraform validate` reports `Invalid index`, explaining that "Elements of a set are identified only by their value and don't have any separate index or key to select with". Any one of the zones is acceptable.

**Which change fixes the expression?**

- A. Use `tolist(var.azs)[0]`, or declare the variable as `list(string)` if order matters
- B. Use `var.azs["0"]`, because set elements are addressed by string keys like map elements
- C. Use `var.azs.0`, the legacy attribute-style index syntax, which also works on sets
- D. Use `one(var.azs)`, which returns the first element of any collection

---

## Question 21 (Objective 4e)

```hcl
variable "extra_tags" {
  default = { ManagedBy = "team-a", Env = "prod" }
}

locals {
  tags = merge(
    { ManagedBy = "console", Team = "core" },
    var.extra_tags,
    { ManagedBy = "terraform" },
  )
}
```

**What is the value of `local.tags`?**

- A. `{ ManagedBy = "console", Team = "core", Env = "prod" }`
- B. `{ ManagedBy = "terraform", Team = "core", Env = "prod" }`
- C. `{ ManagedBy = "team-a", Team = "core", Env = "prod" }`
- D. An error, because `merge` rejects maps that define the same key more than once

---

## Question 22 (Objective 4f)

```hcl
resource "aws_lb_target_group" "app" {
  name     = "app-tg"
  port     = 8443
  protocol = "HTTPS"
  vpc_id   = var.vpc_id

  lifecycle {
    create_before_destroy = true
  }
}
```

The port was just changed from 8080 to 8443, which forces a replacement. The apply fails with `DuplicateTargetGroupName: A target group with the same name 'app-tg' exists`. The old target group must continue to exist while its replacement is created.

**Which change fixes the failure?**

- A. Remove `create_before_destroy`, so the old target group is deleted before the new one is created
- B. Add `depends_on = [aws_lb.app]`, so the load balancer is updated before the group is replaced
- C. Replace `name` with `name_prefix = "app-"`, so the new group gets a unique generated name
- D. Add `ignore_changes = [name]`, so the replacement object reuses the original group's name

---

## Question 23 (Objective 4g)

A root module publishes an endpoint URL that independent configurations read from its state. The URL is computed during apply and must start with `https://`. The producing module must refuse to publish an invalid output value.

**Where should the author attach this contract?**

- A. To an assertion in a top-level `check` block that reads the computed URL
- B. To the description of the root output, alongside its expected format
- C. To a `precondition` directly inside the endpoint’s root `output` block
- D. To a variable validation on the downstream module’s endpoint input

---

## Question 24 (Objective 4h)

An engineer declares `variable "db_password"` with `sensitive = true` and passes it to the `password` argument of an `aws_db_instance`.

**True or False:** Because the variable is marked sensitive, Terraform does not store the password in the state file.

- A. True
- B. False

---

## Question 25 (Objective 4h)

A team must create an RDS database with Terraform 1.12 and `hashicorp/aws` 6.x so that the master password is never written to the state file or to saved plan files.

**Which TWO approaches meet this requirement? (Select TWO)**

- A. Declare the password variable with `sensitive = true` and pass it to the `password` argument
- B. Generate it with an `ephemeral "random_password"` and pass it to `password_wo` with `password_wo_version`
- C. Declare the variable with `ephemeral = true` and pass it to the normal `password` argument
- D. Read it with an `ephemeral "aws_secretsmanager_secret_version"` and pass it to `password_wo`
- E. Read it from Vault with `data "vault_kv_secret_v2"` and pass it to the `password` argument

---

## Answer Key & Detailed Explanations

| Q | Answer | Objective | | Q | Answer | Objective |
|---|---|---|---|---|---|---|
| 1 | C | 1a | | 14 | D | 3e |
| 2 | A, C | 1b | | 15 | A | 3f |
| 3 | A (True) | 1c | | 16 | A (True) | 3g |
| 4 | D | 2a | | 17 | B | 4a |
| 5 | A, D | 2a | | 18 | D | 4b |
| 6 | B | 2b | | 19 | C | 4c |
| 7 | D | 2c | | 20 | A | 4d |
| 8 | B, E | 2d | | 21 | B | 4e |
| 9 | A | 3a | | 22 | C | 4f |
| 10 | B | 3b | | 23 | C | 4g |
| 11 | B (False) | 3c | | 24 | B (False) | 4h |
| 12 | C | 3d | | 25 | B, D | 4h |
| 13 | A | 3d | | | | |

---

### Question 1 — Answer: C

**Why C is correct:** How does Terraform know which objects are "its" objects? Through state, not through tags or searches. The configuration declares four instances, state maps them to four instance IDs, and the plan compares those four with reality. The fifth instance was never recorded in state, so Terraform doesn't know it exists and proposes nothing for it. To manage it, import it into a new address; otherwise remove it by hand.

**Why the others are wrong:**
- **A.** Terraform never searches the account for matching tags, so it will not destroy an object it doesn't track.
- **B.** Nothing is adopted automatically. Importing always requires an `import` block or the `terraform import` command.
- **D.** `count = 4` describes Terraform's own instances, of which there are still four. Unmanaged objects never cause errors.

---

### Question 2 — Answers: A, C

**Why A and C are correct:** What does code give you that clicks don't? A reviewable artifact and repeatability. Configuration in version control is changed through pull requests, and `terraform plan` shows the exact effect before anything changes. The same versioned code reproduces an environment on demand (dev = stage = prod, or a rebuild in another region), without depending on someone's memory of console steps.

**Why the others are wrong:**
- **B.** Terraform is not transactional. A failed apply keeps whatever already succeeded, and the next apply continues from there.
- **D.** Resource types are provider-specific (`aws_instance` is not `azurerm_linux_virtual_machine`), so multi-cloud means one workflow, not portable resources.
- **E.** Console changes are still possible. They show up as drift on the next plan, which then proposes to undo them.

---

### Question 3 — Answer: A (True)

**Why A is correct:** Does Terraform care which provider owns a resource when it builds the graph? No. One configuration can use the AWS, vSphere, and GitHub providers together, and `terraform init` installs all three. The repository's reference to the load balancer's `dns_name` becomes a graph edge, so Terraform creates the load balancer, learns the name, and then creates the repository, all in one plan and one apply. That is what "multi-cloud, hybrid, and service-agnostic" means in practice.

**Why the others are wrong:**
- **B.** A provider boundary does not break the dependency created by the attribute reference.

---

### Question 4 — Answer: D

**Why D is correct:** How far can `~>` move? Only the right-most version component you wrote can increase. `~> 5.20` therefore means `>= 5.20.0, < 6.0.0`: every 5.x release from 5.20 onward and nothing from 6.0. (`>= 5.20, < 6.0` would be equivalent.)

**Why the others are wrong:**
- **A.** `~> 5.20.0` allows only 5.20.x patch releases, blocking 5.21 and later 5.x releases.
- **B.** A bare minimum allows 6.0 and beyond, which the requirement forbids.
- **C.** A bare version is an exact match (`= 5.20.0`), which blocks every other release.

---

### Question 5 — Answers: A, D

**Why A and D are correct:** What does `.terraform.lock.hcl` lock? Providers only: for each provider it records the selected version, the constraints in force, and the checksums (`h1:` and `zh:`) of packages that Terraform will trust. Commit it so every machine installs exactly the same provider builds. Changes to it should appear only in deliberate upgrade pull requests (`terraform init -upgrade`).

**Why the others are wrong:**
- **B.** Module versions are never locked. Pin a module with an exact `version` when you need repeatability.
- **C.** The CLI version is controlled by `required_version`, not recorded in the lock file.
- **E.** Backend settings live in `.terraform/terraform.tfstate` in the working directory, not in the lock file.

---

### Question 6 — Answer: B

**Why B is correct:** Where can `terraform init` get providers from besides the registry? From mirrors declared in the CLI configuration file's `provider_installation` block. `terraform providers mirror <dir>` on a connected host downloads the required providers (use `-platform=linux_amd64` to choose the platform). You copy that directory into the air-gapped network and point a `filesystem_mirror` at it. `init` then installs from the mirror and still verifies the checksums recorded in the lock file.

**Why the others are wrong:**
- **A.** The laptop's `.terraform` directory contains macOS (`darwin`) binaries, which cannot run on `linux_amd64`, and copying working directories is fragile.
- **C.** `-backend=false` skips only backend initialization. Providers still come from the registry.
- **D.** `providers lock` needs registry access to fetch checksums, and it records checksums without installing anything.

---

### Question 7 — Answer: D

**Why D is correct:** How does a resource choose a non-default provider configuration? With the `provider` meta-argument, which takes a reference of the form `<PROVIDER NAME>.<ALIAS>`: `provider = aws.us_east_1`. Every other AWS resource keeps using the default (`eu-west-1`) configuration.

**Why the others are wrong:**
- **A.** The reference uses the alias name, not the region. `aws.us-east-1` names no configuration.
- **B.** This explicitly selects the default provider configuration for eu-west-1.
- **C.** The tag records metadata. It does not select the provider configuration used for the request.

---

### Question 8 — Answers: B, E

**Why B and E are correct:** What can Terraform not reconstruct from the configuration alone? Which real object belongs to which resource instance (the binding between `aws_instance.web[0]` and `i-0abc1234def567890`), and how objects depended on each other when they were created. The dependency data lets Terraform destroy objects in a safe order even after their blocks, and the references between them, have been deleted. State also caches attributes for performance and, in a shared backend, gives collaborators a common view of managed objects.

**Why the others are wrong:**
- **A.** State lets Terraform skip a refresh when you ask it to (`-refresh=false`), but a normal plan still calls provider APIs to refresh.
- **C.** Terraform has no rollback. State reflects what exists, not what existed before.
- **D.** State cannot lock cloud objects. Out-of-band changes still happen and appear as drift.

---

### Question 9 — Answer: A

**Why A is correct:** Is the "Plan" step skippable? No. Without a plan file, `terraform apply` creates a fresh plan, prints it, and asks `Do you want to perform these actions?`, and it continues only if you type `yes` (or pass `-auto-approve`). The engineer still gets a chance to review the change before anything happens.

**Why the others are wrong:**
- **B.** Apply always plans first, either now or earlier through a saved plan file.
- **C.** A saved plan is optional. Without one, apply plans for itself.
- **D.** Apply includes validation as part of planning. It does not initialize or format the directory, and this interactive run prompts for approval.

---

### Question 10 — Answer: B

**Why B is correct:** What does `init` prepare? It initializes the backend and installs providers and modules. A new provider requirement has nothing installed and no lock entry yet, so plan fails with an error telling you to run `terraform init`. A plain `init` installs `cloudflare/cloudflare` and records it in the lock file without upgrading other providers.

**Why the others are wrong:**
- **A.** Argument changes are part of normal planning and need nothing installed.
- **C.** Variables and `.tfvars` values are read on every plan.
- **D.** Outputs are evaluated during plan; nothing has to be installed.

---

### Question 11 — Answer: B (False)

**Why B is correct:** What does `validate` need? Installed provider schemas and modules, but not variable values, state, or credentials. It checks syntax and internal consistency, treating variable values as unknown, so a missing value surfaces only when `plan` needs it. That's why `validate` runs well in pull-request pipelines that have no secrets.

**Why the others are wrong:**
- **A.** The absence of a concrete root input value is not an error in generic module validation.

---

### Question 12 — Answer: C

**Why C is correct:** Which flag skips reading remote objects? `-refresh=false` makes Terraform plan against the state as it was last recorded, without querying 4,000 objects. The preview reflects the configuration change only, which is exactly the trade-off the engineer accepted.

**Why the others are wrong:**
- **A.** Refresh-only mode does the opposite: it *only* refreshes, reporting drift and ignoring configuration changes.
- **B.** `-target` is for exceptional cases such as recovering from errors, and the targeted objects are still refreshed.
- **D.** Higher parallelism may shorten the refresh, but every object is still read, and the API rate limits may push back.

---

### Question 13 — Answer: A

**Why A is correct:** What do the symbol pairs mean? `-/+` is the default replacement: destroy the old object, then create the new one. `+/-` reverses the order (create the replacement first, then destroy the old object), which Terraform does when `create_before_destroy = true` is set on the resource or propagated to it from a dependent.

**Why the others are wrong:**
- **B.** That is `-/+`.
- **C.** An in-place update is shown as `~` and never as "must be replaced".
- **D.** The old object is always destroyed as part of the replacement. Nothing is left running alongside the new one.

---

### Question 14 — Answer: D

**Why D is correct:** What exactly does a saved plan capture? The planned actions *and* the input values used to compute them. Applying it with different values would apply something nobody reviewed, so Terraform refuses and asks for a new plan. (Ephemeral variables are the exception: they are never saved, so you must supply them again at apply time.)

**Why the others are wrong:**
- **A.** A saved plan is applied without a confirmation prompt, so `-auto-approve` is irrelevant.
- **B.** `init` never takes variable files, and variable values aren't stored for later commands.
- **C.** Editing a variable file does not write to state or change its serial. The conflict here is the new variable value.

---

### Question 15 — Answer: A

**Why A is correct:** How do you save a destroy plan? `terraform plan -destroy -out=FILE` records exactly the destroy actions. The file can be attached to the approval, and `terraform apply FILE` executes only those actions, refusing if the state has changed in the meantime.

**Why the others are wrong:**
- **B.** `terraform destroy` computes a new plan when it runs, which can differ from what was approved, and someone has to answer the prompt.
- **C.** That plan is a normal (non-destroy) plan, and `terraform destroy` doesn't take a saved plan file.
- **D.** A refresh-only run only updates state, and the later `destroy -auto-approve` executes an unreviewed new plan.

---

### Question 16 — Answer: A (True)

**Why A is correct:** Which files does `terraform fmt` touch? Terraform configuration files and variable definition files: `.tf`, `.tfvars`, and Terraform test files. By default it processes the current directory only; add `-recursive` for subdirectories and `-check` to report problems without rewriting anything (non-zero exit status).

**Why the others are wrong:**
- **B.** The formatter includes variable definition files in the selected directory.

---

### Question 17 — Answer: B

**Why B is correct:** When are data sources normally read? During planning, so their results appear in the plan. If an argument depends on a value that is not known yet (here, the ARN of a bucket that will be created during this apply), Terraform cannot read the data source until that value exists. It defers the read to the apply and shows `(known after apply)`. On later runs, with the bucket already in place, the data source is read during plan.

**Why the others are wrong:**
- **A.** Reads can occur during planning when the arguments are known and no pending dependency requires deferral.
- **C.** `depends_on` on a data source *also* defers reading until apply when the dependency has pending changes, so it would not help.
- **D.** Data sources may reference managed resources. That reference is what creates the dependency.

---

### Question 18 — Answer: D

**Why D is correct:** What is wrong with a copied ID? It belongs to the first environment's subnet, which doesn't exist in the second environment. A reference such as `aws_subnet.app.id` supplies whichever subnet *this* environment created, and it also creates an implicit dependency, so Terraform creates the subnet before the instance.

**Why the others are wrong:**
- **A.** `depends_on` fixes the ordering, but the instance still points at the other environment's subnet ID.
- **B.** Block order has no effect on Terraform's graph, and the ID would still be wrong.
- **C.** Serializing the run changes neither the order guarantees nor the wrong ID.

---

### Question 19 — Answer: C

**Why C is correct:** Which output format handles structured values? `terraform output -json <NAME>` prints the value as JSON (`["subnet-0a1b2c3d","subnet-0e5f6a7b"]`), ready for `jq` or any JSON parser. `-raw` is meant for single strings, numbers, and booleans, such as a URL passed to `curl`.

**Why the others are wrong:**
- **A.** `tostring()` cannot convert a list. Terraform reports an error instead of producing a string.
- **B.** `terraform state show` takes resource addresses; output values are not resources.
- **D.** The default human-readable format prints HCL-like syntax (trailing commas, sometimes wrapped in a type conversion such as `tolist(["subnet-a"])`), which JSON parsers reject.

---

### Question 20 — Answer: A

**Why A is correct:** Why can't you index a set? Sets are unordered and identified only by their values, so "element 0" is meaningless. Converting with `tolist()` produces a list (sorted by value for strings), which can be indexed. If the order matters to callers, declare the variable as `list(string)` instead.

**Why the others are wrong:**
- **B.** Sets have no keys at all. String keys belong to maps and objects.
- **C.** The legacy `.0` index syntax is still an index, and sets don't support indexing in any syntax.
- **D.** `one()` returns the single element of a collection with zero or one elements, and fails with two.

---

### Question 21 — Answer: B

**Why B is correct:** How does `merge` resolve duplicate keys? Later arguments win. `ManagedBy` is set three times and the last map says `"terraform"`. `Team` comes from the first map and `Env` from `var.extra_tags`, because nothing overrides them.

**Why the others are wrong:**
- **A.** That keeps the *first* value and misses the overrides.
- **C.** `var.extra_tags` is overridden by the map that comes after it.
- **D.** Duplicate keys are normal for `merge`; that is how layered defaults work.

---

### Question 22 — Answer: C

**Why C is correct:** Why does create-before-destroy collide here? The new target group is created while the old one still exists, and AWS requires target group names to be unique, so a fixed `name` makes the create fail. `name_prefix` lets the provider generate a unique name for each new object, so the new target group can be created alongside the old one.

**Why the others are wrong:**
- **A.** It removes the collision, but destroying first leaves a gap in service, and AWS refuses to delete a target group that a listener still uses.
- **B.** Ordering against the load balancer doesn't affect the duplicate-name error.
- **D.** `ignore_changes` affects diffs for updates. The replacement object still needs a name that doesn't collide with the existing group.

---

### Question 23 — Answer: C

**Why C is correct:** Which object publishes the value? An output can contain a precondition with a boolean condition and an error message. Terraform evaluates it once the value is known, before storing that output value.

**Why the others are wrong:**
- **A.** A failed check assertion warns. The invalid output could still be published.
- **B.** The description documents the contract but executes no validation.
- **D.** Downstream validation checks one consumer’s input after the producer has already published it.

---

### Question 24 — Answer: B (False)

**Why B is correct:** What does `sensitive` change? Only display. The plan and apply output show `(sensitive value)`, but the password is still stored in plaintext in the state file (and in saved plan files) as part of the `aws_db_instance` resource. Protect state with an encrypted, access-controlled backend, or keep the value out of state entirely with ephemeral values and write-only arguments.

**Why the others are wrong:**
- **A.** Redacting a value in terminal output leaves the ordinary resource argument in state.

---

### Question 25 — Answers: B, D

**Why B and D are correct:** Which arguments never persist their values? Write-only arguments, such as `password_wo`, which accept ephemeral values and are always stored as null. Both B and D feed an ephemeral value, either generated (`ephemeral "random_password"`) or read (`ephemeral "aws_secretsmanager_secret_version"`), into `password_wo`. The `password_wo_version` argument is stored in state and decides when the provider sends a new password. With B, also store the generated password somewhere retrievable (for example through `secret_string_wo`), because the ephemeral value is gone after the run.

**Why the others are wrong:**
- **A.** `sensitive` only redacts output; the `password` argument is stored in state.
- **C.** Ephemeral values are allowed only in ephemeral contexts, and a normal argument isn't one, so Terraform rejects the configuration.
- **E.** Data source results are stored in state, and so is the normal `password` argument.
