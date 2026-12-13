# Domain 1 — Quiz 4: Infrastructure as Code with Terraform

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 9 exam-style questions (5 multiple choice · 2 multiple answer · 2 true/false) · about 1 minute each · answers hidden · full distractor analysis

---

### Question 1 (Objective 1c)

An internal inventory service has a REST API but no Terraform provider. The team wants inventory records created, updated and deleted through the normal plan and apply workflow.

**What is the supported way to do this?**

- **A.** Use the `http` data source, which sends create, update and delete requests to any REST API endpoint
- **B.** Add the API's base URL as the `source` of an entry in `required_providers`
- **C.** Ask HashiCorp to add the API's resource types to the Terraform binary
- **D.** Write a provider that implements the record resource type with the Terraform Plugin Framework

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Where does Terraform's knowledge of an API live? In a provider. A provider defines resource types and implements their create, read, update and delete operations, while Terraform core plans and orchestrates them. The Terraform Plugin Framework (Go) is HashiCorp's supported SDK for writing one. Once the provider is published or installed locally, it is used like any other.

#### Distractor Analysis
- **Why A is incorrect**: Data sources only read. The `http` data source fetches a URL during planning and cannot manage an object's lifecycle.
- **Why B is incorrect**: A provider source is a registry address such as `example/inventory`, not an API URL, and something still has to implement the provider.
- **Why C is incorrect**: Resource types for real platforms come from providers. The Terraform binary ships only the built-in `terraform` provider (`terraform_data`, `terraform_remote_state`).
</details>

---

### Question 2 (Objective 1a)

The Terraform configuration, the state file and the AWS console disagree about an instance's type.

**Which of them defines the type that the instance should have?**

- **A.** The configuration in version control
- **B.** The state file, because it records each object's attributes
- **C.** The AWS console, because it shows what currently exists
- **D.** The latest saved plan file, because it lists the approved changes

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Which artifact expresses intent? The configuration. State is Terraform's record of the objects it manages, with their attributes as last seen, and the console shows what exists right now. A plan refreshes the state from the real objects and then proposes the changes that make them match the configuration. That is why every change belongs in the code.

#### Distractor Analysis
- **Why B is incorrect**: State records the last known attributes of managed objects. Terraform updates it to match reality, so it describes what is, not what should be.
- **Why C is incorrect**: The console shows the current attributes, including any drift. Drift is what the configuration corrects.
- **Why D is incorrect**: A saved plan is a one-time proposal for one moment, and it becomes stale as soon as the state changes.
</details>

---

### Question 3 (Objective 1b)

A configuration hard-codes `region = "us-east-1"` in its provider block and `ami = "ami-0a1b2c3d4e5f67890"` in an instance. The team must be able to rebuild the stack in `us-west-2` during a disaster.

**Which change makes the configuration reusable in either region?**

- **A.** Copy the state file to a backend in `us-west-2`, then run `terraform apply`
- **B.** Set the region from a variable and find the image with a `data "aws_ami"` filter
- **C.** Keep the values and add a second provider block with `alias = "west"` and the new region
- **D.** Run `terraform import` for every resource in `us-west-2` before applying

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What ties this configuration to one region? Two hard-coded values: the provider's region, and an AMI ID, which exists in only one region. Making the region an input and finding the image with a data source filter, by name and owner, lets the same code build the stack anywhere. Parameterized configuration is what makes IaC useful for disaster recovery.

#### Distractor Analysis
- **Why A is incorrect**: Copied state tells Terraform that the `us-east-1` objects exist. It builds nothing in `us-west-2`, and the AMI ID still does not exist there.
- **Why C is incorrect**: An alias adds a second provider configuration, but every resource keeps using the default one unless you set `provider = aws.west`. The AMI ID also still belongs to `us-east-1`.
- **Why D is incorrect**: Import adopts objects that already exist. In a disaster, nothing exists in the new region yet.
</details>

---

### Question 4 (Objective 1a)

**Which situation is an example of configuration drift?**

- **A.** A teammate edited a `.tf` file to enlarge an instance but has not applied the change
- **B.** A newer version of the AWS provider was released after the last `terraform init`
- **C.** An engineer changed a security group rule in the console after Terraform created it
- **D.** The dependency lock file contains checksums for Linux but not for macOS

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
What is drift? A difference between real infrastructure and what Terraform last recorded and expects, caused by a change made outside Terraform. The console edit is exactly that. The next refresh reads the new rule, the plan reports it as changed outside Terraform, and an apply restores the declared rule. An unapplied code change is the opposite case: an intended change that the plan proposes.

#### Distractor Analysis
- **Why A is incorrect**: That is a pending configuration change. The plan proposes it as a normal update, and the real infrastructure still matches state.
- **Why B is incorrect**: A provider release changes no infrastructure. The lock file keeps the selected version until `terraform init -upgrade`.
- **Why D is incorrect**: Missing checksums affect installing the provider on other platforms. They have nothing to do with infrastructure.
</details>

---

### Question 5 (Objective 1c)

A company runs workloads on AWS and Azure.

**Which TWO are advantages of using Terraform instead of each cloud's own IaC tool? (Select TWO)**

- **A.** Terraform applies changes to both clouds as one transaction that rolls back if either fails
- **B.** Terraform stores its state inside each cloud's control plane, so no backend is needed
- **C.** Teams learn one language and one plan-and-apply workflow for both clouds
- **D.** One plan can show changes in both clouds when a resource in one depends on the other
- **E.** Terraform uses identical resource types for every cloud, so modules work anywhere unchanged

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: C, D**

#### Explanation
What does a cloud-native tool such as CloudFormation or Bicep lack in a two-cloud estate? Reach beyond its own cloud. Terraform uses one language and one workflow for every provider, so skills, reviews and pipelines carry across. One configuration can also link an AWS resource to an Azure resource and put both changes in one plan. The resource types themselves stay cloud-specific.

#### Distractor Analysis
- **Why A is incorrect**: Terraform has no cross-provider transaction or rollback. After a partial failure, completed resources stay in place and in state.
- **Why B is incorrect**: Terraform keeps its own state in the backend you configure, whichever clouds you use.
- **Why E is incorrect**: Each provider defines its own resource types and arguments. Portability comes from the shared workflow and module interfaces, not from shared types.
</details>

---

### Question 6 (Objective 1b)

**Which TWO practices help keep infrastructure consistent with its Terraform configuration? (Select TWO)**

- **A.** Run every plan with `-refresh=false` so that plans finish faster and stay predictable
- **B.** Route all changes through the Terraform pipeline and remove routine console write access
- **C.** Run `terraform fmt` before each commit so that configurations stay consistent
- **D.** Commit the state file so that everyone sees the same resource attributes
- **E.** Run plans on a schedule, or enable HCP Terraform drift detection, to catch out-of-band changes

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: B, E**

#### Explanation
When does IaC actually deliver consistency? When the code is the only path for change and differences are noticed quickly. Limiting manual write access removes the main source of drift. Regular plans or HCP Terraform health assessments surface the changes that still happen, so the team can revert them or adopt them into code.

#### Distractor Analysis
- **Why A is incorrect**: `-refresh=false` skips reading real infrastructure, so it hides drift instead of finding it.
- **Why C is incorrect**: `terraform fmt` makes the code's layout consistent. It never compares code with infrastructure.
- **Why D is incorrect**: State in Git exposes secrets and has no locking, and it does not detect changes to real infrastructure.
</details>

---

### Question 7 (Objective 1c)

A team must deploy the same web tier to AWS and Google Cloud, and wants root configurations to call it the same way for either cloud.

**Which design achieves this?**

- **A.** One module whose resource type is chosen by a `cloud` input variable
- **B.** Two modules, one per cloud, that accept the same inputs and return the same outputs
- **C.** One module whose resources set the `provider` meta-argument from a variable at plan time
- **D.** One configuration with two CLI workspaces, named `aws` and `gcp`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
If resource types differ per cloud, where can the common layer go? Into the module interface. An AWS module and a Google Cloud module each use their own provider's resources internally but expose identical variables and outputs. Callers switch clouds by changing the module `source`, not their code. This gives a portable workflow without pretending that the resources are the same.

#### Distractor Analysis
- **Why A is incorrect**: A resource block's type is fixed in the code. No variable can change it.
- **Why C is incorrect**: The `provider` meta-argument takes a static reference such as `google.west`, not a variable, and the provider must implement that resource type anyway.
- **Why D is incorrect**: Workspaces in one configuration share the same code and providers. They separate state, not clouds.
</details>

---

### Question 8 (Objective 1a)

**True or False:** Updating long-lived servers in place, instead of replacing them, can leave servers that started out identical with different configurations over time.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
What happens when each server receives a slightly different series of patches and manual fixes? The servers become "snowflakes" that no longer match each other or any definition. That is the risk of mutable infrastructure. Terraform's immutable approach replaces an object with a new one built from the definition whenever a change cannot be made in place, so each new instance matches the code.

#### Distractor Analysis
- **Why B (False) is incorrect**: In-place changes accumulate differently on each server, and that divergence is exactly configuration drift.
</details>

---

### Question 9 (Objective 1b)

**True or False:** A `terraform plan` that completes without errors guarantees that applying it will succeed.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
What can a plan not know in advance? Anything that only the remote API decides when an object is created or changed: service quotas, permission checks on write calls, name conflicts and capacity shortages. A plan validates the configuration, refreshes state and predicts the actions, but the provider's create and update calls happen only during apply, and any of them can still fail. Reviewing a plan reduces risk; it does not remove it.

#### Distractor Analysis
- **Why A (True) is incorrect**: Planning never calls the APIs that create, update or delete objects, so errors from those calls appear only during apply. That is why an apply can finish partway.
</details>

---
