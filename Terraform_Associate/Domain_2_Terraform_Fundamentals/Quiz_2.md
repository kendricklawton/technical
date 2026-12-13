# Domain 2 — Quiz 2: Terraform Fundamentals

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 11 exam-style questions (7 multiple choice · 2 multiple answer · 2 true/false) · about 1 minute each · answers hidden · full distractor analysis

---

### Question 1 (Objective 2a)

The lock file selects `hashicorp/aws` 5.94.1. A teammate changes the constraint in `required_providers` to `version = "~> 6.0"` and runs `terraform init` with no flags.

**What happens?**

- **A.** `init` fails because the locked version does not satisfy the new constraint, and it asks for `-upgrade`
- **B.** `init` keeps 5.94.1, because the lock file always takes precedence over the constraint
- **C.** `init` installs the newest 6.x release and updates the lock file automatically
- **D.** `init` succeeds with a warning, and the next `terraform plan` fails when it finds the mismatched provider version

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Which wins when the lock file and the constraint disagree? Neither, silently. A plain `terraform init` tries to reuse the locked version, and when 5.94.1 no longer satisfies `~> 6.0` it stops with an error that the locked provider "does not match configured version constraint ~> 6.0; must use terraform init -upgrade to allow selection of new versions". Running `terraform init -upgrade` selects the newest 6.x release and rewrites the lock file, which you then review and commit. A major upgrade is a deliberate step, not a side effect.

#### Distractor Analysis
- **Why B is incorrect**: The lock file is reused only while its selection still satisfies the constraints. It never overrides them.
- **Why C is incorrect**: Only `-upgrade` allows Terraform to replace a locked selection.
- **Why D is incorrect**: The check happens during `init`, before any provider is installed.
</details>

---

### Question 2 (Objective 2b)

**How does Terraform core use a provider such as `hashicorp/aws` during a plan?**

- **A.** The provider's code is compiled into the `terraform` binary for each Terraform release
- **B.** Terraform sends each API request to the Terraform Registry, which forwards it to AWS
- **C.** Terraform starts the provider plugin as a separate process and calls it over RPC
- **D.** Terraform loads the provider as a shared library from the `.terraform.lock.hcl` file

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Where does the AWS-specific code run? In the provider plugin, a separate executable that `terraform init` placed under `.terraform/providers`. During a plan, Terraform core launches the plugin and talks to it over local gRPC: it asks for schemas, sends the proposed changes and receives the results. The plugin calls the AWS APIs itself.

#### Distractor Analysis
- **Why A is incorrect**: Providers are released separately from Terraform core and have their own version numbers.
- **Why B is incorrect**: The registry only distributes provider packages. It is never in the path of API calls.
- **Why D is incorrect**: The lock file holds version selections and checksums. It contains no code.
</details>

---

### Question 3 (Objective 2c)

The default `aws` provider block sets `region = "us-east-1"` and an `assume_role` block for the production account. A second block sets only `alias = "west"` and `region = "us-west-2"`. The CI job's environment supplies base AWS credentials.

**Which credentials does a bucket with `provider = aws.west` use?**

- **A.** The production role, because an aliased block inherits every argument that it does not set from the default block
- **B.** The production role, because an `assume_role` block applies to every configuration of the same provider
- **C.** None, because an aliased block must set every argument that the default block sets, or `terraform validate` fails
- **D.** The environment's base credentials without the role, because each `provider` block stands alone

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Do provider configurations share settings? No. Each `provider` block is a separate configuration, built only from its own arguments and from what the provider reads from the environment. `aws.west` sets no `assume_role`, so it authenticates with the base credentials and works in the account those credentials belong to. Repeat the `assume_role` block in the aliased configuration if it must use the production role.

#### Distractor Analysis
- **Why A is incorrect**: Provider blocks never inherit from each other. An argument that a block omits falls back to the provider's defaults and environment variables.
- **Why B is incorrect**: `assume_role` belongs to the one block that sets it. It does not affect the provider's other configurations.
- **Why C is incorrect**: An aliased block needs only the arguments it uses. Two blocks of the same provider may set completely different arguments.
</details>

---

### Question 4 (Objective 2d)

During an apply, Terraform creates three new resources. Creating a fourth then fails with a provider error, so a fifth resource, which depends on the fourth, is never started.

**What does the state contain after the failed apply?**

- **A.** Nothing new, because Terraform discards the state changes of an apply that fails
- **B.** The three created resources, so the next plan proposes only the remaining work
- **C.** All five resources, with the last two flagged as pending until an apply completes them
- **D.** Nothing new, because Terraform destroys the three new resources to undo the apply

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Does Terraform roll back a failed apply? No. It records each object in state as soon as the provider finishes creating it, so the three new resources stay in state and keep running in the cloud. After you fix the error, the next plan proposes only the work that is left. If the failed resource was partly created, Terraform records it as tainted, so that the next apply replaces it.

#### Distractor Analysis
- **Why A is incorrect**: State is written as each operation finishes. Discarding those entries would leave three real objects that Terraform no longer tracks, and the next apply would try to create them again.
- **Why C is incorrect**: State records only objects that exist. It has no pending entries for work that was never done.
- **Why D is incorrect**: Terraform has no automatic rollback. Undoing an apply is a separate, deliberate change, such as reverting the configuration and applying again.
</details>

---

### Question 5 (Objective 2a)

A module declares `version = "~> 5.4"` for a provider.

**Which TWO versions satisfy this constraint? (Select TWO)**

- **A.** 5.3.9
- **B.** 5.4.0
- **C.** 6.0.0
- **D.** 5.17.2
- **E.** 4.67.0

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: B, D**

#### Explanation
How many components does the constraint write? Two, so `~>` lets only the second one, the minor version, increase: `~> 5.4` means `>= 5.4.0, < 6.0.0`. Both 5.4.0 and 5.17.2 fall inside that range. Written as `~> 5.4.0`, the constraint would allow only 5.4.x patch releases.

#### Distractor Analysis
- **Why A is incorrect**: 5.3.9 is below the minimum of 5.4.0.
- **Why C is incorrect**: The major version cannot change, so 6.0.0 is excluded.
- **Why E is incorrect**: 4.67.0 is below the minimum.
</details>

---

### Question 6 (Objective 2b)

**True or False:** If a configuration uses `aws_instance` resources but has no `required_providers` entry for `aws`, `terraform init` still installs the `hashicorp/aws` provider.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
What does Terraform assume about an undeclared provider? It takes the resource type's prefix as the local name (`aws`) and implies the source `hashicorp/aws` with no version constraint, so `init` installs the newest release. That works only for providers in the `hashicorp` namespace, and it leaves the version unpinned. That is why every provider should still be declared explicitly, with a `version` constraint.

#### Distractor Analysis
- **Why B (False) is incorrect**: Implicit requirements are allowed. `init` fails only when the implied `hashicorp/<name>` address does not exist, as it would for `cloudflare_*` resources.
</details>

---

### Question 7 (Objective 2d)

**True or False:** Terraform does not store data sources in state, so `terraform state list` shows only managed resources.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
Do data sources leave anything in state? Yes. Terraform records each data source's latest result in state, at an address that starts with `data.`, such as `data.terraform_remote_state.network`, and `terraform state list` shows those addresses next to the managed resources. Terraform reads data sources again during each plan.

#### Distractor Analysis
- **Why A (True) is incorrect**: Data sources manage nothing, but their latest results are still stored in state, and `terraform state list` shows them with the `data.` prefix.
</details>

---

### Question 8 (Objective 2c)

**Which TWO statements about aliased provider configurations are true? (Select TWO)**

- **A.** A data source can use an aliased configuration through the `provider` meta-argument
- **B.** A `provider` block can use `for_each` to create one configuration per region
- **C.** Every aliased configuration of a provider uses the same installed provider version
- **D.** Adding `alias` to a provider block makes it the default for resources in the same file
- **E.** Child modules inherit aliased configurations automatically, as they do default ones

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, C**

#### Explanation
What is an alias? An additional, named configuration of a provider that is already installed: the same plugin and version, with different settings such as a region or credentials. Resources and data sources opt into it with `provider = aws.west`. Child modules inherit only the default configurations, so an aliased one must be passed explicitly in the module block's `providers` map.

#### Distractor Analysis
- **Why B is incorrect**: Terraform 1.12 does not allow `for_each` in a `provider` block (the argument name is reserved). Each configuration is a separate block.
- **Why D is incorrect**: Files never affect provider selection. Resources without a `provider` argument use the unaliased default.
- **Why E is incorrect**: Only default configurations are inherited. An alias must be passed with the module block's `providers` argument.
</details>

---

### Question 9 (Objective 2a)

A support ticket asks for the exact Terraform CLI version and the provider versions used in an initialized working directory.

**Which command prints both?**

- **A.** `terraform providers`
- **B.** `terraform init -upgrade`
- **C.** `terraform version`
- **D.** `cat .terraform.lock.hcl`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Which command reports versions rather than requirements? `terraform version`. In an initialized working directory it prints the CLI version and every provider installed for that directory, for example `+ provider registry.terraform.io/hashicorp/random v3.9.1`.

#### Distractor Analysis
- **Why A is incorrect**: `terraform providers` lists the provider requirements of each module and of the state, with their version constraints, not the installed versions.
- **Why B is incorrect**: `init -upgrade` can select newer provider versions, which changes the very thing the ticket asks about.
- **Why D is incorrect**: The lock file records the selected provider versions, but not the Terraform CLI version.
</details>

---

### Question 10 (Objective 2b)

`random_id.suffix` is recorded in state. An engineer deletes its resource block and the `random` entry from `required_providers`, and then runs `terraform init` and `terraform plan`.

**What happens?**

- **A.** `init` still installs `hashicorp/random`, and the plan destroys `random_id.suffix`
- **B.** `init` skips the provider, and the plan fails because nothing can manage `random_id.suffix`
- **C.** The plan removes `random_id.suffix` from state without calling any provider
- **D.** The plan shows no changes until `random` is declared in `required_providers` again

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Why would Terraform need a provider that the configuration no longer mentions? To destroy what it still manages. State records the provider of every resource instance, and `terraform init` installs the providers that the state needs as well as those that the configuration needs. The plan then uses `hashicorp/random` to destroy `random_id.suffix`, which is no longer declared. Once that object is gone, nothing requires the provider any more.

#### Distractor Analysis
- **Why B is incorrect**: Providers that the state requires are installed too, so the plan can manage the object.
- **Why C is incorrect**: A plan never just forgets an object. An undeclared resource is destroyed, and destroying it needs the provider.
- **Why D is incorrect**: Deleting the block is itself a change: the object is no longer declared, so the plan destroys it.
</details>

---

### Question 11 (Objective 2d)

`aws_subnet.app` references `aws_vpc.main`. A teammate deletes both resource blocks, and the next plan destroys both objects.

**How does Terraform know to destroy the subnet before the VPC?**

- **A.** From the order of the two blocks in the previous commit of the configuration
- **B.** It asks the AWS provider which objects depend on the VPC before it plans the destroy
- **C.** It destroys both at the same time and retries the VPC until the subnet is gone
- **D.** From the dependencies recorded for each resource instance in state

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Where can Terraform find the relationships of objects that the configuration no longer declares? In state. Besides IDs and attributes, state records the dependencies of every resource instance, and Terraform uses them to destroy in reverse dependency order: the subnet first, then the VPC. This metadata is one of the reasons Terraform needs state and not just the configuration.

#### Distractor Analysis
- **Why A is incorrect**: Terraform never reads earlier commits, and the order of blocks does not affect operations.
- **Why B is incorrect**: Providers manage individual objects. The order comes from Terraform's own dependency graph.
- **Why C is incorrect**: Terraform orders operations by dependency instead of retrying. The dependent object is destroyed first.
</details>

---
