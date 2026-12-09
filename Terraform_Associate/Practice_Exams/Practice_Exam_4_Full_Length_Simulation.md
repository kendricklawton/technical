# Terraform Associate (004) — Practice Exam 4: Full-Length Final Simulation

**Difficulty:** Advanced practice for the 004 objectives. Use the scenario’s constraints to distinguish plausible answers.
**Format:** 57 questions · multiple choice, multiple answer ("Select TWO") and true/false
**Time Allowed:** 60 minutes, the same as the real exam. HashiCorp doesn't publish the real exam's question count.
**Passing Target:** 46 / 57 (at least 80%). HashiCorp doesn't publish the real exam's passing score, so aim high.
**Objectives:** every 004 objective, 1a–8d (Terraform 1.12)
**Answer key:** [Practice_Exam_4_Answer_Key.md](./Practice_Exam_4_Answer_Key.md). Don't open it until you have answered every question.

**Rules for a realistic attempt:**
1. Set a 60-minute timer and finish in one sitting.
2. Don't use documentation, a terminal or notes.
3. Answer every question; the real exam doesn't penalize wrong answers.
4. Mark the questions you guessed, and review their explanations even if you got them right.

---

## Question 1 (Objective 1a)

A Bash script runs `aws ec2 run-instances --count 2` on every pipeline execution, and the account has accumulated 14 stray instances. The replacement Terraform configuration declares `aws_instance.worker` with `count = 2`.

**Why doesn't running the Terraform pipeline repeatedly accumulate instances?**

- A. Terraform tags every instance it creates, and deletes untagged instances in the account on each run
- B. Terraform compares the declared end state with the instances recorded in state, and plans only the difference
- C. Terraform caches the API responses from the first run, and replays them on later runs
- D. The provider rejects any API call that would create a second instance with the same configuration

---

## Question 2 (Objective 1b)

A regional outage requires rebuilding the full production environment in `us-west-2`. The recovery deployment has separate state, region-specific inputs, and access to the same reviewed configuration.

**Which advantage of infrastructure as code makes this rebuild fast and reliable?**

- A. Terraform replicates the data in the original region's databases to the new region automatically
- B. The state file holds snapshots of every resource, which Terraform restores into the new region
- C. The same reviewed configuration can be applied again with a different region value, producing a consistent environment
- D. `terraform import` copies the existing resources from the failed region into the new one

---

## Question 3 (Objective 1b)

A platform team wants 40 application teams to create S3 buckets with the same predefined encryption, versioning and public-access settings, without every team learning each of those settings.

**Which infrastructure-as-code practice achieves this?**

- A. Publish a versioned module with secure defaults, which teams call with a few inputs
- B. Give each team a copy of a working configuration to adapt as they need
- C. Document the required settings on a wiki page that every team must follow
- D. Let teams create buckets in the console, and import them into Terraform afterwards

---

## Question 4 (Objective 1c)

A company's SaaS billing platform exposes an API. No installed provider implements its subscription resource. The team wants subscriptions to participate in the same plan and drift checks as its cloud resources. What would let Terraform manage their lifecycle?

- A. Publish a module that declares the subscription using the existing cloud provider
- B. Configure an alias of the cloud provider with the billing API endpoint
- C. Describe the subscription fields as an object type in a shared module
- D. Implement a provider resource that reads and changes subscriptions through the API

---

## Question 5 (Objective 2a)

The configuration constrains `hashicorp/aws` with `version = "~> 5.0"`, and the committed `.terraform.lock.hcl` records 5.31.0. Release 5.40.0 has since been published. A teammate clones the repository and runs `terraform init`.

**Which version does the teammate get?**

- A. 5.40.0, because it is the newest release that satisfies `~> 5.0`
- B. 5.31.0, because Terraform reuses the version recorded in the lock file
- C. 5.0.0, because `~>` selects the lowest release that satisfies the constraint
- D. None; `init` stops and asks the teammate to choose between 5.31.0 and 5.40.0

---

## Question 6 (Objective 2a)

An old configuration contains:

```hcl
provider "aws" {
  version = "~> 4.0"
  region  = "us-east-1"
}
```

`terraform init` warns: `Version constraints inside provider configuration blocks are deprecated`.

**Where does the constraint belong?**

- A. In the provider's `required_providers` entry inside the `terraform` block, next to its `source`
- B. In `.terraform.lock.hcl`, edited by hand to list the allowed versions
- C. In the `terraform` block as its `required_version` argument
- D. In the calling module block as `version = "~> 4.0"`

---

## Question 7 (Objective 2b)

A module contains `resource "cloudflare_record" "www"` but no `required_providers` block. `terraform init` fails with `provider registry registry.terraform.io does not have a provider named registry.terraform.io/hashicorp/cloudflare`.

**Why?**

- A. The Cloudflare provider is available only from a private registry
- B. The child must repeat its caller’s configured provider credentials before discovery
- C. Without a `required_providers` entry, Terraform assumes the provider's source is `hashicorp/cloudflare`
- D. `terraform init` installs only HashiCorp-maintained providers unless `-upgrade` is passed

---

## Question 8 (Objective 2b)

`terraform init` fails with `no available releases match the given constraints`, and the configuration calls six modules.

**Which command shows the provider requirements of the root module and of every child module, with their version constraints?**

- A. `terraform version`
- B. `terraform providers lock`
- C. `terraform state list`
- D. `terraform providers`

---

## Question 9 (Objective 2c)

A child module creates an S3 bucket in the primary region and its replica in a second region. It must receive both AWS provider configurations from its caller.

**What must the child module declare?**

- A. Two `provider "aws"` blocks of its own, the second with `alias = "replica"`
- B. `configuration_aliases = [aws.replica]` in its `required_providers` entry for `aws`
- C. A string input named `replica`, which the caller sets to the alias name `"usw2"`
- D. Nothing, because a child module automatically receives every aliased configuration of its caller

---

## Question 10 (Objective 2c)

The root configures two AWS provider instances, a default and an alias called `west`. A child module uses its default AWS configuration for all its resources.

**Which TWO make resources use the `aws.west` configuration? (Select TWO)**

- A. `provider = aws` on a resource in the root module
- B. `provider = aws.west` on a resource in the root module
- C. `providers = { aws = aws }` on the child module call
- D. Omit the provider mapping on the child module call
- E. `providers = { aws = aws.west }` on the child module call

---

## Question 11 (Objective 2d)

An engineer tries to restore an old copy of the state with `terraform state push old.tfstate`. Terraform refuses: `cannot import state with serial 1 over newer state with serial 3`.

**What does this check protect against?**

- A. Overwriting newer state with an older snapshot, which would make Terraform forget recent changes
- B. Pushing a state file whose resources don't appear in the current configuration
- C. Pushing a state file that was written by a newer version of Terraform
- D. Pushing a state file while another process holds the state lock

---

## Question 12 (Objective 3a)

A team keeps its configuration in Git and requires reviewers to see the proposed infrastructure changes before merging the code.

**Which sequence follows the core Terraform workflow for this team?**

- A. Apply from a laptop, then commit the configuration so that Git matches the infrastructure
- B. Merge first, then run `terraform plan` on `main` to see what the merged change did
- C. Run `terraform apply -auto-approve` in CI on every branch push, and review the results afterwards
- D. Write the change on a branch, show the `terraform plan` output in the pull request, and apply after the merge

---

## Question 13 (Objective 3b)

**True or False:** `terraform init` is safe to run many times in the same working directory, and it does not apply changes to managed resources.

- A. True
- B. False

---

## Question 14 (Objective 3b)

A fresh CI checkout references a new Git module and has a committed provider lock file.

**Which TWO actions does `terraform init` perform? (Select TWO)**

- A. Installs the required provider versions selected in the lock file
- B. Refreshes the state against the real infrastructure
- C. Checks that the provider credentials can reach the cloud API
- D. Downloads the modules that are referenced from registries or Git
- E. Creates the S3 bucket that the backend stores state in

---

## Question 15 (Objective 3c)

A pull-request job has installed the modules and provider schemas with `terraform init -backend=false`.

**Which problem does `terraform validate` report?**

- A. The AMI in `ami = "ami-0abc1234"` doesn't exist in the target region
- B. The IAM user running Terraform lacks permission to create security groups
- C. A resource argument references `var.subnet_ids`, but no variable named `subnet_ids` is declared
- D. The S3 bucket name in the configuration is already taken by another AWS account

---

## Question 16 (Objective 3d)

A plan contains:

```text
  # aws_instance.web must be replaced
-/+ resource "aws_instance" "web" {
      ~ ami  = "ami-0aaa1111" -> "ami-0bbb2222" # forces replacement
      ~ id   = "i-0abc1234def567890" -> (known after apply)
      ~ tags = {
          ~ "Release" = "41" -> "42"
        }
    }
```

**Why is the instance replaced instead of updated in place?**

- A. Any plan that changes more than one argument of a resource replaces it
- B. The provider's schema marks `ami` as an argument that can't be changed on an existing instance
- C. Changing `tags` always forces replacement of EC2 instances
- D. The `id` attribute changes, and a new ID always requires a new resource

---

## Question 17 (Objective 3d)

**True or False:** By default, `terraform plan` reads the current settings of remote objects, but it doesn't write those refreshed values to the state file or change any infrastructure.

- A. True
- B. False

---

## Question 18 (Objective 3e)

A local CI job has all required variable values and reads standard input from `/dev/null`. Its fresh plan contains one creation. The job runs `terraform apply -input=false` without a saved plan or `-auto-approve`. What happens to the resource?

- A. Terraform creates it because all input variables already have values
- B. Terraform leaves it uncreated because the plan lacks approval
- C. Terraform rejects the command before planning because it requires a saved plan
- D. Terraform waits indefinitely for approval after standard input reaches end-of-file

---

## Question 19 (Objective 3f)

The temporary instance `aws_instance.load_test` is no longer needed. The configuration's other 40 resources must stay, and the instance must not come back on later applies.

**What should the engineer do?**

- A. Run `terraform destroy -target=aws_instance.load_test`, and leave the configuration unchanged
- B. Run `terraform state rm aws_instance.load_test`, so that Terraform deletes it on the next apply
- C. Run `terraform destroy`, then remove the block and apply again to recreate the other 40 resources
- D. Remove the `aws_instance.load_test` block from the configuration, and run `terraform apply`

---

## Question 20 (Objective 3g)

```hcl
resource "aws_instance" "web" {
ami = var.ami_id
instance_type = "t3.micro"
    subnet_id = var.subnet_id
}
```

**What does `terraform fmt` do to this block?**

- A. It indents every argument by two spaces, and aligns the `=` signs of the consecutive arguments
- B. It sorts the three arguments alphabetically
- C. It moves `ami` below `instance_type`, because required arguments come last
- D. It rejects the file with an error, because inconsistent indentation is a syntax error

---

## Question 21 (Objective 4a)

A module declares both a managed `aws_vpc.shared` and a data source of type `aws_vpc` named `shared`. The data source looks up a different VPC. Which expression gives a subnet the ID of the **looked-up** VPC?

- A. `aws_vpc.shared.id`
- B. `data.aws_vpc.shared.id`
- C. `data.aws_vpc.shared.cidr_block`
- D. `aws_vpc.shared.cidr_block`

---

## Question 22 (Objective 4b)

```hcl
resource "aws_instance" "web" {
  count         = 3
  ami           = var.ami_id
  instance_type = "t3.micro"
}

resource "aws_eip" "web" {
  count = 3
}
```

Each Elastic IP must be attached to the instance with the same index.

**Which value should `aws_eip.web` use for its `instance` argument?**

- A. `aws_instance.web.id[count.index]`
- B. `aws_instance.web[*].id`
- C. `aws_instance.web[count.index].id`
- D. `aws_instance.web.count.index.id`

---

## Question 23 (Objective 4b)

```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  tags = {
    Name = "web-${aws_instance.web.id}"
  }
}
```

**What happens when you run `terraform plan`?**

- A. The plan fails with `Self-referential block`, because a resource's arguments can't refer to the resource itself
- B. The plan succeeds, and the tag is filled in during a second apply, once the ID is known
- C. The plan succeeds, shows the tag as `(known after apply)`, and fills it in during the same apply
- D. The plan fails with `Cycle`, because two different resources reference each other

---

## Question 24 (Objective 4c)

A root output named `tier` currently reads `standard` from state. An engineer changes the output expression to the literal `premium`, then saves a normal plan without applying it. What does `terraform output -raw tier` print in the same workspace?

- A. `premium`, from the latest root configuration
- B. `premium`, from the newly saved plan
- C. `standard`, from the current state snapshot
- D. An error because the saved plan contains a pending output change

---

## Question 25 (Objective 4c)

```hcl
# modules/app/variables.tf
variable "port" {
  type    = number
  default = 8080
}
```

The caller passes `port = var.custom_port`, and `var.custom_port` is `null`.

**What is `var.port` inside the module, and how do you make it fall back to 8080?**

- A. `8080`, because a null argument always falls back to the default
- B. `0`; convert the passed value with `tonumber(var.custom_port)` to select the default
- C. An error, because `null` isn't a valid number; wrap the argument in `coalesce()`
- D. `null`; add `nullable = false` to the variable, so that a null argument uses the default

---

## Question 26 (Objective 4d)

```hcl
variable "disk" {
  type = object({
    name = string
    size = optional(number, 50)
  })
}
```

The caller explicitly passes `disk = { name = "data", size = null }`.

**What is `var.disk.size`?**

- A. `null`, because the caller explicitly supplied it
- B. An error, because the input contains a null number
- C. `0`, the zero value for a number
- D. `50`, the default declared by `optional()`

---

## Question 27 (Objective 4e)

```hcl
variable "amis" {
  type = map(string)
  default = {
    "us-east-1" = "ami-0aaa1111"
    "eu-west-1" = "ami-0bbb2222"
  }
}
```

The instance must use the AMI for `var.region`, or `ami-0d123456789abcdef` when `var.region` isn't a key in the map.

**Which expression meets the requirement?**

- A. `var.amis[var.region]`
- B. `lookup(var.amis, var.region, "ami-0d123456789abcdef")`
- C. `element(var.amis, var.region)`
- D. `coalesce(var.amis[var.region], "ami-0d123456789abcdef")`

---

## Question 28 (Objective 4e)

The resource `aws_cloudwatch_dashboard.ops` must exist only when `var.environment` is `"prod"`.

**Which argument achieves this?**

- A. `count = var.environment == "prod" ? 1 : 0`
- B. `count = var.environment == "prod" ? 0 : 1`
- C. `for_each = var.environment == "prod"`
- D. `for_each = toset([var.environment])`

---

## Question 29 (Objective 4f)

```hcl
resource "aws_subnet" "app" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"
  depends_on = [aws_vpc.main]
}
```

**What effect does the `depends_on` line have?**

- A. None; the reference to `aws_vpc.main.id` already creates the same dependency
- B. It makes Terraform create the subnet before the VPC
- C. It creates a cycle with the implicit dependency, so the plan fails
- D. It forces the subnet to be replaced whenever the VPC changes

---

## Question 30 (Objective 4f)

Two security groups each contain an inline `ingress` rule whose `security_groups` argument references the other group's `id`. `terraform plan` fails with `Error: Cycle: aws_security_group.db, aws_security_group.app`.

**Which change removes the cycle?**

- A. Add `depends_on` to both security groups, each pointing at the other
- B. Run `terraform apply -target` on one group first, and then apply the other
- C. Create both groups without inline rules, and define the rules as separate rule resources that reference both groups
- D. Increase `-parallelism`, so that both groups can be created at the same time

---

## Question 31 (Objective 4g)

`aws_instance.app` sets `ami = data.aws_ami.app.id` and uses an ARM instance type. The AMI lookup completes during planning. If the AMI's `architecture` isn't `arm64`, the plan must fail with a clear error that is reported against the instance.

**Which addition meets the requirement?**

- A. A `check` block that asserts `data.aws_ami.app.architecture == "arm64"`
- B. A `precondition` in the data source's `lifecycle` block that checks `self.architecture == "arm64"`
- C. A `precondition` in the `lifecycle` block of `aws_instance.app` that checks `data.aws_ami.app.architecture == "arm64"`
- D. A root output precondition that tests `data.aws_ami.app.architecture == "arm64"`

---

## Question 32 (Objective 4g)

```hcl
variable "ami_id" {
  type = string

  validation {
    condition     = regex("^ami-", var.ami_id)
    error_message = "The ami_id value must start with \"ami-\"."
  }
}
```

Even a valid value such as `ami-0abc1234` makes the plan fail with `Invalid variable validation result`. Invalid values must fail with the custom error message.

**Which `condition` fixes the validation?**

- A. `condition = regex("^ami-", var.ami_id) != null`
- B. `condition = can(regex("^ami-", var.ami_id))`
- C. `condition = try(regex("^ami-", var.ami_id))`
- D. `condition = contains(var.ami_id, "ami-")`

---

## Question 33 (Objective 4h)

```hcl
variable "db_password" {
  type      = string
  sensitive = true
}

output "connection_string" {
  value = "postgres://app:${var.db_password}@${aws_db_instance.main.address}:5432/app"
}
```

`terraform plan` fails with `Output refers to sensitive values`. The connection string must stay redacted in ordinary plan and apply output.

**Which change fixes the error?**

- A. Wrap the value in `nonsensitive()`
- B. Add `ephemeral = true` to the output
- C. Remove `sensitive = true` from the variable
- D. Add `sensitive = true` to the output

---

## Question 34 (Objective 4h)

Vault already trusts HCP Terraform through JWT authentication and a bound Vault role. A workspace must configure the Vault provider without any Vault token or other long-lived Vault credential stored in the workspace or in the configuration.

**Which setup meets the requirement?**

- A. Enable dynamic provider credentials for Vault by setting `TFC_VAULT_PROVIDER_AUTH`, `TFC_VAULT_ADDR` and `TFC_VAULT_RUN_ROLE` on the workspace
- B. Store `VAULT_TOKEN` as a sensitive environment variable in the workspace
- C. Pass the token in a sensitive Terraform variable, and reference it in the provider's `token` argument
- D. Commit an AppRole `role_id` and `secret_id` to a `.tfvars` file that only this workspace reads

---

## Question 35 (Objective 5a)

A repository contains a root configuration in `environments/prod`, a child module in `modules/service`, and a sibling module in `modules/metrics`. The installed service module calls metrics using `source = "../metrics"`. Which directory supplies the metrics module?

- A. `environments/metrics`, relative to the root configuration
- B. `modules/metrics`, relative to the calling service module
- C. `metrics`, relative to the repository’s top-level directory
- D. `.terraform/metrics`, relative to the provider installation directory

---

## Question 36 (Objective 5a)

**True or False:** Terraform reads modules with a local path source, such as `./modules/network`, directly from their directory, and `terraform init` doesn't copy them into `.terraform/modules`.

- A. True
- B. False

---

## Question 37 (Objective 5b)

The root module calls `module "network"`, which creates `aws_vpc.main` but declares no outputs. The root module needs the VPC's ID.

**Which change gives the root module the ID?**

- A. Reference `module.network.aws_vpc.main.id` directly from the root module
- B. Use `data "terraform_remote_state"` to read the VPC from the module's own state file
- C. Declare `variable "vpc_id"` in the root module, and pass it to the module
- D. Add `output "vpc_id" { value = aws_vpc.main.id }` to the module, and reference `module.network.vpc_id`

---

## Question 38 (Objective 5c)

```hcl
# modules/bucket/variables.tf
variable "name" {
  type = string
}
```

```hcl
module "logs" {
  source = "./modules/bucket"
  name   = "acme-logs"
  region = "us-east-1"
}
```

**After `terraform init` installs the module, what happens when you run `terraform validate`?**

- A. Terraform ignores `region`, because the module doesn't declare it
- B. Terraform passes `region` to the module's AWS provider configuration
- C. It fails with `Unsupported argument`, because the module declares no variable named `region`
- D. It succeeds, with a warning that `region` is unused

---

## Question 39 (Objective 5d)

A team wants a registry module to pick up patch releases such as 2.3.1 and 2.3.2 when they run `terraform init -upgrade`, but never 2.4.0.

**Which constraint expresses this?**

- A. `version = "~> 2.3"`
- B. `version = "2.3"`
- C. `version = ">= 2.3.0"`
- D. `version = "~> 2.3.0"`

---

## Question 40 (Objective 6a)

A team keeps state on an unshared developer disk using the default local backend.

**Which TWO statements describe limitations of that setup? (Select TWO)**

- A. It doesn't lock the state, even between two processes on the same machine
- B. Other hosts cannot read the latest snapshot from their own local disks
- C. Its file lock cannot coordinate a run using a copy on another host
- D. It doesn't support CLI workspaces
- E. It can retain the previous state only if a remote backend is also configured

---

## Question 41 (Objective 6b)

**True or False:** Running `terraform apply -lock=false` is safe whenever the backend supports locking, because the backend still serializes concurrent writes.

- A. True
- B. False

---

## Question 42 (Objective 6c)

A production configuration stores its state with the `s3` backend, and that state contains database passwords.

**Which TWO measures protect the confidentiality of the stored state? (Select TWO)**

- A. Mark the passwords `sensitive = true`, which removes them from the state file
- B. Enable S3 state locking to prevent overlapping writes to the same state object
- C. Request server-side encryption for stored snapshots in the backend configuration
- D. Enable bucket versioning so operators can restore a state snapshot after an overwrite
- E. Restrict who can read the state object using a least-privilege IAM policy

---

## Question 43 (Objective 6c)

**True or False:** A `terraform` block can contain both a `cloud` block and a `backend "s3"` block, so that HCP Terraform runs the workspace while a copy of the state is kept in S3.

- A. True
- B. False

---

## Question 44 (Objective 6d)

`aws_instance.web` must be renamed to `aws_instance.app` without destroying the instance.

**Which TWO approaches work? (Select TWO)**

- A. Rename the block, and add a `moved` block from `aws_instance.web` to `aws_instance.app`
- B. Rename the block, and run `terraform apply -replace=aws_instance.app`
- C. Rename the block, and run `terraform apply -refresh-only`
- D. Rename the block, and run `terraform state mv aws_instance.web aws_instance.app`
- E. Rename the block, and add `lifecycle { create_before_destroy = true }`

---

## Question 45 (Objective 6d)

An engineer is working interactively with automatic approval disabled. The application on `aws_instance.web` is corrupted. The configuration hasn't changed, so `terraform plan` shows no changes. The team wants Terraform to destroy and recreate the instance, without changing the state before anyone has reviewed a plan.

**Which command should they use?**

- A. `terraform taint aws_instance.web`, followed by `terraform apply`
- B. `terraform apply -replace="aws_instance.web"`
- C. `terraform state rm aws_instance.web`, followed by `terraform apply`
- D. `terraform apply -refresh-only`

---

## Question 46 (Objective 7a)

**Which TWO are advantages of `import` blocks over the `terraform import` command? (Select TWO)**

- A. They don't need a resource block or `-generate-config-out` to import an object
- B. The import is previewed in a plan before the state changes
- C. They copy the object's settings from the cloud into `main.tf` on every run
- D. They work without installing the provider
- E. Many objects can be imported in one plan and apply, including through VCS-driven runs

---

## Question 47 (Objective 7a)

Yesterday an engineer ran `terraform plan -generate-config-out=generated.tf` and kept the file. Today, after adding a second `import` block, the same command fails with `Target generated file already exists`.

**What should the engineer do?**

- A. Move the reviewed resources from `generated.tf` into the configuration and delete the file, or choose a new file name
- B. Add `-out=import.tfplan` to the same generation command to save its result
- C. Run `terraform init -upgrade`, which clears generated files
- D. Delete the first `import` block, because only one import at a time can generate configuration

---

## Question 48 (Objective 7b)

An auditor gives you yesterday's local state snapshot, named `audit.tfstate`. Your working directory uses a remote backend with newer state. With matching provider schemas installed, which command renders the archived file in human-readable form?

- A. `terraform output -json`
- B. `terraform state pull`
- C. `terraform show -no-color`
- D. `terraform show -no-color audit.tfstate`

---

## Question 49 (Objective 7c)

With `TF_LOG_PATH` unset, an engineer runs `TF_LOG=DEBUG terraform plan > plan.txt` and finds no debug lines in `plan.txt`.

**Where did the log messages go?**

- A. To standard error, which the `>` redirect doesn't capture
- B. To `terraform.log` in the working directory, the default log file
- C. Nowhere, because `TF_LOG` takes effect only when `TF_LOG_PATH` is also set
- D. Nowhere, because logging provider activity also requires setting `TF_LOG_PROVIDER`

---

## Question 50 (Objective 8a)

A VCS-driven production workspace must apply merged changes without waiting for a person, as long as the plan and all policy checks succeed.

**Which setting achieves this?**

- A. Set automatic application for runs queued by run triggers
- B. Configure a run trigger that points the workspace at itself
- C. Enable Auto-apply in the workspace's settings
- D. Enable speculative plans on pull requests

---

## Question 51 (Objective 8a)

**True or False:** When two pull requests are merged a minute apart, HCP Terraform can apply both runs in the same workspace at the same time, as long as they change different resources.

- A. True
- B. False

---

## Question 52 (Objective 8b)

The QA team must queue plans, approve applies and edit variables in the `billing-staging` workspace. It must not change the workspace's settings or team access, and it must not delete the workspace.

**Which workspace role fits?**

- A. Read
- B. Plan
- C. Write
- D. Admin

---

## Question 53 (Objective 8b)

An OPA policy with the **mandatory** enforcement level fails on a run that proposes changes.

**What can happen next?**

- A. The run can advance on an ordinary apply approval alone
- B. A user with Manage Policy Overrides can authorize the exception
- C. Correcting the policy violation is the only route to apply
- D. A user with queue-plan permission can bypass the failure by confirming it

---

## Question 54 (Objective 8b)

A workspace uses Sentinel policy checks and produces a cost estimate for its runs. Finance requires a monthly cost increase above $500 to block apply even if a reviewer requests an exception.

**What implements this?**

- A. A pre-plan run task that compares cloud billing data with the configuration
- B. A health assessment that runs nightly and alerts when costs rise
- C. A `check` block that asserts on the monthly cost of each resource
- D. A hard-mandatory Sentinel cost check in a policy set with overrides disabled

---

## Question 55 (Objective 8c)

In the `Payments` project, a project-scoped variable set defines `instance_type = "t3.micro"`. The `payments-api` workspace in that project defines a workspace variable `instance_type = "m6i.large"`. The variable set is not marked as a priority set.

**Which value does a run in `payments-api` use?**

- A. `m6i.large`, because workspace variables take precedence over project-scoped variable sets
- B. `t3.micro`, because project-scoped variable sets override workspace variables
- C. Neither, because the run fails when the same variable is defined in two places
- D. Whichever of the two values was saved most recently

---

## Question 56 (Objective 8c)

One organization and one repository must serve `dev`, `staging` and `prod`. Development must follow the `main` branch, and production must change only when commits are merged into the `release` branch.

**How should the HCP Terraform workspaces be organized?**

- A. One workspace connected to `main`, with a CLI workspace for each environment
- B. One workspace per environment, each in a different HCP Terraform organization
- C. Three workspaces that all track `main`, using `-target` to limit what production applies
- D. Separate workspaces on the same repository, tracking the branch for each environment

---

## Question 57 (Objective 8d)

The company runs Terraform Enterprise at `tfe.acme.internal`. An engineer must connect a local configuration to it.

**What does the engineer need to do?**

- A. Run `terraform login`, which detects the Terraform Enterprise hostname automatically
- B. Pass `-backend-config="hostname=tfe.acme.internal"` to `terraform init`
- C. Run `terraform login tfe.acme.internal`, and set `hostname = "tfe.acme.internal"` in the `cloud` block
- D. Set `TF_CLOUD_ORGANIZATION` to `tfe.acme.internal`, so that the CLI uses it as the hostname

---

**Finished?** Score yourself with the [answer key](./Practice_Exam_4_Answer_Key.md). For each miss, re-read the matching objective's study guide section before retaking any practice exam.
