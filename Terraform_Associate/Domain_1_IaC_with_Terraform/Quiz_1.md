# Domain 1 — Quiz 1: Infrastructure as Code with Terraform

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 9 exam-style questions (5 multiple choice · 2 multiple answer · 2 true/false) · about 1 minute each · answers hidden · full distractor analysis

---

### Question 1 (Objective 1a)

A configuration declares `aws_instance.web` with `count = 3` and has been applied. Someone then terminates `aws_instance.web[1]` in the AWS console.

**What does the next `terraform apply` propose?**

- **A.** No changes, because the state file still records three instances
- **B.** Create three new instances, because `count = 3` launches three on every apply
- **C.** Create one instance at `aws_instance.web[1]`
- **D.** An error until `web[1]` is removed with `terraform state rm`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Does `count = 3` mean "launch three instances" or "there should be three instances"? It declares a desired end state. Before computing the diff, the plan inside `terraform apply` refreshes every object recorded in state. The provider reports `web[1]` as gone, so Terraform drops it from the in-memory state, compares desired (three) with actual (two), and proposes a single create at `aws_instance.web[1]`. `web[0]` and `web[2]` already match the configuration, so they are left alone. Closing the gap instead of repeating an action is what makes declarative IaC idempotent.

#### Distractor Analysis
- **Why A is incorrect**: Planning does not trust the last snapshot. The default refresh detects that the remote object no longer exists.
- **Why B is incorrect**: That is how an imperative script behaves. Terraform plans only the difference between the configuration and real infrastructure.
- **Why D is incorrect**: Refresh handles the missing object automatically. `terraform state rm` would only stop tracking an object; it is not needed before Terraform can recreate one.
</details>

---

### Question 2 (Objective 1a)

**Which TWO statements describe how Terraform decides the order in which it creates resources? (Select TWO)**

- **A.** A reference such as `subnet_id = aws_subnet.app.id` makes the instance wait for the subnet
- **B.** Terraform reads `.tf` files in alphabetical order and creates blocks from top to bottom
- **C.** Every resource that uses another resource's attribute also needs a `depends_on` argument
- **D.** Resources with no dependency path between them can be created in parallel
- **E.** Terraform starts every create at once and retries those whose inputs are still unknown

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, D**

#### Explanation
Does a file name or block position mean anything to Terraform? No. Terraform loads every `.tf` file in a directory as one module and builds a dependency graph from the references inside expressions. A reference such as `aws_subnet.app.id` is an implicit dependency, so the instance waits until the subnet exists. Terraform then walks the graph, and nodes with no path between them run concurrently (up to the default `-parallelism=10`). You describe relationships, and Terraform derives the order.

#### Distractor Analysis
- **Why B is incorrect**: File names and block order have no effect. Only the dependency graph decides the order.
- **Why C is incorrect**: References already create implicit dependencies. `depends_on` is only for hidden dependencies that Terraform cannot see in expressions.
- **Why E is incorrect**: Terraform waits for upstream nodes to finish. It does not start everything and retry.
</details>

---

### Question 3 (Objective 1b)

Three environments must be built from the same reviewed network code, and each environment's state must live in a backend owned by that environment's account.

**Which approach meets both requirements with the LEAST duplicated code?**

- **A.** Call one versioned module from a small root configuration per environment, each with its own backend
- **B.** Use one root configuration with three CLI workspaces and one `.tfvars` file per environment
- **C.** Copy the production configuration into one folder per environment, then edit the values in each copy
- **D.** Keep all three environments in one configuration and one state, and apply each with `-target`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
How can each account keep its own state while every environment uses the same reviewed code? A versioned module holds the network logic once. Each environment's small root configuration supplies only input values and its own backend settings, so each state lives in its own account's bucket and a pipeline for one environment never needs credentials for another's state. Differences between environments show up as different inputs or module versions instead of hand edits.

#### Distractor Analysis
- **Why B is incorrect**: CLI workspaces in one working directory share a single backend configuration, so their states sit side by side in the same backend. That fails the per-account state requirement.
- **Why C is incorrect**: Copies triple the code to maintain, and they drift apart over time.
- **Why D is incorrect**: One state holds all three environments, so a mistake in one can affect the others. `-target` is meant for exceptional recovery, not routine isolation.
</details>

---

### Question 4 (Objective 1b)

An auditor requires proof that each production apply ran exactly the changes that reviewers approved.

**Which workflow provides that proof?**

- **A.** Review the configuration diff in a pull request, then run `terraform apply -auto-approve` after the merge
- **B.** Run `terraform plan` during review, then run `terraform apply -refresh=false` after the merge
- **C.** Archive the state file before and after each apply together with the Git commit
- **D.** Save the plan with `terraform plan -out=tfplan`, review it, then run `terraform apply tfplan`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Which artifact pins down what will run? A saved plan. `terraform apply tfplan` performs exactly the actions recorded in that file, without planning again. If another operation changed the state after the plan was created, Terraform rejects the file as stale instead of applying something different. The pull request records who approved, and the saved plan proves that only the approved diff ran.

#### Distractor Analysis
- **Why A is incorrect**: `terraform apply` without a plan file creates a new plan at apply time, which can differ from what reviewers saw. `-auto-approve` only skips the prompt.
- **Why B is incorrect**: `-refresh=false` skips the refresh, but the apply still creates a new plan that nothing ties to the reviewed one.
- **Why C is incorrect**: State snapshots record the results of a change. They contain neither the approved diff nor the approval.
</details>

---

### Question 5 (Objective 1b)

**Which statement describes how Terraform supports immutable infrastructure?**

- **A.** Every change, including a tag edit, destroys the resource and creates a new one
- **B.** Terraform blocks changes made outside Terraform, such as edits in a cloud console
- **C.** A change that cannot be made in place is made by replacing the resource with a new one
- **D.** Servers are kept consistent by re-running configuration scripts on them over SSH

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
What happens when you change an argument that the remote API cannot update, such as the `ami` of an `aws_instance`? The provider marks that argument as forcing replacement, and the plan shows `must be replaced`. Terraform builds a new instance from the new definition, such as a freshly baked image, instead of patching the running server. Every replacement starts from the same tested image, which prevents "snowflake" servers that drift apart over time.

#### Distractor Analysis
- **Why A is incorrect**: It overstates the behaviour. When the API supports an in-place change, such as editing tags, the plan shows `update in-place`.
- **Why B is incorrect**: Terraform cannot prevent out-of-band changes. It detects them as drift during the next plan.
- **Why D is incorrect**: Patching running servers in place is mutable infrastructure, which is the practice that produces snowflake servers.
</details>

---

### Question 6 (Objective 1c)

A configuration uses the AWS and GitHub providers. During `terraform plan`, the AWS resources refresh successfully, but reading a private GitHub repository returns HTTP 401.

**What fixes the error?**

- **A.** Run `terraform login` to authenticate the Terraform CLI
- **B.** Configure credentials for the GitHub provider, such as a `GITHUB_TOKEN`
- **C.** Grant the AWS role read access to the repository in IAM
- **D.** Run `terraform init -upgrade` to reinstall the GitHub provider

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which system decides whether the repository can be read? GitHub does, based on the credentials that the GitHub provider presents. Each provider in a configuration authenticates to its own API independently, so one run can use an AWS role for AWS resources and a GitHub token (the `token` argument or the `GITHUB_TOKEN` environment variable) for GitHub resources.

#### Distractor Analysis
- **Why A is incorrect**: `terraform login` obtains an API token for HCP Terraform or Terraform Enterprise. It does not give credentials to providers.
- **Why C is incorrect**: IAM grants permissions for AWS APIs only. GitHub controls access to the repository.
- **Why D is incorrect**: The provider is already installed and working. HTTP 401 is an authentication error returned by the GitHub API, not a plugin problem.
</details>

---

### Question 7 (Objective 1c)

**Which TWO statements describe Terraform's multi-cloud support? (Select TWO)**

- **A.** Terraform translates `aws_*` resource types into matching `azurerm_*` types when you change providers
- **B.** The same language and `init`, `plan`, `apply` workflow manage resources from many providers
- **C.** A resource's `provider` meta-argument can be set from a variable to switch clouds at plan time
- **D.** A configuration can declare only one provider in its `required_providers` block
- **E.** Each cloud's resources are written with that provider's own resource types and arguments

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: B, E**

#### Explanation
What stays the same across clouds, and what doesn't? The language, the workflow, state handling, and module patterns are identical for every provider. The resources are not: `aws_instance` and `azurerm_linux_virtual_machine` come from different providers with different arguments. A portable design uses a module per cloud with the same inputs and outputs. Terraform reduces lock-in in workflow and skills; it does not translate one cloud's resources into another's.

#### Distractor Analysis
- **Why A is incorrect**: Terraform has no cross-provider type mapping.
- **Why C is incorrect**: The `provider` meta-argument takes a static reference such as `aws.west`, not an expression, and the selected provider must implement that resource type.
- **Why D is incorrect**: `required_providers` can list any number of providers, and one configuration can use all of them.
</details>

---

### Question 8 (Objective 1c)

**True or False:** One Terraform configuration can manage a VMware vSphere VM, a Google Cloud SQL instance, and a PagerDuty service, and show all three changes in a single plan.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
What makes Terraform service-agnostic? Any platform with an API can have a provider: on-premises platforms such as vSphere (hybrid cloud), public clouds such as Google Cloud, and SaaS tools such as PagerDuty. One configuration can use all three providers, so one `terraform plan` shows every change and one apply makes them, with cross-service references wired automatically.

#### Distractor Analysis
- **Why B (False) is incorrect**: A configuration is not limited to one provider, and providers are not limited to public clouds. On-premises and SaaS platforms are managed the same way.
</details>

---

### Question 9 (Objective 1a)

**True or False:** If `terraform apply` fails after creating some of the planned resources, Terraform rolls back the resources it created during that run.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
What does Terraform record after a partial failure? Each object it created successfully is written to state and keeps running. Nothing is rolled back. After you fix the cause, such as a quota limit, the next plan compares the configuration with the refreshed state and proposes only the resources that are still missing.

#### Distractor Analysis
- **Why A (True) is incorrect**: Terraform has no transactional rollback. Resources created before the error remain in your infrastructure and in state.
</details>

---
