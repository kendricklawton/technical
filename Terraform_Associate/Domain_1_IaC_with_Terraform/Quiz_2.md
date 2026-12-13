# Domain 1 — Quiz 2: Infrastructure as Code with Terraform

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 9 exam-style questions (5 multiple choice · 2 multiple answer · 2 true/false) · about 1 minute each · answers hidden · full distractor analysis

---

### Question 1 (Objective 1a)

Terraform manages `aws_instance.app` with `tags = { Owner = "platform" }`. An engineer changes the tag to `Owner = "data"` in the AWS console.

**What does the next `terraform plan` propose?**

- **A.** No changes, because neither the configuration nor the state file has been edited
- **B.** An in-place update that sets the `Owner` tag back to `platform`
- **C.** Replacement of the instance, because its attributes no longer match the state
- **D.** No changes, only a note that the object was changed outside Terraform

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Where does the desired value live? In the configuration. A normal plan first refreshes `aws_instance.app`, reads `Owner = "data"`, and reports it under "Objects have changed outside of Terraform". It then compares that real value with the configured `platform`. Tags can be changed through the API, so the plan proposes `~ update in-place` to restore the declared value. Terraform moves real infrastructure toward the configuration; it never rewrites your `.tf` files to match the world.

#### Distractor Analysis
- **Why A is incorrect**: A plan does not compare files alone. The refresh reads the live tag, and that difference is what the plan resolves.
- **Why C is incorrect**: Replacement happens only when an argument cannot be changed in place. Tags can, so the plan shows an update.
- **Why D is incorrect**: The note appears, but the proposed update follows it. Only a refresh-only plan stops at reporting the change.
</details>

---

### Question 2 (Objective 1b)

A merged pull request changed a load balancer's listener settings and broke production. The previous commit is known to work.

**What is the IaC way to restore the working configuration?**

- **A.** Restore the previous state file version from the backend, then run `terraform apply`
- **B.** Fix the listener in the console, then run `terraform apply -refresh-only` to record it
- **C.** Run `terraform destroy`, then apply the previous commit to rebuild the load balancer
- **D.** Revert the commit in version control, review the plan, and apply it

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Where is the known-good definition? In the Git history. Reverting the commit restores the previous configuration, and the normal plan and apply bring the real listener back in line with it, through the same review steps as any other change. That is the rollback advantage of keeping infrastructure in version control: the fix is itself a reviewed, recorded change.

#### Distractor Analysis
- **Why A is incorrect**: State records what Terraform last saw; it does not define what should exist. Restoring an older state file does not change the listener, and the next refresh reads the broken settings anyway.
- **Why B is incorrect**: The configuration still declares the broken settings, so the next normal apply would put them back. A refresh-only apply only updates state.
- **Why C is incorrect**: Destroying production causes an outage that is not needed, because an in-place update can restore the listener.
</details>

---

### Question 3 (Objective 1c)

A configuration uses the AWS and Cloudflare providers. A Cloudflare DNS record sets its target to `aws_lb.app.dns_name`, and the record's block appears above the load balancer's block in `main.tf`.

**How does Terraform order these two resources during apply?**

- **A.** It creates the load balancer first, because the record references one of its attributes
- **B.** It creates the record first, because its block appears earlier in the file
- **C.** It creates both at the same time, because resources from different providers never depend on each other
- **D.** It fails, because a resource cannot reference a resource from a different provider

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Does a provider boundary hide a reference? No. Terraform builds one dependency graph for the whole configuration, whatever provider each resource uses. The expression `aws_lb.app.dns_name` is an implicit dependency, so the record waits until AWS returns the load balancer's DNS name, and only then sends that value to Cloudflare. This is how one plan wires together services from different vendors.

#### Distractor Analysis
- **Why B is incorrect**: Block position has no effect on order. Only the dependency graph decides it.
- **Why C is incorrect**: Resources from different providers run concurrently only when no dependency path connects them. Here the reference creates one.
- **Why D is incorrect**: Cross-provider references are normal. Any attribute can feed an argument of a resource from another provider.
</details>

---

### Question 4 (Objective 1a)

**Which TWO statements describe Terraform's declarative approach? (Select TWO)**

- **A.** You write the API calls in the order they must run, and Terraform executes them as written
- **B.** Terraform reapplies every resource on each run to make sure the infrastructure stays correct
- **C.** You describe the resources you want, and Terraform works out the actions that reach that state
- **D.** Terraform replays the commands recorded during the last apply to rebuild an environment
- **E.** Applying an unchanged configuration to matching infrastructure makes no changes

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: C, E**

#### Explanation
What do you write: steps or an outcome? In HCL you declare the outcome, such as "two instances in this subnet". Terraform compares it with state and the refreshed real objects, then plans only the create, update or destroy actions needed to close the gap. When nothing differs, the plan reports `No changes.`, which is what makes repeated applies safe (idempotent).

#### Distractor Analysis
- **Why A is incorrect**: That describes an imperative script. Terraform derives the actions and their order itself.
- **Why B is incorrect**: Terraform acts only on differences. Resources that already match are left alone.
- **Why D is incorrect**: Terraform keeps no command history. Each plan is computed fresh from configuration, state and real infrastructure.
</details>

---

### Question 5 (Objective 1b)

Reviewers approve infrastructure pull requests by reading the code, but they cannot tell which resources a change will replace.

**Which addition to the review process gives them that information?**

- **A.** Run `terraform validate` on each pull request and post the result
- **B.** Run `terraform fmt -check` so every change follows the canonical style
- **C.** Run `terraform plan` on each pull request and post its output for review
- **D.** Run `terraform show` on each pull request and post the current state for review

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Which command predicts what a change will do to real infrastructure? Only `terraform plan`. It compares the proposed configuration with state and the refreshed real objects and lists every create, update, destroy and replacement (`-/+`). Posting the plan to the pull request lets reviewers approve the impact, not just the code. HCP Terraform does this automatically with speculative plans.

#### Distractor Analysis
- **Why A is incorrect**: `validate` checks syntax and internal consistency without reading state or calling provider APIs, so it cannot know what would be replaced.
- **Why B is incorrect**: `fmt -check` reports formatting problems only.
- **Why D is incorrect**: Without a plan file, `terraform show` displays the current state. That describes what exists now, not what the change will do.
</details>

---

### Question 6 (Objective 1c)

**A configuration uses the `aws`, `azurerm` and `datadog` providers. Which TWO tasks does Terraform core perform the same way for all three? (Select TWO)**

- **A.** Building one dependency graph from the references between all resources
- **B.** Recording each managed object's binding and attributes in state
- **C.** Authenticating to each service's API with that service's credentials
- **D.** Defining which arguments each resource type accepts
- **E.** Retrying API calls when a service returns a rate-limit error

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, B**

#### Explanation
Which work belongs to Terraform core, and which to each provider? Core reads the configuration, builds the dependency graph, creates the plan and stores state, the same way for every provider. Each provider plugin handles everything specific to its service: authentication, the schemas of its resource types, and the API calls themselves, including retries. That split is why one workflow can span many platforms.

#### Distractor Analysis
- **Why C is incorrect**: Each provider authenticates on its own, with credentials for its own service.
- **Why D is incorrect**: Resource schemas come from the provider. Core learns them from the plugin.
- **Why E is incorrect**: API calls, and the retry logic around them, are implemented in the provider.
</details>

---

### Question 7 (Objective 1a)

A teammate deletes the `aws_s3_bucket.logs` block from the configuration and makes no other change. The bucket is still recorded in state.

**What does the next `terraform plan` propose for the bucket?**

- **A.** Destroying the bucket, because the configuration no longer declares it
- **B.** No change; Terraform stops tracking the bucket and leaves it running
- **C.** An error, because state contains a resource that has no configuration
- **D.** No change until someone runs `terraform destroy -target=aws_s3_bucket.logs`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
In a declarative tool, what does a missing block mean? It means "this object should not exist". The plan finds `aws_s3_bucket.logs` in state with no matching configuration and proposes destroying it, with the reason `(because aws_s3_bucket.logs is not in configuration)`. To stop managing an object without destroying it, you need a `removed` block with `lifecycle { destroy = false }`, or `terraform state rm`.

#### Distractor Analysis
- **Why B is incorrect**: Forgetting an object takes an explicit `removed` block or `terraform state rm`. Deleting the block on its own means "destroy".
- **Why C is incorrect**: An object in state with no configuration is a normal situation, and the plan handles it by destroying the object.
- **Why D is incorrect**: The normal plan already includes the destroy. No targeting is needed.
</details>

---

### Question 8 (Objective 1b)

**True or False:** Once every environment is built from the same Terraform modules, the environments cannot drift from their configuration.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
Can a module stop someone from clicking in a console? No. IaC makes environments consistent at the moment they are applied and makes drift detectable: the next plan's refresh reveals out-of-band changes, and an apply restores the declared values. Preventing drift also takes process, such as limiting write access outside the pipeline and running plans regularly or using HCP Terraform drift detection.

#### Distractor Analysis
- **Why A (True) is incorrect**: Console edits, scripts and emergency fixes can all make real infrastructure differ from the configuration. Terraform detects and corrects drift; it does not prevent it.
</details>

---

### Question 9 (Objective 1c)

**True or False:** Terraform can manage GitHub team memberships and Datadog monitors with the same workflow it uses for cloud infrastructure.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
What does Terraform need in order to manage a service? Only a provider for that service's API. The GitHub and Datadog providers expose resource types such as `github_team_membership` and `datadog_monitor`, so these are declared, planned and applied exactly like cloud resources. They can also reference cloud resources in the same configuration.

#### Distractor Analysis
- **Why B (False) is incorrect**: Terraform is service-agnostic. SaaS settings are managed like any other resource, as long as a provider exposes them.
</details>

---
