# Domain 1 — Quiz 1: Infrastructure as Code with Terraform

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 9 scenario questions · answers hidden · full distractor analysis

---

### Question 1: Converging after a manual deletion (Objective 1a)

A retail team used to build its web tier with a Bash script that ran `aws ec2 run-instances --count 3` every time it executed. The team replaced the script with this configuration, applied it successfully, and stores state in an S3 backend:

```hcl
resource "aws_instance" "web" {
  count         = 3
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t3.micro"
}
```

Overnight, an on-call engineer terminated the instance tracked as `aws_instance.web[1]` from the EC2 console. Nobody changed the configuration.

**Which plan does the next `terraform apply` propose?**

- **A.** Create three new instances, because every apply provisions the full `count` again, exactly as the old script did
- **B.** No changes, because the last state snapshot still records three instances and planning trusts that record
- **C.** Create one instance at `aws_instance.web[1]` and leave `web[0]` and `web[2]` untouched
- **D.** An error, because the missing instance must be brought back with an `import` block before planning can continue

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
What does `count = 3` actually say? It declares a desired end state of three instances, not an instruction to launch three. Before it computes a diff, `terraform plan` (and the plan inside `terraform apply`) refreshes every object recorded in state. The AWS provider reports `web[1]` as terminated, so Terraform drops it from the in-memory state, compares desired (three) with actual (two), and proposes a single `+ create` for `aws_instance.web[1]`. That gap-closing behaviour is the core of declarative infrastructure as code; the old script was imperative and repeated the same action on every run.

#### Distractor Analysis
- **Why A is incorrect**: That is the imperative script's behaviour. `web[0]` and `web[2]` already satisfy the declared configuration, so Terraform leaves them alone.
- **Why B is incorrect**: State is not trusted blindly. The default refresh during planning detects that the remote object is gone.
- **Why D is incorrect**: Importing adopts an object that still exists. Here the object no longer exists, so Terraform plans to create it again.
</details>

---

### Question 2: How Terraform orders resources (Objective 1a)

An engineer migrating from an Ansible playbook, which runs tasks from top to bottom, splits a new configuration into `compute.tf`, `network.tf`, and `dns.tf` in one directory. `compute.tf` contains:

```hcl
resource "aws_instance" "app" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t3.small"
  subnet_id     = aws_subnet.app.id
}
```

`network.tf` declares `aws_subnet.app`, and `dns.tf` declares an `aws_route53_record` whose `records` argument uses `aws_instance.app.private_ip`. She worries that Terraform will create the instance first because `compute.tf` sorts before `network.tf`.

**Which statement correctly predicts the order in which Terraform creates these three resources?**

- **A.** Subnet, then instance, then DNS record, because Terraform orders work by the references between resources
- **B.** Instance, then subnet, then DNS record, because Terraform reads `.tf` files alphabetically and creates in that order
- **C.** All three at once, because Terraform starts every create in parallel and retries any whose inputs are unknown
- **D.** The order of the blocks after Terraform joins the files, so she should move the subnet block to the top of `compute.tf`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Does file or block position mean anything to Terraform? No. Terraform loads every `.tf` file in the directory as one module and builds a dependency graph from the references inside expressions. `subnet_id = aws_subnet.app.id` makes the instance depend on the subnet, and the record's reference to `aws_instance.app.private_ip` makes the record depend on the instance, so the walk is subnet, then instance, then record. Resources with no path between them run in parallel. This is the declarative model: you describe relationships, and Terraform derives the order.

#### Distractor Analysis
- **Why B is incorrect**: File names have no effect on ordering. Only the dependency graph does.
- **Why C is incorrect**: Parallelism applies only to graph nodes that have no dependency between them. Terraform waits for upstream nodes; it does not start everything and retry.
- **Why D is incorrect**: Block position inside or across files is irrelevant, so moving the block changes nothing.
</details>

---

### Question 3: Standardizing environments (Objective 1b)

A company built its `dev`, `stage`, and `prod` networks by hand. An audit finds that the three Application Load Balancers use different TLS security policies and that `stage` lacks the WAF association that `prod` has. Each environment lives in its own AWS account, and each account has its own state bucket that only that environment's pipeline role can write.

Leadership wants every environment built from the same reviewed code, and a mistake in `dev` must never be able to touch `prod` state.

**Which IaC pattern meets both goals with the LEAST duplicated code?**

- **A.** Copy the production configuration into `dev/` and `stage/` folders and edit the values in each copy before applying it
- **B.** Keep all three environments in one root configuration and one state, and use `-target` to apply one environment at a time
- **C.** Use one root configuration with three CLI workspaces and one `.tfvars` file per environment, all in a shared backend
- **D.** Publish one versioned module and call it from a small root configuration per environment, each with its own backend

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
How can each account keep its own state while consuming the same reviewed network definition? A versioned module holds the reviewed logic once, including the TLS policy and the WAF association. Each environment's small root configuration only supplies variables and points at its own account's state bucket, so the pipeline role for `dev` never has the credentials or backend settings to write `prod` state. Drift between environments becomes a visible difference in variables or module versions instead of an accident.

#### Distractor Analysis
- **Why A is incorrect**: Three full copies triple the code to maintain, and the copies drift apart, which is the failure the audit found.
- **Why B is incorrect**: One state holds every environment, so a bad `dev` change runs with credentials that can reach `prod`. `-target` is meant for exceptional recovery, not routine isolation.
- **Why C is incorrect**: CLI workspaces in one working directory share a single backend configuration. That cannot honour separate per-account state buckets and roles, so it fails the isolation goal.
</details>

---

### Question 4: Audit evidence for changes (Objective 1b)

A payments company must show auditors three things for every production infrastructure change: the exact diff that was approved, who approved it, and a record tying the deployment to the exact Terraform plan reviewed. Today engineers change resources in the AWS console, and CloudTrail records the API calls.

**Which workflow produces all three pieces of evidence with the LEAST manual effort?**

- **A.** Annotate CloudTrail events with the ticket number after each engineer completes a console change
- **B.** Approve the displayed CI plan in the PR and apply its corresponding saved plan file
- **C.** Approve the configuration diff in Git and run a fresh automatic apply after the merge
- **D.** Archive the state snapshots before and after each apply and retain the corresponding Git commit

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which artifact proves that what ran is exactly what was approved? A saved plan. With configuration in version control, the pull request records who approved. The CI job runs `terraform plan -out=tfplan` and attaches the human-readable plan to the PR, so reviewers see the exact diff. Passing that file to `terraform apply` executes only the actions it contains. If someone changed the state in the meantime, Terraform rejects the plan as stale instead of quietly applying something different. All three items come from the normal workflow with no manual bookkeeping.

#### Distractor Analysis
- **Why A is incorrect**: CloudTrail shows what happened after the fact. There is no diff approved before the change.
- **Why C is incorrect**: `apply -auto-approve` creates a new plan at apply time, which can differ from what reviewers saw, so you cannot prove that only the approved diff ran.
- **Why D is incorrect**: State snapshots show results after the change. They contain no approval record and no reviewed diff.
</details>

---

### Question 5: Replacing instead of patching (Objective 1b)

An operations team patches 40 long-lived VMs over SSH every month. After two years no two servers have the same package versions, and rebuilding a failed node by hand takes a day. The team now bakes a versioned image with Packer and passes its ID to Terraform:

```hcl
resource "aws_instance" "api" {
  count         = 40
  ami           = var.api_ami_id
  instance_type = "m7i.large"
}
```

When the team changes `api_ami_id` to the new image, the plan shows that every `aws_instance.api` instance `must be replaced`. A senior engineer asks whether Terraform can patch the running servers instead.

**Which statement best explains why replacement is the intended IaC behaviour here?**

- **A.** Replacement resets instance drift detected during refresh, even if the configured image ID stays unchanged
- **B.** Rebuilding from the selected image gives each replacement the same tested starting point
- **C.** The image change can become an in-place update after a refresh-only apply records it
- **D.** Switching from numeric indices to stable keys lets existing instances adopt the new image

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Why does the plan say "must be replaced" here when a tag change would say "update in-place"? The provider marks `ami` as an argument that cannot change on an existing instance, so Terraform plans a replacement. That fits the immutable infrastructure pattern the team just adopted: instead of mutating servers, each one is recreated from a tested, versioned image, so rebuilding a node uses the same image as a deployment. Subsequent manual changes can still cause drift. Patching in place is exactly what produced the snowflake servers.

#### Distractor Analysis
- **Why A is incorrect**: The scenario identifies a changed AMI as the replacement trigger. A refresh reads remote attributes, and it does not enforce a uniform guest package set.
- **Why C is incorrect**: Refresh-only mode syncs state with reality. It does not change the provider's rule that a new AMI requires a new instance.
- **Why D is incorrect**: `count` versus `for_each` changes how instances are keyed, not whether an attribute can be updated in place.
</details>

---

### Question 6: Authorizing a plan across services (Objective 1c)

A deployment job now manages an AWS S3 bucket and a GitHub repository through their respective providers. It uses an AWS role to read the bucket. Both plugins install successfully, but refreshing the private repository returns HTTP 401. The GitHub provider has no credentials, and the organization accepts GitHub App installation tokens with access to this repository.

**Which change lets the same job plan both resources?**

- **A.** Grant the AWS role read access to the repository ARN in IAM
- **B.** Authenticate the Terraform CLI to the public provider registry
- **C.** Add a dependency from the repository to the bucket in the configuration
- **D.** Supply an authorized installation token to the GitHub provider during the run

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Which service decides whether the repository can be read? GitHub checks the identity presented by its provider. The same Terraform run can use the AWS role for S3 and a repository-scoped installation token for GitHub.

#### Distractor Analysis
- **Why A is incorrect**: An AWS IAM policy grants permissions for AWS APIs. GitHub controls access to the private repository.
- **Why B is incorrect**: Registry authentication governs package access. The plugins already installed successfully.
- **Why C is incorrect**: An explicit dependency orders operations. It cannot authenticate a GitHub request.
</details>

---

### Question 7: What "multi-cloud" means in Terraform (Objective 1c)

A CTO wants to avoid lock-in and asks for "one Terraform codebase that deploys our VM-based service to either AWS or Azure by flipping a variable." An engineer researches how Terraform supports multiple clouds before committing to a design.

**Which statement accurately describes Terraform's multi-cloud model?**

- **A.** You write provider-specific resources for each cloud, optionally behind modules with a shared interface, and run one workflow
- **B.** You set a resource's `provider` meta-argument from `var.cloud`, so one `aws_instance` block becomes an Azure VM whenever needed
- **C.** You declare both providers in `required_providers`, and Terraform maps each `aws_*` type to the matching `azurerm_*` type
- **D.** You pass an AzureRM provider configuration to a module whose VM resource type is `aws_instance`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What stays the same across clouds, and what does not? The language, the init, plan, and apply workflow, state handling, and module patterns are identical. Resources are not: `aws_instance` and `azurerm_linux_virtual_machine` come from different providers with different arguments. The realistic design is a module per cloud that exposes the same inputs and outputs, with each root configuration choosing one. Terraform reduces lock-in in workflow and skills; it does not translate one cloud's resources into another's.

#### Distractor Analysis
- **Why B is incorrect**: The `provider` meta-argument takes a static reference such as `aws.west`, not an expression, and the selected provider must implement the resource type; AzureRM has no `aws_instance`.
- **Why C is incorrect**: Terraform has no cross-provider type mapping. Declaring two providers only makes both available.
- **Why D is incorrect**: The module requires the AWS provider for its AWS resource type. Passing AzureRM cannot satisfy that requirement.
</details>

---

### Question 8: One workflow across platforms and services (Objective 1c)

A bank runs core systems on VMware vSphere in its own data centers and new digital services on Google Cloud. Onboarding a service takes five tickets: a vSphere VM, a Cloud SQL instance, a GitHub repository, a PagerDuty service, and a Datadog monitor, each created through a different web console.

The platform team wants one reviewable change that provisions all five and shows the complete diff before anything is created.

**Which approach meets this requirement?**

- **A.** Use Terraform for the Google Cloud resources only, because providers cover public clouds but not on-premises platforms
- **B.** Use Terraform for vSphere and Google Cloud, and a separate script for the SaaS tools, because those are not infrastructure
- **C.** Write one configuration that uses the vSphere, Google, GitHub, PagerDuty, and Datadog providers, and review one plan
- **D.** Write five configurations, one per platform, and apply them in sequence, because a configuration holds one provider

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
What makes Terraform service-agnostic? Any system with an API can have a provider: on-premises platforms such as vSphere (hybrid cloud), public clouds, and SaaS tools such as GitHub, PagerDuty, and Datadog. Putting all five in one configuration gives one `terraform plan` that shows every planned change, one approval, and one apply, with cross-service references (for example the Datadog monitor tagged with the Cloud SQL instance name) wired automatically.

#### Distractor Analysis
- **Why A is incorrect**: Providers exist for on-premises platforms such as vSphere, so the premise is false and three of the five items would stay manual.
- **Why B is incorrect**: SaaS settings are managed through providers like any other API, and a separate script breaks the single reviewable diff.
- **Why D is incorrect**: A configuration can use many providers. Five sequential applies produce five diffs, not one.
</details>

---

### Question 9: An unchanged branch after a partial rollout (Objective 1a)

An apply created two of three independent objects before the provider returned a quota error. The two successes were recorded in state and still exist. The quota is now available. What should a fresh normal plan of the unchanged branch propose?

- **A.** Create the missing object using the same configuration
- **B.** Replace the two recorded objects before completing the rollout
- **C.** Reapply the creation steps for all three objects in order
- **D.** Wait for a configuration edit before proposing any operations

<details><summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What does the configuration describe? It specifies the desired objects. Comparing that declaration with refreshed state leaves one create.

#### Distractor Analysis
- **Why B is incorrect**: The two recorded objects already satisfy the declaration.
- **Why C is incorrect**: Terraform determines operations from current differences.
- **Why D is incorrect**: A difference in infrastructure can produce a plan even when the source revision is unchanged.
</details>

---
