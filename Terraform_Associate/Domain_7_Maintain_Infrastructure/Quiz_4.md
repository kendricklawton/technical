# Domain 7 — Quiz 4: Maintain Infrastructure with Terraform

**Exam:** HashiCorp Certified: Terraform Associate (004)
**Domain weight:** n/a (HashiCorp publishes no domain weights)
**Format:** 10 exam-style questions (6 multiple choice · 2 multiple answer · 2 true/false) · about 1 minute each · answers hidden · full distractor analysis

---

### Question 1 (Objective 7a)

An `import` block's `id` has a typo, so no object with that ID exists.

**What happens when you run `terraform plan`?**

- **A.** Terraform creates a new object that uses that ID
- **B.** The plan fails with `Cannot import non-existent remote object`
- **C.** Terraform imports an empty placeholder and fills it in during apply
- **D.** Terraform shows a warning and skips that import

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B**

#### Explanation
Can Terraform import something that does not exist? No. Importing attaches an existing object to an address, so when the provider finds nothing with that ID, the plan fails. Check the ID, and check that the provider is configured for the region and account where the object lives.

#### Distractor Analysis
- **Why A is incorrect**: Importing never creates objects.
- **Why C is incorrect**: Terraform has no placeholder imports.
- **Why D is incorrect**: A failed import is an error, not a warning.
</details>

---

### Question 2 (Objective 7b)

`random_password.db` is in state. Both `terraform state show random_password.db` and `terraform show` print `result = (sensitive value)`.

**Which command prints the generated password in plain text?**

- **A.** `terraform state show -no-color random_password.db`
- **B.** `terraform show -no-color`
- **C.** `terraform state list random_password.db`
- **D.** `terraform show -json`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
Why does the JSON output differ? It is meant for programs, so it contains every attribute value, sensitive ones included, and lists which attributes are sensitive in a separate `sensitive_values` field. The human-readable commands redact those values. Treat `terraform show -json` output, like the state itself, as secret.

#### Distractor Analysis
- **Why A is incorrect**: `-no-color` only removes color codes. `state show` still prints `(sensitive value)`.
- **Why B is incorrect**: `-no-color` does not change redaction, so `terraform show` still hides the value.
- **Why C is incorrect**: `state list` prints only addresses, never attribute values.
</details>

---

### Question 3 (Objective 7c)

An apply failed in a CI job that sets no logging variables. The team wants the detailed log of that failed run.

**Where can they find it?**

- **A.** In `terraform.log`, which Terraform writes to the working directory after every failure
- **B.** In `.terraform/logs`, where Terraform keeps the logs of recent runs
- **C.** Nowhere, because no log level was set; rerun the job with `TF_LOG` set
- **D.** In the state file, which records the log of the run that last wrote it

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C**

#### Explanation
When does Terraform produce detailed logs? Only when a log level is set, for example `TF_LOG=DEBUG`, and they go to stderr unless `TF_LOG_PATH` names a file. Nothing was recorded for the failed run, so the team must reproduce the failure with logging enabled, and ideally write the log to a file that the job keeps as an artifact.

#### Distractor Analysis
- **Why A is incorrect**: Terraform never writes a log file on its own. A file is written only when logging is enabled and `TF_LOG_PATH` is set.
- **Why B is incorrect**: `.terraform` holds providers, modules and backend data, not logs.
- **Why D is incorrect**: State records resources and outputs. It never contains logs.
</details>

---

### Question 4 (Objective 7a)

After `terraform plan -generate-config-out=generated.tf`, the plan fails with `Conflicting configuration arguments` in the generated `aws_instance` block.

**What should you do next?**

- **A.** Edit `generated.tf` to remove one of the conflicting arguments, then plan again
- **B.** Delete `generated.tf` and run the same command again so that Terraform regenerates it
- **C.** Run `terraform apply`, because errors in generated configuration are ignored
- **D.** Add `lifecycle { ignore_changes = all }` to the generated block

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Why can generated configuration be invalid? Terraform fills in every argument that the provider reports, and some providers report pairs of arguments that cannot be set together. Terraform still writes the file, so you fix it by hand. Generated configuration is a starting point: review and edit it until the plan shows only the import.

#### Distractor Analysis
- **Why B is incorrect**: Generating again writes the same arguments, so the same error comes back.
- **Why C is incorrect**: A plan that has errors cannot be applied.
- **Why D is incorrect**: `ignore_changes` does not make invalid arguments valid.
</details>

---

### Question 5 (Objective 7b)

The root module calls `module "app"`, and `app` calls `module "db"`, which declares `aws_db_instance.main`.

**Which address does `terraform state list` print for the database?**

- **A.** `module.db.aws_db_instance.main`
- **B.** `module.app.db.aws_db_instance.main`
- **C.** `module.root.module.app.module.db.aws_db_instance.main`
- **D.** `module.app.module.db.aws_db_instance.main`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: D**

#### Explanation
How are nested module addresses built? One `module.<name>` step for each level of nesting, starting at the root, followed by the resource's type and name. The database is declared two levels down, so its address is `module.app.module.db.aws_db_instance.main`, and commands such as `terraform state show` need that full address.

#### Distractor Analysis
- **Why A is incorrect**: That address would mean that the root module calls `db` directly. The `app` step is missing.
- **Why B is incorrect**: Every nesting level needs the `module.` keyword, so `db` must be written `module.db`.
- **Why C is incorrect**: The root module has no step of its own. Addresses start with the first child module, `module.app`.
</details>

---

### Question 6 (Objective 7b)

An engineer wants to see the current value of `aws_instance.web.private_ip` in state and try a few expressions that use it, such as `cidrhost("${aws_instance.web.private_ip}/24", 1)`.

**Which command should they use?**

- **A.** `terraform console`
- **B.** `terraform state show aws_instance.web.private_ip`
- **C.** `terraform show aws_instance.web`
- **D.** `terraform output aws_instance.web.private_ip`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A**

#### Explanation
Which command evaluates expressions against state? `terraform console`. It loads the configuration and the current state, so `aws_instance.web.private_ip` returns the recorded value, and any function can be applied to it. The console only reads state and never changes infrastructure.

#### Distractor Analysis
- **Why B is incorrect**: `state show` needs the address of one resource instance, not of an attribute, and fails with `Error parsing instance address`.
- **Why C is incorrect**: `terraform show` takes the path of a state or plan file, not a resource address, so it fails to read `aws_instance.web` as a file.
- **Why D is incorrect**: `terraform output` prints only declared root outputs, not arbitrary resource attributes.
</details>

---

### Question 7 (Objective 7a)

**True or False:** The `id` argument of an `import` block must be a literal string; it cannot reference a variable.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B (False)**

#### Explanation
What can `id` contain? Since Terraform 1.6, any expression whose value is known during planning, such as a variable, a local value or `each.value` in an `import` block that uses `for_each`. That lets one configuration import objects whose IDs differ between environments.

#### Distractor Analysis
- **Why A (True) is incorrect**: Only Terraform 1.5 required a literal string. Later versions accept expressions.
</details>

---

### Question 8 (Objective 7b)

**True or False:** For a resource that uses `count`, `terraform state show` needs an address with an index, such as `aws_instance.web[0]`.

- **A.** True
- **B.** False

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A (True)**

#### Explanation
How many instances does `state show` display? Exactly one. Without an index, Terraform reports that the address must reference one specific instance. Use `terraform state list` to see which instances exist.

#### Distractor Analysis
- **Why B (False) is incorrect**: `state show` never prints several instances at once.
</details>

---

### Question 9 (Objective 7c)

**Which TWO settings make Terraform write provider plugin logs at the `TRACE` level? (Select TWO)**

- **A.** `TF_LOG=TRACE`
- **B.** `TF_LOG_CORE=TRACE`
- **C.** `TF_LOG_PROVIDER=TRACE`
- **D.** `TF_LOG_PATH=trace.log` on its own
- **E.** `TF_LOG=ERROR`

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: A, C**

#### Explanation
Which variables reach the providers? `TF_LOG` sets one level for Terraform Core and the providers together, and `TF_LOG_PROVIDER` sets it for the providers alone.

#### Distractor Analysis
- **Why B is incorrect**: `TF_LOG_CORE` covers Terraform Core only.
- **Why D is incorrect**: `TF_LOG_PATH` chooses where logs go. It enables nothing on its own.
- **Why E is incorrect**: `ERROR` is the least verbose level, not `TRACE`.
</details>

---

### Question 10 (Objective 7c)

**Which TWO statements about `TF_LOG` and `TF_LOG_PATH` are true? (Select TWO)**

- **A.** `TF_LOG=ERROR` writes both errors and warnings
- **B.** An unrecognized value, such as `TF_LOG=yes`, still turns logging on, at the `TRACE` level
- **C.** Logging is turned on for one command at a time with a `-log-level` flag
- **D.** When `TF_LOG_PATH` is not set, the logs are written to `terraform.log` in the working directory
- **E.** `TF_LOG_PATH` appends to an existing file instead of replacing it

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answers: B, E**

#### Explanation
What does Terraform do with each variable? It matches `TF_LOG` against the level names, and a value it does not recognize falls back to `TRACE` with the warning `Invalid log level: "YES". Defaulting to level: TRACE`. `TF_LOG_PATH` names a file that every run appends to, so the logs of several runs pile up in the same file until you remove it.

#### Distractor Analysis
- **Why A is incorrect**: `ERROR` is the least detailed level and writes only errors. Warnings need `WARN` or a more detailed level.
- **Why C is incorrect**: Terraform has no `-log-level` flag. The command fails with `Failed to parse command-line flags`, because logging is controlled by environment variables.
- **Why D is incorrect**: Without `TF_LOG_PATH`, the logs go to standard error (stderr). Terraform does not pick a log file name on its own.
</details>

---
