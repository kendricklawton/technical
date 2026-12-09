# Domain 7 — Quiz 1: Maintain Infrastructure with Terraform

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 10 scenario questions · answers hidden · full distractor analysis

---

### Question 1: Generating configuration for hand-made resources (Objective 7a)

Three resources were created by hand in the AWS console: the S3 bucket `acme-legacy-reports`, the security group `sg-0a1b2c3d4e5f67890`, and the IAM role `legacy-batch`. An engineer writes three `import` blocks in `imports.tf` but no `resource` blocks for them. The file `generated.tf` does not exist yet. The engineer then runs:

```bash
terraform plan -generate-config-out=generated.tf
```

**Which statement describes what this command does?**

- **A.** It imports the three objects into state immediately and writes their configuration, so the next apply only confirms them
- **B.** It needs an empty `resource` block for each target first, and it fills those blocks with values read from AWS
- **C.** It writes a `resource` block for each target into `generated.tf` and plans the imports; state is unchanged until apply
- **D.** It writes the HCL into `generated.tf` and then deletes the `import` blocks, which are not needed after generation

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
When does a planned import change state? When Terraform applies it. For each `import` target that has no `resource` block, Terraform reads the object through the provider and writes a matching block into the new file. It refuses to run if the file already exists. It then plans the imports: each object shows `will be imported`, and nothing reaches state until `terraform apply`. HashiCorp still labels configuration generation experimental, so review the file, remove conflicting or computed arguments, and re-plan until it reports `3 to import, 0 to add, 0 to change, 0 to destroy`. After the apply the `import` blocks do nothing and can stay or be deleted.

#### Distractor Analysis
- **Why A is incorrect**: Planning never changes state. The imports happen during `apply`.
- **Why B is incorrect**: The CLI import command needs a destination resource block but does not populate it. Generation writes new blocks only for targets that have none.
- **Why D is incorrect**: Configuration generation writes to a new file and leaves the existing import declarations in place.
</details>

---

### Question 2: Importing through a VCS-driven workspace (Objective 7a)

The HCP Terraform workspace `payments-prod` is VCS-driven and authenticates to AWS with dynamic provider credentials; engineers have no AWS credentials on their laptops. An IAM role, `legacy-batch`, was created by hand and must now be managed by this workspace. The change must be reviewed in a pull request, and reviewers must see a plan before state changes.

**Which approach meets these requirements?**

- **A.** Add an `import` block and a matching `aws_iam_role` block in a pull request, then review and apply the merge-triggered run
- **B.** Run `terraform import aws_iam_role.batch legacy-batch` on a laptop, letting HCP Terraform run it remotely
- **C.** Add only the `aws_iam_role` block in a pull request, so that HCP Terraform adopts the role with the same name
- **D.** Pull the state with `terraform state pull`, add the role by hand, and `terraform state push` it after review

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Where does each kind of import run? An `import` block is part of the configuration, so it travels through the normal VCS workflow: the pull request's speculative plan shows `will be imported`, and the run after merge imports the role during apply, using the workspace's dynamic credentials. HashiCorp recommends `import` blocks for HCP Terraform for exactly this reason.

#### Distractor Analysis
- **Why B is incorrect**: The `terraform import` command always runs locally, even against an HCP Terraform workspace, so it cannot use the workspace's credentials. It also changes state with no plan and no review.
- **Why C is incorrect**: Terraform never adopts existing objects by name. It plans a create, and IAM rejects it with `EntityAlreadyExists`.
- **Why D is incorrect**: Hand-editing state bypasses the plan entirely and risks corrupting it. Nothing about it is reviewable in the sense required.
</details>

---

### Question 3: An import plan that also changes the object (Objective 7a)

An engineer imports the bucket `acme-legacy-reports` with an `import` block and a hand-written `resource "aws_s3_bucket" "reports"` block that sets only `bucket`. The plan shows:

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

- **A.** Apply the plan as shown, because Terraform skips in-place updates for objects that it imports in the same run
- **B.** Apply with `-target=aws_s3_bucket.reports`, so only the import portion of this plan is carried out
- **C.** Add `lifecycle { ignore_changes = all }` to the bucket, so the imported bucket is never modified by Terraform
- **D.** Add the existing tag to the `resource` block and plan again until it shows `1 to import, 0 to change`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What does the plan compare after the import? The imported object against your configuration, exactly as for any managed resource. The configuration has no tags, so Terraform plans to delete `CostCenter`. The goal of an import is a plan that changes nothing: copy the real settings into the configuration (`tags = { CostCenter = "fin-204" }`) and plan again until only the import remains. Then apply, and later tag changes go through code.

#### Distractor Analysis
- **Why A is incorrect**: An import and an update can happen in the same apply. Applying as shown removes the tag.
- **Why B is incorrect**: `-target` selects resources, not individual actions. The import and the update of the same resource still both apply.
- **Why C is incorrect**: The bucket would be left alone, but Terraform would also ignore every later change to its tags, which breaks the second requirement.
</details>

---

### Question 4: An import block inside a module (Objective 7a)

The bucket resource `aws_s3_bucket.logs` is declared in the child module `./modules/storage`, which the root module calls as `module "storage"`. An engineer adds this file to the child module:

```hcl
# modules/storage/imports.tf
import {
  to = aws_s3_bucket.logs
  id = "acme-central-logs"
}
```

`terraform init` fails with `Invalid import configuration`: "Import blocks are only allowed in the root module."

**Which change imports the bucket into the existing module resource?**

- **A.** Move the `aws_s3_bucket.logs` resource into the root module, since `import` blocks cannot target module resources
- **B.** Move the `import` block to the root module and set `to = module.storage.aws_s3_bucket.logs`
- **C.** Run `terraform import aws_s3_bucket.logs acme-central-logs` from inside `./modules/storage`
- **D.** Keep the block in the module and add `provider = aws` to it, so the import uses the module's provider

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Where may an `import` block live, and what may it target? It may live only in the root module, but its `to` address can point anywhere in the module tree, including resources inside child modules. Moving the block to the root and addressing `module.storage.aws_s3_bucket.logs` imports the bucket into the module's existing resource, and the next plan shows it as `will be imported`.

#### Distractor Analysis
- **Why A is incorrect**: `to` can target resources in child modules, so there is no need to restructure the code.
- **Why C is incorrect**: Running Terraform inside the module's directory treats it as a separate root module with its own (empty) state. The import would land there, not in the real configuration's state.
- **Why D is incorrect**: `provider` is a real `import` block argument for choosing a non-default provider configuration, but it doesn't lift the root-module-only rule.
</details>

---

### Question 5: Which address manages this instance? (Objective 7b)

A state file tracks about 1,800 resource instances. A security scan reports that EC2 instance `i-0f1e2d3c4b5a69788` is misconfigured, and the team must find which resource address in the configuration manages it. The bastion host has the Terraform CLI but no `jq` or `grep`.

**Which single command prints just the matching address, without a second filtering step?**

- **A.** `terraform state show i-0f1e2d3c4b5a69788`
- **B.** `terraform output -json`, which lists the IDs of every managed object
- **C.** `terraform show -json`, which prints the whole state as one JSON document
- **D.** `terraform state list -id=i-0f1e2d3c4b5a69788`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Which state command can filter? `terraform state list` prints addresses, and it accepts a resource address prefix (`terraform state list module.compute`) or `-id=ID`, which keeps only instances whose `id` attribute equals the given value. The result is the one address, for example `module.compute.aws_instance.worker["blue"]`, which you can then pass to `terraform state show`.

#### Distractor Analysis
- **Why A is incorrect**: `state show` takes a resource address, not a remote object ID.
- **Why B is incorrect**: `terraform output` prints root-module output values only. Most resources are never exposed as outputs.
- **Why C is incorrect**: The ID is in that document, but without `jq` or `grep` you would be searching 1,800 resources by eye. It answers the question only indirectly.
</details>

---

### Question 6: Plan JSON for a policy scanner (Objective 7b)

A pipeline saves a plan with `terraform plan -out=tfplan`. A policy scanner in the next job needs the machine-readable JSON representation of exactly that saved plan, including its `resource_changes` list.

**Which command produces it?**

- **A.** `terraform state pull tfplan > plan.json`
- **B.** `terraform show -json tfplan > plan.json`
- **C.** `terraform plan -json > plan.json`
- **D.** `terraform output -json tfplan > plan.json`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Which command renders an existing plan file? `terraform show` displays state, or a saved plan file given as an argument, and `-json` switches to the documented JSON representation (`format_version`, `resource_changes`, `prior_state`, `configuration`). Because it reads the saved file, the scanner evaluates exactly the plan that `terraform apply tfplan` will execute.

#### Distractor Analysis
- **Why A is incorrect**: `state pull` prints the current state from the backend; it does not read plan files.
- **Why C is incorrect**: It creates a *new* plan instead of reading the saved one, and `-json` here streams machine-readable UI messages rather than the plan document.
- **Why D is incorrect**: `terraform output` reads root output values from state; it cannot interpret a plan file.
</details>

---

### Question 7: A restorable snapshot before surgery (Objective 7b)

Before running several `terraform state mv` commands against a remote S3 state, an engineer wants a local copy of the current state in Terraform’s native state format for recovery. The snapshot must include resource bindings and the state's lineage and serial.

**Which command creates that copy?**

- **A.** `terraform show -json > before.json`
- **B.** `terraform output -json > before.json`
- **C.** `terraform state pull > before.tfstate`
- **D.** `cp .terraform/terraform.tfstate before.tfstate`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Which command returns the raw state rather than a rendering of it? `terraform state pull` downloads the current state from the configured backend and renders it to stdout in the state format supported by the local Terraform version, including `version`, `serial` and `lineage`. That is the input format for `terraform state push`. A later move can advance the remote serial, in which case a normal push of this older snapshot is rejected. A backup alone does not authorize overwriting newer changes.

#### Distractor Analysis
- **Why A is incorrect**: `show -json` produces a different, read-only JSON representation that `state push` cannot load.
- **Why B is incorrect**: It captures only the root output values, not the resources.
- **Why D is incorrect**: That file holds the working directory's backend settings, not the managed resources.
</details>

---

### Question 8: Logs for a provider bug report (Objective 7c)

An apply against Azure fails with an opaque HTTP 400 error. The provider's maintainers ask for a log file named `azurerm-trace.log` at the most detailed level, containing the provider plugin's logs without Terraform Core's graph-walk messages.

**Which environment variables produce that file?**

- **A.** `TF_LOG_PROVIDER=TRACE` and `TF_LOG_PATH=azurerm-trace.log`
- **B.** `TF_LOG=TRACE` and `TF_LOG_PATH=azurerm-trace.log`
- **C.** `TF_LOG_PROVIDER=DEBUG` and `TF_LOG_PATH=azurerm-trace.log`
- **D.** `TF_LOG_PATH=azurerm-trace.log` alone, because a log path turns on `TRACE` automatically

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Which variable scopes logging to one component? `TF_LOG_PROVIDER` sets the level for provider plugins only, and `TF_LOG_CORE` does the same for Terraform Core; `TF_LOG` sets both. `TRACE` is the most verbose level (then `DEBUG`, `INFO`, `WARN`, `ERROR`). `TF_LOG_PATH` appends the enabled logs to the named file instead of stderr.

#### Distractor Analysis
- **Why B is incorrect**: It yields a trace log, but one that includes Terraform Core's messages, which the maintainers asked to exclude.
- **Why C is incorrect**: `DEBUG` is less detailed than `TRACE`.
- **Why D is incorrect**: `TF_LOG_PATH` only says where logs go. With no level set, logging stays off and nothing is written.
</details>

---

### Question 9: Structured logs for a log platform (Objective 7c)

A platform team wants Terraform's own diagnostic logs shipped to its log platform as structured JSON, one object per line, at the most detailed level available.

**Which setting produces those logs?**

- **A.** `TF_LOG=TRACE terraform plan -json`
- **B.** `TF_LOG=DEBUG TF_LOG_PATH=terraform.json terraform plan`
- **C.** `TF_LOG=TRACE TF_LOG_PATH=terraform.json terraform plan`
- **D.** `TF_LOG=JSON terraform plan`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Is there a log level that changes the format? Yes. `TF_LOG=JSON` enables logging at `TRACE` level and encodes each entry as JSON, which a log platform can parse field by field. Combine it with `TF_LOG_PATH` to write the entries to a file. HashiCorp treats this log encoding as an unstable interface.

#### Distractor Analysis
- **Why A is incorrect**: `-json` changes the command's normal UI output on stdout into JSON messages. Diagnostic logs stay in text format.
- **Why B is incorrect**: A file name doesn't change the format, and `DEBUG` is not the most detailed level.
- **Why C is incorrect**: TRACE has the required verbosity. A log path with a JSON extension still receives text-formatted diagnostic logs.
</details>

---

### Question 10: Debug logs without a noisy console (Objective 7c)

A CI job stores Terraform's stdout (the human-readable plan) as a review artifact and streams stderr to the job console. Engineers need a `DEBUG` log kept for every run as a separate file, and the job console must not be flooded with log lines.

**Which configuration meets both requirements?**

- **A.** `TF_LOG=DEBUG` only, because log lines go to stdout and therefore land in the stored artifact
- **B.** `TF_LOG_PATH=debug.log` only, then archive `debug.log` along with the plan artifact
- **C.** `TF_LOG=DEBUG` and `TF_LOG_PATH=debug.log`, then archive `debug.log` with the job
- **D.** `TF_LOG=DEBUG` and the `-no-color` flag, which writes log lines to a separate stream

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Where do logs go by default? To stderr, which here is the job console. Setting `TF_LOG_PATH` sends the enabled log output to that file instead (appending to it), so the console shows only Terraform's normal messages and the archived file holds the full `DEBUG` log.

#### Distractor Analysis
- **Why A is incorrect**: Logs go to stderr, not stdout, so they flood the console and never reach the artifact.
- **Why B is incorrect**: Without a level from `TF_LOG` (or `TF_LOG_CORE`/`TF_LOG_PROVIDER`), nothing is logged, so the file stays empty.
- **Why D is incorrect**: `-no-color` only removes color codes from normal output. It does not redirect logs.
</details>

---
