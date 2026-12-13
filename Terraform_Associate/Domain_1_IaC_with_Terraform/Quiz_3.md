# Domain 1 — Quiz 3: Infrastructure as Code with Terraform

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 9 exam-style questions (5 multiple choice · 2 multiple answer · 2 true/false) · about 1 minute each · answers hidden · full distractor analysis

---

### Question 1 (Objective 1b)

A team must create 50 S3 buckets that differ only in their names, and later change one setting on all of them at once.

**What does managing them as code with Terraform make possible?**

- **A.** Creating one bucket in the console and having Terraform copy it 49 times
- **B.** Writing 50 separate configurations, one per bucket, each with its own state
- **C.** One `resource` block with `for_each` over the 50 names, edited once per change
- **D.** A `local-exec` provisioner that loops over the names and calls the AWS CLI for each

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Why write the bucket only once? Because the configuration is code. One `resource` block with `for_each` describes all 50 buckets, Terraform tracks each bucket at its own instance address, and one edit to the block plans the same change for every bucket. The consistency comes from one reviewed definition, not from repeated manual work.

#### Distractor Analysis
- **Why A is incorrect**: Terraform does not copy objects from the console. It creates what the configuration declares.
- **Why B is incorrect**: Fifty copies of the same code must each be edited, and they drift apart over time. That is the problem IaC removes.
- **Why D is incorrect**: Terraform does not track what a provisioner's CLI calls create, so it could not plan later changes to those buckets or destroy them.
</details>

---

### Question 2 (Objective 1a)

**True or False:** If the state file is lost, Terraform rediscovers the existing resources on the next plan by matching the configuration to objects in the cloud.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
How does Terraform know which existing objects it manages? Only through state. Without state, the next plan has no bindings and proposes creating every resource again, which either fails on unique names or creates duplicates. Recovery means restoring a state backup, such as a previous version in a versioned S3 bucket, or importing each object again with `import` blocks.

#### Distractor Analysis
- **Why A (True) is incorrect**: Terraform does not search providers for matching objects. Bindings exist only in state, and adopting an existing object is an explicit import.
</details>

---

### Question 3 (Objective 1c)

A configuration manages AWS resources and VMware vSphere VMs. It runs on a CI runner hosted in AWS, but the vCenter API is reachable only from the corporate network, and the vSphere operations time out.

**What does Terraform need?**

- **A.** An agent installed on each ESXi host so the provider can deploy VMs
- **B.** SSH access from the runner to every VM that the configuration creates
- **C.** The vSphere resources moved into another tool, because one configuration cannot mix cloud and on-premises providers
- **D.** A network path from wherever Terraform runs to the vCenter API endpoint

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Where do the API calls come from? From the machine that runs Terraform. Each provider plugin runs alongside Terraform core and calls its platform's API directly, so the runner must be able to reach vCenter. Hybrid setups usually run Terraform inside the corporate network for this reason, for example on a self-hosted runner or an HCP Terraform agent. Nothing is installed on the managed platform.

#### Distractor Analysis
- **Why A is incorrect**: Terraform is agentless. The vSphere provider talks to the vCenter API; nothing runs on the hosts.
- **Why B is incorrect**: Creating VMs is an API operation against vCenter. SSH to the VMs matters only for provisioners.
- **Why C is incorrect**: One configuration can combine cloud and on-premises providers. The problem is network reachability, not the mix.
</details>

---

### Question 4 (Objective 1b)

**Which TWO benefits come from keeping Terraform configuration in version control? (Select TWO)**

- **A.** Git locks the state while an apply runs, so two engineers cannot apply at the same time
- **B.** Every change has a history showing who changed what, when, and why
- **C.** Committing `terraform.tfstate` alongside the code keeps state safe without a remote backend
- **D.** Changes can be reviewed in a pull request before anyone applies them
- **E.** Git detects drift whenever someone changes infrastructure outside Terraform

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: B, D**

#### Explanation
What does Git actually add? A reviewed, recorded history of intent. Pull requests let teammates and automated checks, such as a speculative plan, examine a change before it reaches infrastructure. The commit log gives an audit trail and a known-good version to revert to. Locking, safe state storage and drift detection come from backends and from running plans, not from Git.

#### Distractor Analysis
- **Why A is incorrect**: Locking is done by the state backend, such as S3 with `use_lockfile` or HCP Terraform. Git has no idea that an apply is running.
- **Why C is incorrect**: State can contain secrets in plain text and should not be committed. Git also offers no locking for it, so a remote backend is the right home.
- **Why E is incorrect**: Only a plan or refresh compares real infrastructure with state. Git sees only files.
</details>

---

### Question 5 (Objective 1a)

Terraform created `aws_instance.web` last week. Since then, someone has renamed the instance's `Name` tag in the console, and the configuration has not changed.

**How does the next plan find the instance that `aws_instance.web` manages?**

- **A.** State records the instance ID for `aws_instance.web`, and the refresh reads that object
- **B.** The provider searches for an instance whose `Name` tag matches the configuration
- **C.** The provider selects the instance whose attributes are closest to the configuration
- **D.** The `.terraform.lock.hcl` file records the IDs of the objects created by the last apply

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
How does Terraform connect a block in your code to an object in the cloud? Through state. After the create, Terraform stores the binding between the address `aws_instance.web` and the remote ID, such as `i-0abc123def4567890`. The refresh reads that exact ID, so the renamed tag shows up as drift on the same instance instead of breaking the link. Without that binding, Terraform could not tell which of many similar objects it owns.

#### Distractor Analysis
- **Why B is incorrect**: A tag is an attribute that can change. Terraform never uses it to identify the object.
- **Why C is incorrect**: Terraform does not guess by similarity. The binding in state is explicit.
- **Why D is incorrect**: The lock file records provider versions and checksums, not resource IDs.
</details>

---

### Question 6 (Objective 1c)

**Which TWO statements about provider tiers in the Terraform Registry are correct? (Select TWO)**

- **A.** Official providers are owned and maintained by HashiCorp
- **B.** Partner providers are written by HashiCorp and published under a partner's name
- **C.** Community providers can be used only after HashiCorp approves them for production
- **D.** Only official providers can be installed by `terraform init` from the public registry
- **E.** Partner providers are maintained by third-party companies against their own APIs

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, E**

#### Explanation
Who maintains a provider you are about to depend on? The Registry tier tells you. Official providers, in the `hashicorp` namespace, are owned and maintained by HashiCorp. Partner providers are written, maintained and tested by technology companies against their own APIs, through HashiCorp's partner program. Community providers are published by individuals or groups. `terraform init` installs all of them the same way, from their source addresses.

#### Distractor Analysis
- **Why B is incorrect**: The partner company writes and maintains a partner provider, not HashiCorp.
- **Why C is incorrect**: There is no approval step. Community providers install like any other, and evaluating them is up to you.
- **Why D is incorrect**: `terraform init` installs any published provider from its source address, whatever its tier.
</details>

---

### Question 7 (Objective 1c)

Terraform creates VMs in AWS and vSphere, and a `remote-exec` provisioner installs packages on each VM when it is created. Security now requires monthly patching of these long-running VMs.

**What happens to the packages when the team runs `terraform apply` each month with no configuration changes?**

- **A.** The provisioner runs again on every VM and installs the latest patches
- **B.** Terraform finds outdated packages during the refresh and plans an in-place update for each VM
- **C.** Nothing, because a creation-time provisioner runs only when its resource is created
- **D.** Terraform replaces every VM so that the provisioner can run on a fresh instance

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
When does a creation-time provisioner run? Once, when its resource is created. An unchanged configuration therefore produces `No changes.`, and packages inside the guest OS are invisible to the providers. Ongoing in-guest work is Day 2 configuration management, handled by tools such as Ansible, Chef or Puppet, or by building new images and replacing the VMs.

#### Distractor Analysis
- **Why A is incorrect**: Provisioners do not run again on later applies. Only creating (or replacing) the resource triggers them.
- **Why B is incorrect**: Providers read API attributes such as instance type and tags. Packages inside the guest OS are not resource attributes.
- **Why D is incorrect**: Terraform replaces a resource only when a planned change requires it or when you request it with `-replace`.
</details>

---

### Question 8 (Objective 1a)

```hcl
resource "aws_instance" "app" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  tags = {
    DeployedAt = timestamp()
  }
}
```

After a successful apply, every later `terraform plan` proposes an in-place update to this instance, although nobody has changed anything.

**Why?**

- **A.** The AWS provider sends tags on every run, so they always appear in the plan
- **B.** `timestamp()` produces a new value on every run, so the configuration never matches state
- **C.** The apply did not save its state, so Terraform has to apply the tags again
- **D.** A normal plan does not refresh tags, so it keeps comparing the configuration with stale stored values

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Why is the plan never empty? Idempotence needs a desired value that stays the same between runs. `timestamp()` is evaluated during apply, so the plan shows the tag changing from the stored time to `(known after apply)` on every run. The declared value never matches the stored one, so the plan is never empty. The usual fixes are a stable value, or `lifecycle { ignore_changes = [tags["DeployedAt"]] }`.

#### Distractor Analysis
- **Why A is incorrect**: Stable tags produce no diff. The provider updates only attributes that differ.
- **Why C is incorrect**: The apply succeeded and saved state. Missing state would make the plan propose a new instance, not a tag update.
- **Why D is incorrect**: Every normal plan refreshes tags. The diff comes from the configuration side.
</details>

---

### Question 9 (Objective 1b)

**True or False:** A team can destroy its test environment each evening and rebuild the same infrastructure the next morning from the same configuration and variable values.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
What makes the rebuild trustworthy? The definition lives in code, not in someone's memory. `terraform destroy` removes everything the state tracks, and `terraform apply` with the same configuration and inputs creates the same set of resources again. Teams use this to stop paying for idle environments. Data stored inside those resources, such as database rows, is not part of the configuration and needs its own backup.

#### Distractor Analysis
- **Why B (False) is incorrect**: Reproducibility is a core IaC benefit. The rebuilt resources get new IDs, but the same code defines them.
</details>

---
