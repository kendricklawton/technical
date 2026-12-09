# Domain 6 — Quiz 1: Terraform State Management

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 11 scenario questions · answers hidden · full distractor analysis

---

### Question 1: Recovering a local state file (Objective 6a)

A consultant manages a small lab with the default local backend (the configuration has no `backend` block). A `terraform apply` updated the tags on three existing instances in place; nothing was created or destroyed. Minutes later a cleanup script overwrote `terraform.tfstate` with an empty file. Nothing in the working directory is under version control.

**Which file can be restored as `terraform.tfstate` so that Terraform keeps managing the same three instances?**

- **A.** `.terraform/terraform.tfstate`, because `terraform init` keeps a cached copy of the latest state in that directory
- **B.** `terraform.tfstate.backup`, the copy the local backend saved before the apply changed the state
- **C.** `terraform.tfstate.d/default/terraform.tfstate`, where the local backend keeps the default workspace's history
- **D.** `.terraform.lock.hcl`, because it records the remote ID of each managed object along with provider checksums

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What does the local backend do before it overwrites state? It saves the previous snapshot as `terraform.tfstate.backup`. Because the apply only updated tags, that snapshot tracks exactly the same three instance IDs. Copy it back to `terraform.tfstate` and run `terraform plan`. The refresh reads the current tags from AWS, so Terraform manages all three instances again. The real lesson is that the default local backend keeps one previous snapshot. Versioned S3 storage or HCP Terraform can retain additional versions for recovery.

#### Distractor Analysis
- **Why A is incorrect**: When a backend is configured, that file caches the working directory's backend settings. It never holds managed resource state.
- **Why C is incorrect**: The `default` workspace's state is `terraform.tfstate` itself. `terraform.tfstate.d/` holds only non-default workspaces, and keeps no history.
- **Why D is incorrect**: The lock file records provider versions and checksums only.
</details>

---

### Question 2: Retiring a CLI workspace cleanly (Objective 6a)

An engineer used the local backend's CLI workspaces to test a feature: `terraform workspace new feature-x` followed by an apply that created 12 resources. Testing is finished. The engineer, still in `feature-x`, must remove the workspace *and* its infrastructure without leaving anything running unmanaged.

**Which sequence achieves this?**

- **A.** `terraform workspace delete feature-x` from inside the workspace, which destroys its resources and then removes the workspace
- **B.** `terraform workspace select default`, then `terraform workspace delete -force feature-x`, which destroys what the workspace tracks
- **C.** `terraform workspace select default`, then delete the `terraform.tfstate.d/feature-x` folder, since workspaces are read from disk
- **D.** `terraform destroy` in `feature-x`, then `terraform workspace select default` and `terraform workspace delete feature-x`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Does deleting a workspace ever destroy infrastructure? Never. A workspace is just a separate state, so its resources must be destroyed while that workspace is selected. `terraform workspace delete` then has three rules: you cannot delete the workspace you are in, you cannot delete `default`, and the workspace's state must be empty unless you pass `-force`. Destroying first, switching away, then deleting satisfies all three and leaves nothing behind.

#### Distractor Analysis
- **Why A is incorrect**: Terraform refuses to delete the active workspace, and a delete never runs a destroy.
- **Why B is incorrect**: `-force` deletes a workspace whose state is not empty, but it destroys nothing. The 12 resources keep running with no state tracking them.
- **Why C is incorrect**: Deleting the folder discards the state the same way, so the resources are orphaned exactly as with `-force`.
</details>

---

### Question 3: Working while a colleague holds the lock (Objective 6b)

A colleague's `terraform apply` is running against shared S3 state that uses `use_lockfile = true`. In another terminal, against the same configuration and state, you want to keep working without waiting.

**Which TWO commands can run without acquiring the colleague's state lock? (Select TWO)**

- **A.** `terraform plan`
- **B.** `terraform fmt -check -recursive`
- **C.** `terraform state rm 'aws_instance.scratch'`
- **D.** `terraform validate`
- **E.** `terraform import aws_instance.legacy i-0abc1234def567890`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: B, D**

#### Explanation
Which commands touch state at all? `fmt` only reads and rewrites files, and `validate` checks the configuration against provider schemas, so neither reads or locks state. With locking enabled on this backend, the listed plan, state removal, and import operations first acquire its lock. With the default `-lock-timeout=0s` they fail immediately with `Error acquiring the state lock`, which shows the lock ID, who holds it, and since when.

#### Distractor Analysis
- **Why A is incorrect**: `plan` locks the state while it refreshes and computes the diff.
- **Why C is incorrect**: `state rm` writes state, so it must take the lock.
- **Why E is incorrect**: The `terraform import` command writes the imported object straight into state, so it must take the lock.
</details>

---

### Question 4: Pipelines that collide (Objective 6b)

Two pipelines share one S3 state with `use_lockfile = true`: an hourly drift check that runs `terraform plan -refresh-only`, and a merge-triggered job that runs `terraform apply`. When they overlap, the second job fails at once with `Error acquiring the state lock`. The team wants the second job to wait up to ten minutes for the lock, and both jobs must keep using locking.

**Which change meets both requirements?**

- **A.** Add `-lock-timeout=10m` to the plan and apply commands in both pipelines
- **B.** Add `-lock=false` to the drift check, since a refresh-only plan never writes any state
- **C.** Run `terraform force-unlock` at the start of each job, so an old lock never blocks it
- **D.** Add `-parallelism=1` to both jobs, so they make fewer overlapping state writes

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
What does Terraform do by default when the lock is taken? It gives up immediately (`-lock-timeout=0s`). `-lock-timeout=10m` makes it retry acquiring the lock for up to ten minutes and then continue normally. If the prior writer releases its lock within ten minutes, the waiting job can acquire it. Otherwise the timeout still fails.

#### Distractor Analysis
- **Why B is incorrect**: The drift check would stop failing, but it would no longer take the lock, which breaks the requirement that both jobs keep locking. Its plan could also read state halfway through the other job's apply.
- **Why C is incorrect**: `force-unlock` would break a lock that a running apply legitimately holds, which invites exactly the concurrent writes locking prevents.
- **Why D is incorrect**: `-parallelism` limits concurrent resource operations within one run. It has nothing to do with the state lock.
</details>

---

### Question 5: One configuration, several state buckets (Objective 6c)

One root configuration is deployed to a `dev` and a `prod` AWS account, and each account has its own state bucket and key. An engineer writes:

```hcl
terraform {
  backend "s3" {
    bucket = var.state_bucket
    key    = "app/terraform.tfstate"
    region = "us-east-1"
  }
}
```

`terraform init` fails with `Variables not allowed`. The code must not be duplicated per environment, and environment-specific backend settings must live outside the `.tf` files.

**Which approach meets the requirements?**

- **A.** Compute the bucket name in a `locals` block from `terraform.workspace` and reference `local.state_bucket`
- **B.** Move the `backend` block into a child module that accepts the bucket name as an input variable
- **C.** Leave `bucket` out of the block and pass `-backend-config=prod.s3.tfbackend` to `terraform init`
- **D.** Keep `var.state_bucket` and export `TF_VAR_state_bucket`, which `init` reads even though it rejects `-var`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Why can't a backend use variables? Terraform configures the backend during `init`, before it evaluates any variables, locals, or data sources. Partial configuration solves this: leave the environment-specific arguments out of the `backend` block and supply them with `-backend-config=<file>` (HashiCorp suggests the `*.tfbackend` extension) or `-backend-config="key=value"`. Each pipeline initializes with its own file. On a workstation, switch environments with `terraform init -reconfigure -backend-config=dev.s3.tfbackend`, so dev state is never migrated into prod.

#### Distractor Analysis
- **Why A is incorrect**: Backend blocks reject locals for the same reason they reject variables.
- **Why B is incorrect**: Backends belong to the root module. Terraform ignores a `backend` block in a child module with a warning.
- **Why D is incorrect**: Backend blocks cannot reference `var.*` no matter how the variable is set, so the same error appears.
</details>

---

### Question 6: Moving existing state to S3 (Objective 6c)

The project manages 40 resources in an initialized `backend "local"` with `path = "team.tfstate"`. No default `terraform.tfstate` exists. The team replaces the block with a valid S3 backend configuration using `use_lockfile = true`. The destination bucket exists, its state key is empty, and the operator has access to both backends. Terraform must keep managing the same 40 resources from the new backend.

**Which command completes the move?**

- **A.** `terraform init -migrate-state`, confirming the prompt so that Terraform copies the existing state into S3
- **B.** `terraform init -reconfigure`, which switches to the S3 backend and starts clean from the configuration
- **C.** `terraform init -reconfigure`, then `terraform apply -refresh-only` so Terraform rediscovers the 40 resources
- **D.** `terraform init -upgrade`, which upgrades the working directory to the new backend and copies state across

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Which command reads from the previously initialized local path? With `-migrate-state`, Terraform can copy its bindings to the new S3 key after confirmation. Verify the 40 addresses with `terraform state list` and inspect a normal plan for unexpected changes.

#### Distractor Analysis
- **Why B is incorrect**: `-reconfigure` ignores the existing state. The S3 state starts empty, so the next plan proposes creating all 40 resources again.
- **Why C is incorrect**: A refresh only updates objects that are already in state. Terraform never discovers unmanaged resources by scanning the cloud; that would require importing each one.
- **Why D is incorrect**: `-upgrade` upgrades providers and modules within their constraints. It does not migrate state.
</details>

---

### Question 7: Leaving DynamoDB locking behind (Objective 6c)

Every pipeline now runs Terraform 1.12, and the S3 backend still locks with `dynamodb_table = "tf-locks"`, which prints a deprecation warning. Twenty long-lived branches and pipelines pick up backend changes only when they next merge from `main`, which can take weeks. The team wants S3-native locking without any period in which two runs could hold different, non-overlapping locks on the same state.

**Which migration meets the requirement?**

- **A.** Replace `dynamodb_table` with `use_lockfile = true` in one commit, and run `terraform init -migrate-state` to move the lock entries
- **B.** Remove `dynamodb_table` and enable versioning on the bucket, which the S3 backend uses as its lock once no table is set
- **C.** Keep `dynamodb_table`, and add a bucket policy that denies a second `PutObject` on the state key while a run is active
- **D.** Add `use_lockfile = true` beside `dynamodb_table`, and remove the table once every pipeline uses the new configuration

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
What protects you while old and new configurations coexist? The S3 backend lets you set both arguments during a migration, and a run then acquires both locks: the DynamoDB item and the `.tflock` object created with S3 conditional writes. Old-configuration runs still contend on the DynamoDB lock, so every run overlaps with every other. When every branch carries the new configuration, delete `dynamodb_table`. DynamoDB locking has been deprecated since Terraform 1.11.

#### Distractor Analysis
- **Why A is incorrect**: Locks are not state, so there is nothing to migrate. Branches with the old configuration would still lock only DynamoDB while new runs lock only S3, so two runs could write at once.
- **Why B is incorrect**: Bucket versioning keeps old state versions for recovery. It is not a locking mechanism.
- **Why C is incorrect**: S3 bucket policies cannot express "deny while a run is active". Locking is done by the backend, not by IAM.
</details>

---

### Question 8: Sharing outputs without sharing secrets (Objective 6c)

The network configuration stores its state in S3 and outputs `vpc_id` and `private_subnet_ids`. Its state also contains `aws_vpn_connection.corp`, including the tunnels' pre-shared keys. The application pipeline must read the two output values, but its credentials must never be able to read the VPN keys. Neither team uses HCP Terraform.

**Which approach meets the requirement?**

- **A.** Read the outputs with a `terraform_remote_state` data source, because it exposes only root-module outputs to the caller
- **B.** Mark every output that touches the VPN as `sensitive = true`, then read the network outputs with `terraform_remote_state`
- **C.** Have the network configuration write both values to SSM parameters, and read them with `data "aws_ssm_parameter"`
- **D.** Read the outputs with the `tfe_outputs` data source, which returns outputs without granting access to the full state

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
What access does the reader actually need? `terraform_remote_state` shows the configuration only root outputs, but the credentials doing the reading must be able to download the whole state snapshot, VPN keys included. HashiCorp recommends publishing values meant for other configurations to a separate store when possible. Here the network configuration writes `aws_ssm_parameter` resources, and the application role gets `ssm:GetParameter` on those two parameters only.

#### Distractor Analysis
- **Why A is incorrect**: The caller sees only outputs, but the pipeline's credentials can read the full state file, keys included.
- **Why B is incorrect**: `sensitive` redacts display. The keys are still in the state file that the reader must be allowed to download.
- **Why D is incorrect**: `tfe_outputs` reads outputs from HCP Terraform or Terraform Enterprise workspaces. State stored in S3 isn't reachable through it.
</details>

---

### Question 9: Accepting a console change for good (Objective 6d)

An on-call engineer raised `backup_retention_period` on `aws_db_instance.orders` from 7 to 14 days in the AWS console. The configuration still says 7. The team decides that 14 is correct, and Terraform must keep enforcing that value from now on.

**Which action prevents the next normal `terraform apply` from setting the value back to 7?**

- **A.** Run `terraform apply -refresh-only` and approve it, so the state records 14 as the accepted value going forward
- **B.** Change the configuration to `backup_retention_period = 14` and merge it; the next plan then shows no change
- **C.** Run `terraform state rm aws_db_instance.orders` and import the instance again, so state picks up the new settings
- **D.** Add `lifecycle { ignore_changes = [backup_retention_period] }`, so Terraform keeps the value set in the console

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
What does a normal plan compare? The configuration against the refreshed real world. As long as the configuration says 7, every normal plan proposes changing 14 back to 7, whatever the state contains. Changing the configuration to 14 makes the desired value agree with the live database. A subsequent apply persists refreshed state. Refresh-only mode is for reviewing drift and updating state; it does not change what the configuration declares.

#### Distractor Analysis
- **Why A is incorrect**: State is updated to 14, but the configuration still says 7, so the next normal plan reverts the change.
- **Why C is incorrect**: Re-importing records 14 in state, but the configuration still declares 7, so the plan reverts it in exactly the same way.
- **Why D is incorrect**: The plan stops reverting, but Terraform also stops managing the setting altogether, which breaks the requirement that it keep enforcing the value.
</details>

---

### Question 10: Refactoring into a module across 30 workspaces (Objective 6d)

`resource "aws_s3_bucket" "logs"` is applied in 30 workspaces of the same configuration. A refactor moves it into a new local module, `module "logging"`, where the resource is named `aws_s3_bucket.this`. No bucket may be destroyed or recreated in any workspace, the change must be reviewed in a pull request, and nobody may run commands in individual workspaces.

**Which addition makes every workspace adopt the new address?**

- **A.** In the root module, add a `moved` block from `aws_s3_bucket.logs` to `module.logging.aws_s3_bucket.this`
- **B.** In the logging module, add a `moved` block from `aws_s3_bucket.logs` to `aws_s3_bucket.this`
- **C.** Run `terraform state mv aws_s3_bucket.logs module.logging.aws_s3_bucket.this` in each workspace first
- **D.** In the logging module, `lifecycle { create_before_destroy = true }` on the bucket, so replacement has no gap

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Where must a `moved` block live? In a module that can see both addresses. Addresses in a `moved` block are relative to the module that contains it, and the root module can address both its own `aws_s3_bucket.logs` and its child's `module.logging.aws_s3_bucket.this`. Each workspace's next plan reports that the bucket "has moved" instead of planning a replacement, and the block goes through normal code review.

#### Distractor Analysis
- **Why B is incorrect**: Inside the child, `aws_s3_bucket.logs` means `module.logging.aws_s3_bucket.logs`, which no state contains. The move does nothing, so the root bucket is destroyed and a new one is created.
- **Why C is incorrect**: It avoids the replacement, but it needs a manual, unreviewed command in all 30 workspaces, which the requirements forbid.
- **Why D is incorrect**: The bucket is still replaced: a new, empty bucket is created and the old one is destroyed, and a fixed bucket name would collide during creation.
</details>

---

### Question 11: Previewing which bindings an address matches (Objective 6d)

The root calls a module named `tenant` using `for_each` with keys `blue` and `green`. Each instance manages several objects. Before approving a handoff, a reviewer needs to see which bindings a state removal would select for the blue tenant only. The review must leave state and infrastructure untouched. The shell is Bash.

**Which command previews that selection?**

- **A.** `terraform state rm -dry-run 'module.tenant'`
- **B.** `terraform state rm 'module.tenant["blue"]'`
- **C.** `terraform state rm -dry-run 'module.tenant["blue"]'`
- **D.** `terraform plan -destroy -target='module.tenant["blue"]'`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
Which part of the command limits the scope? The quoted address selects the blue module instance and preserves its string key in Bash. The dry run reports the matching bindings without removing them.

#### Distractor Analysis
- **Why A is incorrect**: The unindexed module address matches both tenants.
- **Why B is incorrect**: Without the dry-run flag the command removes the selected bindings immediately.
- **Why D is incorrect**: A destroy plan previews infrastructure deletions and can include dependencies of those operations. It does not preview a state removal.
</details>

---
