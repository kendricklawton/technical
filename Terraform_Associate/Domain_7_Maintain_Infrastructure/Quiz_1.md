# Domain 7 — Quiz 1: Maintain Infrastructure with Terraform

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 10 exam-style questions (6 multiple choice · 2 multiple answer · 2 true/false) · about 1 minute each · answers hidden · full distractor analysis

---

### Question 1 (Objective 7a)

**True or False:** `terraform plan -generate-config-out=generated.tf` adds the objects targeted by `import` blocks to state as soon as the plan completes.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
When does a planned import change state? Only when Terraform applies it. For each `import` target without a `resource` block, Terraform reads the object through the provider and writes a matching block into the new file. It refuses to run if that file already exists. It then plans the imports, each shown as `will be imported`. HashiCorp labels configuration generation experimental, so review the file, remove conflicting or computed arguments, and plan again until only the imports remain.

#### Distractor Analysis
- **Why A (True) is incorrect**: Planning never writes state. The imports happen during `terraform apply`.
</details>

---

### Question 2 (Objective 7a)

A VCS-driven HCP Terraform workspace authenticates to AWS with dynamic provider credentials. It must start managing an IAM role that was created by hand. The change must be reviewed in a pull request, with a plan shown before state changes.

**Which TWO statements are true? (Select TWO)**

- **A.** An `import` block with a matching resource block, merged through a pull request, imports the role during the apply
- **B.** `terraform import` run on a laptop executes remotely in the workspace, using its dynamic credentials
- **C.** The `terraform import` CLI command writes to state immediately, without a plan to review
- **D.** A resource block alone makes Terraform adopt the existing role, because the names match
- **E.** Editing a pulled copy of the state and running `terraform state push` is the recommended method

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, C**

#### Explanation
Where does each kind of import run? An `import` block is part of the configuration, so it follows the normal VCS workflow. The pull request's speculative plan shows `will be imported`, and the run after merge imports the role during apply, using the workspace's credentials. The `terraform import` command is the older method. It always runs locally and writes straight to state, with no plan.

#### Distractor Analysis
- **Why B is incorrect**: The `terraform import` command runs locally even against an HCP Terraform workspace, so it cannot use the workspace's dynamic credentials.
- **Why D is incorrect**: Terraform never adopts existing objects by name. It plans a create, and IAM rejects it with `EntityAlreadyExists`.
- **Why E is incorrect**: Hand-editing state bypasses the plan entirely and risks corrupting it.
</details>

---

### Question 3 (Objective 7a)

An engineer imports a bucket with an `import` block and a hand-written `resource "aws_s3_bucket" "reports"` block that sets only `bucket`. The plan shows:

```text
  # aws_s3_bucket.reports will be updated in-place
  # (imported from "acme-legacy-reports")
  ~ resource "aws_s3_bucket" "reports" {
        bucket = "acme-legacy-reports"
      ~ tags   = {
          - "CostCenter" = "fin-204" -> null
        }
        # (other attributes unchanged)
    }

Plan: 1 to import, 0 to add, 1 to change, 0 to destroy.
```

The import must not modify the bucket, and Terraform must manage the bucket's tags from now on.

**What should the engineer do before applying?**

- **A.** Apply as shown, because imported objects skip in-place updates in the same run
- **B.** Apply with `-target=aws_s3_bucket.reports` so that only the import runs
- **C.** Add `lifecycle { ignore_changes = all }` to the bucket's resource block
- **D.** Add the existing tag to the resource block and plan again

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What does the plan compare after an import? The imported object against your configuration, as for any managed resource. The configuration has no tags, so Terraform plans to remove `CostCenter`. A clean import is one that changes nothing: copy the real settings into the configuration (`tags = { CostCenter = "fin-204" }`) and plan again until it shows `1 to import, 0 to change`.

#### Distractor Analysis
- **Why A is incorrect**: An import and an update can happen in the same apply. Applying as shown removes the tag.
- **Why B is incorrect**: `-target` selects resources, not individual actions. The import and the update of the same resource both still run.
- **Why C is incorrect**: The bucket would be left alone, but Terraform would also ignore every later tag change, which breaks the second requirement.
</details>

---

### Question 4 (Objective 7a)

**True or False:** An `import` block can be declared only in the root module, but its `to` address can target a resource inside a child module, such as `module.storage.aws_s3_bucket.logs`.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
Where may an `import` block live, and what may it target? An `import` block inside a child module fails with "Import blocks are only allowed in the root module." Its `to` address, however, can point anywhere in the module tree. A root-level block with `to = module.storage.aws_s3_bucket.logs` imports the bucket into the module's existing resource.

#### Distractor Analysis
- **Why B (False) is incorrect**: You don't need to move the resource into the root module. Only the `import` block itself has to be in the root.
</details>

---

### Question 5 (Objective 7b)

A state tracks about 1,800 resource instances.

**Which single command prints only the address that manages the EC2 instance `i-0f1e2d3c4b5a69788`?**

- **A.** `terraform state show i-0f1e2d3c4b5a69788`
- **B.** `terraform output -json`
- **C.** `terraform state list -id=i-0f1e2d3c4b5a69788`
- **D.** `terraform show -json`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Which state command can filter? `terraform state list` prints addresses. It accepts an address prefix (`terraform state list module.compute`) or `-id=ID`, which keeps only instances whose `id` attribute equals that value. The result is one address, for example `module.compute.aws_instance.worker["blue"]`, which you can pass to `terraform state show`.

#### Distractor Analysis
- **Why A is incorrect**: `state show` takes a resource address, not a remote object ID.
- **Why B is incorrect**: `terraform output` prints root-module outputs only. Most resources are never exposed as outputs.
- **Why D is incorrect**: The ID is in that document, but it prints the entire state, not just the matching address.
</details>

---

### Question 6 (Objective 7b)

A pipeline saved a plan with `terraform plan -out=tfplan`. A policy scanner needs the JSON representation of exactly that plan, including its `resource_changes`.

**Which command produces it?**

- **A.** `terraform show -json tfplan > plan.json`
- **B.** `terraform state pull tfplan > plan.json`
- **C.** `terraform plan -json > plan.json`
- **D.** `terraform output -json tfplan > plan.json`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Which command renders an existing plan file? `terraform show` displays the state, or a saved plan file given as an argument, and `-json` switches to the documented JSON format (`format_version`, `resource_changes`, `prior_state`, `configuration`). Because it reads the saved file, the scanner evaluates exactly the plan that `terraform apply tfplan` will execute.

#### Distractor Analysis
- **Why B is incorrect**: `state pull` prints the current state from the backend. It does not read plan files.
- **Why C is incorrect**: It creates a new plan instead of reading the saved one, and its `-json` output is a stream of UI messages, not the plan document.
- **Why D is incorrect**: `terraform output` reads root output values from state. It cannot read a plan file.
</details>

---

### Question 7 (Objective 7b)

Before running several `terraform state mv` commands against remote state, an engineer wants a local copy of the current state in Terraform's native format, including its lineage and serial.

**Which command creates that copy?**

- **A.** `terraform show -json > before.json`
- **B.** `terraform output -json > before.json`
- **C.** `cp .terraform/terraform.tfstate before.tfstate`
- **D.** `terraform state pull > before.tfstate`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Which command returns the raw state rather than a rendering of it? `terraform state pull` downloads the current state from the configured backend and prints it in Terraform's state format, including `version`, `serial`, and `lineage`. That is the format `terraform state push` accepts. If later changes advance the remote serial, a normal push of this older snapshot is rejected.

#### Distractor Analysis
- **Why A is incorrect**: `show -json` produces a different, read-only JSON format that `state push` cannot load.
- **Why B is incorrect**: It captures only the root output values, not the resources.
- **Why C is incorrect**: That file holds the working directory's backend settings, not the managed resources.
</details>

---

### Question 8 (Objective 7c)

A provider's maintainers ask for a log file named `azurerm-trace.log` at the most detailed level. It must contain the provider plugin's logs but not Terraform Core's.

**Which environment variables produce that file?**

- **A.** `TF_LOG=TRACE` and `TF_LOG_PATH=azurerm-trace.log`
- **B.** `TF_LOG_PROVIDER=TRACE` and `TF_LOG_PATH=azurerm-trace.log`
- **C.** `TF_LOG_PROVIDER=DEBUG` and `TF_LOG_PATH=azurerm-trace.log`
- **D.** `TF_LOG_PATH=azurerm-trace.log` alone

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which variable scopes logging to one component? `TF_LOG_PROVIDER` sets the level for provider plugins only, and `TF_LOG_CORE` does the same for Terraform Core. `TF_LOG` sets both. `TRACE` is the most verbose level, followed by `DEBUG`, `INFO`, `WARN`, and `ERROR`. `TF_LOG_PATH` appends the enabled logs to the named file instead of stderr.

#### Distractor Analysis
- **Why A is incorrect**: It produces a trace log, but one that also contains Terraform Core's messages.
- **Why C is incorrect**: `DEBUG` is less detailed than `TRACE`.
- **Why D is incorrect**: `TF_LOG_PATH` says only where logs go. With no level set, logging stays off and nothing is written.
</details>

---

### Question 9 (Objective 7c)

A platform team wants Terraform's diagnostic logs as structured JSON, one object per line, at the most detailed level available.

**Which setting produces those logs?**

- **A.** `TF_LOG=TRACE terraform plan -json`
- **B.** `TF_LOG=TRACE TF_LOG_PATH=terraform.json terraform plan`
- **C.** `TF_LOG=JSON terraform plan`
- **D.** `TF_LOG=DEBUG TF_LOG_PATH=terraform.json terraform plan`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Is there a log level that changes the format? Yes. `TF_LOG=JSON` enables logging at `TRACE` level and encodes each entry as a JSON object, which a log platform can parse field by field. Add `TF_LOG_PATH` to write the entries to a file. HashiCorp treats this encoding as an unstable interface.

#### Distractor Analysis
- **Why A is incorrect**: `-json` turns the command's normal output into JSON messages. The diagnostic logs stay in text format.
- **Why B is incorrect**: `TRACE` has the right verbosity, but a `.json` file name does not change the format, so the logs are still text.
- **Why D is incorrect**: A file name does not change the format, and `DEBUG` is not the most detailed level.
</details>

---

### Question 10 (Objective 7c)

**Which TWO statements about Terraform's detailed logs are true? (Select TWO)**

- **A.** `terraform apply -debug` turns on `DEBUG` logging for that one run
- **B.** `TF_LOG=INFO` also writes `DEBUG` and `TRACE` messages
- **C.** Level names are not case-sensitive, so `TF_LOG=debug` works like `TF_LOG=DEBUG`
- **D.** Lines from provider plugins carry the plugin's name, such as `provider.terraform-provider-aws_v6.0.0_x5`
- **E.** Terraform reads `TF_LOG` only from the CLI configuration file (`.terraformrc`), not from the shell environment

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: C, D**

#### Explanation
How does Terraform read the `TF_LOG` value? It matches the level name without regard to case, so `debug` and `DEBUG` select the same level. Log lines written by a provider plugin are prefixed with the plugin's name and version, which separates them from Terraform Core's lines when you report a provider bug.

#### Distractor Analysis
- **Why A is incorrect**: Terraform has no `-debug` flag. The command fails with `Failed to parse command-line flags`, because logging is controlled by environment variables.
- **Why B is incorrect**: A level includes itself and the less detailed levels. `INFO` writes `INFO`, `WARN` and `ERROR` messages, not `DEBUG` or `TRACE`.
- **Why E is incorrect**: `TF_LOG` is an environment variable. The CLI configuration file has no logging setting.
</details>

---
