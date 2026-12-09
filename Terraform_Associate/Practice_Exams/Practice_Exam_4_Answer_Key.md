# Terraform Associate (004) — Practice Exam 4: Answer Key & Detailed Explanations

Answer key for the [Practice Exam 4 full-length simulation](./Practice_Exam_4_Full_Length_Simulation.md). Finish the timed attempt before reading on.

**Passing target:** 46 / 57 (at least 80%). A "Select TWO" question counts as correct only if both choices are right.

---

## Answer Key

| Q | Answer | Obj | | Q | Answer | Obj | | Q | Answer | Obj |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | B | 1a | | 20 | A | 3g | | 39 | D | 5d |
| 2 | C | 1b | | 21 | B | 4a | | 40 | B, C | 6a |
| 3 | A | 1b | | 22 | C | 4b | | 41 | B (False) | 6b |
| 4 | D | 1c | | 23 | A | 4b | | 42 | C, E | 6c |
| 5 | B | 2a | | 24 | C | 4c | | 43 | B (False) | 6c |
| 6 | A | 2a | | 25 | D | 4c | | 44 | A, D | 6d |
| 7 | C | 2b | | 26 | D | 4d | | 45 | B | 6d |
| 8 | D | 2b | | 27 | B | 4e | | 46 | B, E | 7a |
| 9 | B | 2c | | 28 | A | 4e | | 47 | A | 7a |
| 10 | B, E | 2c | | 29 | A | 4f | | 48 | D | 7b |
| 11 | A | 2d | | 30 | C | 4f | | 49 | A | 7c |
| 12 | D | 3a | | 31 | C | 4g | | 50 | C | 8a |
| 13 | A (True) | 3b | | 32 | B | 4g | | 51 | B (False) | 8a |
| 14 | A, D | 3b | | 33 | D | 4h | | 52 | C | 8b |
| 15 | C | 3c | | 34 | A | 4h | | 53 | B | 8b |
| 16 | B | 3d | | 35 | B | 5a | | 54 | D | 8b |
| 17 | A (True) | 3d | | 36 | A (True) | 5a | | 55 | A | 8c |
| 18 | B | 3e | | 37 | D | 5b | | 56 | D | 8c |
| 19 | D | 3f | | 38 | C | 5c | | 57 | C | 8d |

## Score by Domain

Count your misses in each row. If you missed more than one question in a domain, re-read that domain's study guide and retake its quiz before your next full simulation.

| Domain | Questions | Count | Review |
|---|---|---|---|
| 1. Infrastructure as Code | 1–4 | 4 | [Study Guide](../Domain_1_IaC_with_Terraform/Study_Guide.md) |
| 2. Terraform Fundamentals | 5–11 | 7 | [Study Guide](../Domain_2_Terraform_Fundamentals/Study_Guide.md) |
| 3. Core Terraform Workflow | 12–20 | 9 | [Study Guide](../Domain_3_Core_Terraform_Workflow/Study_Guide.md) |
| 4. Terraform Configuration | 21–34 | 14 | [Study Guide](../Domain_4_Terraform_Configuration/Study_Guide.md) |
| 5. Terraform Modules | 35–39 | 5 | [Study Guide](../Domain_5_Terraform_Modules/Study_Guide.md) |
| 6. Terraform State Management | 40–45 | 6 | [Study Guide](../Domain_6_Terraform_State_Management/Study_Guide.md) |
| 7. Maintain Infrastructure | 46–49 | 4 | [Study Guide](../Domain_7_Maintain_Infrastructure/Study_Guide.md) |
| 8. HCP Terraform | 50–57 | 8 | [Study Guide](../Domain_8_HCP_Terraform/Study_Guide.md) |

---

## Detailed Explanations

### Question 1 — Answer: B

**Why B is correct:** What does a declarative tool repeat on every run? Nothing but the comparison. The configuration describes an end state (two workers), and the state file maps `aws_instance.worker[0]` and `[1]` to real instance IDs. Each run compares the desired state with what exists, so a second run finds nothing to do. The script is imperative: it says "launch two more", so it repeats the action every time.

**Why the others are wrong:**
- **A.** Terraform never touches objects it doesn't manage. It tracks its objects through state, not tags.
- **C.** Terraform doesn't replay anything. Each run reads the current state and the real objects.
- **D.** EC2 happily launches identical instances, which is exactly how the script accumulated 14 of them.

---

### Question 2 — Answer: C

**Why C is correct:** What does code give you in a disaster? Repeatability. The configuration has already been reviewed and used, and the region is an input, so applying it with `region = "us-west-2"` builds the same environment again, without relying on anyone's memory or console clicks.

**Why the others are wrong:**
- **A.** Terraform manages infrastructure, not the data inside it. Data recovery needs its own design, such as backups or cross-region replication.
- **B.** State records object IDs and attributes. It contains no backups or snapshots to restore.
- **D.** `import` attaches existing objects to a configuration. It never copies or creates anything.

---

### Question 3 — Answer: A

**Why A is correct:** How do you make the secure way the easy way? Encode the standard once in a module whose defaults are already secure, publish versions of it, and let teams call it with a few inputs such as the bucket name. Improvements are released as new versions that teams adopt deliberately.

**Why the others are wrong:**
- **B.** Copies drift apart, and a fix in one copy never reaches the others.
- **C.** Documentation isn't enforcement. Every team still has to get every setting right by hand.
- **D.** Console clicks are the manual process that infrastructure as code replaces, and importing afterwards enforces nothing.

---

### Question 4 — Answer: D

**Why D is correct:** Which component translates Terraform resource operations into service API calls? A provider implements the subscription type and can read its remote state during refresh.

**Why the others are wrong:**
- **A.** A module can compose resource types supplied by providers. Publishing it does not implement a new type.
- **B.** An alias creates another configuration of the same provider, with the same supported types.
- **C.** An object type describes data and has no API lifecycle.

---

### Question 5 — Answer: B

**Why B is correct:** What does the lock file do on a fresh clone? It makes provider selection reproducible. Terraform installs the recorded 5.31.0 (and verifies its checksums) as long as it still satisfies the constraint. To move to 5.40.0, run `terraform init -upgrade` and commit the updated lock file.

**Why the others are wrong:**
- **A.** That is what `init -upgrade` does, or a plain `init` when there is no lock file.
- **C.** A constraint defines a range. When Terraform does have to choose, it picks the newest version that fits, not the oldest.
- **D.** `init` never prompts for provider versions.

---

### Question 6 — Answer: A

**Why A is correct:** Which block states what a module needs? The `required_providers` block in the `terraform` block: `aws = { source = "hashicorp/aws", version = "~> 4.0" }`. Provider blocks are for configuration such as the region and credentials. Constraints inside them are a deprecated leftover from Terraform 0.13 and earlier.

**Why the others are wrong:**
- **B.** Terraform writes the lock file to record what it selected. It isn't where you declare constraints.
- **C.** `required_version` constrains the Terraform CLI version, and it belongs in the `terraform` block.
- **D.** A calling module’s version argument constrains a registry module release. It does not constrain the AWS provider.

---

### Question 7 — Answer: C

**Why C is correct:** Where does a provider's source come from if you don't declare it? Terraform takes the prefix of the resource type (`cloudflare`) as the provider's local name, and without a `required_providers` entry it assumes the `hashicorp` namespace. No `hashicorp/cloudflare` provider exists, so the error message itself asks: "Did you intend to use cloudflare/cloudflare? If so, you must specify that source address in each module which requires that provider." The fix is `cloudflare = { source = "cloudflare/cloudflare" }` in each module that uses it.

**Why the others are wrong:**
- **A.** The provider is in the public registry, under `cloudflare/cloudflare`.
- **B.** Provider credentials are used to perform provider operations. Repeating them cannot correct the provider source used for installation.
- **D.** `init` installs any provider whose source address is correct. `-upgrade` only changes which version is selected.

---

### Question 8 — Answer: D

**Why D is correct:** How do you find out which module declared which constraint? `terraform providers` prints the requirement tree: the root module and each child module, with their provider constraints. The conflicting constraints are easy to spot there. The failed `init` even suggests this command.

**Why the others are wrong:**
- **A.** `terraform version` shows the CLI version and the selected provider versions, not each module's constraints.
- **B.** `terraform providers lock` adds checksums to the lock file. It doesn't explain constraints.
- **C.** `terraform state list` lists resource instances in the state.

---

### Question 9 — Answer: B

**Why B is correct:** How does a module say "give me an extra provider configuration"? With `configuration_aliases` in its `required_providers` entry. The caller then passes both configurations, for example `providers = { aws = aws, aws.replica = aws.usw2 }`, and the module's replica resources use `provider = aws.replica`.

**Why the others are wrong:**
- **A.** With provider blocks of its own, the module configures providers itself instead of receiving them. That legacy pattern also prevents callers from using `count`, `for_each` and `depends_on` on the module.
- **C.** Variables can't hold provider configurations.
- **D.** Only default (unaliased) configurations are passed to child modules implicitly.

---

### Question 10 — Answers: B, E

**Why B and E are correct:** Which meta-argument chooses a provider configuration? For a resource, the singular `provider = aws.west`. For a module call, the `providers` map, which makes `aws.west` the module's default `aws` configuration.

**Why the others are wrong:**
- **A.** The unaliased provider reference selects the root default.
- **C.** The right-hand aws reference maps the root default into the child.
- **D.** An unconfigured child inherits the default AWS provider automatically. It does not inherit west as its default.

---

### Question 11 — Answer: A

**Why A is correct:** How does Terraform know which state snapshot is newer? Every state has a `serial`, which increases with each write, and a `lineage`, which is assigned when that state is first created. `state push` refuses a lower serial (an older snapshot that would erase recent changes) and a different lineage (an unrelated state). `-force` skips these checks, so use it only when you are deliberately rolling back, and prefer your backend's versioning to restore state.

**Why the others are wrong:**
- **B.** `state push` doesn't compare the state with the configuration.
- **C.** A state written by a newer Terraform version causes a different, version-specific error.
- **D.** Lock contention produces `Error acquiring the state lock`.

---

### Question 12 — Answer: D

**Why D is correct:** Where does a review fit in write → plan → apply? Between plan and apply. The change is written on a branch, the pull request shows the plan so reviewers see its exact effect, and the apply happens only after approval and merge.

**Why the others are wrong:**
- **A.** Applying first skips the review, and Git trails the real infrastructure.
- **B.** Planning after the merge means the reviewers never saw the change's effect.
- **C.** Auto-approving every push applies unreviewed changes from any branch.

---

### Question 13 — Answer: A (True)

**Why A is correct:** Which command executes resource changes? Apply does. During initialization, Terraform installs providers and modules and configures the backend. HashiCorp documents it as always safe to run multiple times. It never plans or applies, so no infrastructure changes. (Migrating state to a new backend copies state data, but even that doesn't change infrastructure.)

**Why the others are wrong:**
- **B.** Backend initialization can copy state during a requested migration. That does not apply a resource change.

---

### Question 14 — Answers: A, D

**Why A and D are correct:** What does `init` prepare? Everything a plan needs locally: providers (honoring the lock file), modules from registries and Git, and the backend connection.

**Why the others are wrong:**
- **B.** Refreshing happens during `plan` and `apply`, not `init`.
- **C.** `init` doesn't call provider APIs, so it can't verify provider credentials.
- **E.** The backend's storage must already exist. Terraform never creates the bucket that holds its own state.

---

### Question 15 — Answer: C

**Why C is correct:** What can `validate` check without calling any API? Syntax and internal consistency: references to undeclared variables and resources, argument names, and argument types against the provider schemas. A reference to an undeclared variable fails before anything reaches the cloud.

**Why the others are wrong:**
- **A.** Only the AWS API knows whether the AMI exists, so this fails at plan or apply.
- **B.** Permissions are checked by AWS when the API calls happen.
- **D.** Global name conflicts are found only when the create call runs during apply.

---

### Question 16 — Answer: B

**Why B is correct:** What does `# forces replacement` point at? The argument whose change can't be made in place. The AWS provider's schema marks `ami` on `aws_instance` as requiring replacement, so the plan shows `-/+` (destroy, then create). The tag change alone would have been an in-place update (`~`).

**Why the others are wrong:**
- **A.** The number of changed arguments doesn't matter. One replace-only argument is enough to force replacement.
- **C.** Tags are updated in place.
- **D.** That reverses cause and effect: the `id` changes because the instance is being replaced.

---

### Question 17 — Answer: A (True)

**Why A is correct:** Does planning commit a refreshed state snapshot? A normal plan uses the refreshed values to calculate proposed changes. A saved plan can contain them. Applying the plan commits the resulting state to the backend.

**Why the others are wrong:**
- **B.** Reading a remote object while planning does not commit the refreshed snapshot to the backend.

---

### Question 18 — Answer: B

**Why B is correct:** Can the job read the required approval from an empty input stream? No. In automatic-plan mode the default is to require approval, so the command exits without applying the change.

**Why the others are wrong:**
- **A.** Supplying input variables satisfies configuration requirements, not plan approval.
- **C.** Automatic-plan mode can run with input disabled. It is the missing approval that prevents execution.
- **D.** With standard input at end-of-file, no approval can arrive and the job exits.

---

### Question 19 — Answer: D

**Why D is correct:** How do you permanently destroy one resource? Remove it from the desired state. The next plan shows one destroy, and after the apply the configuration and the state agree, so nothing brings the instance back.

**Why the others are wrong:**
- **A.** It destroys the instance once, but the block is still there, so the next apply recreates it. `-target` is also meant for exceptional situations only.
- **B.** `state rm` makes Terraform forget the instance, which keeps running unmanaged, and the remaining block creates a new one on the next apply.
- **C.** Destroying everything to remove one resource causes an outage.

---

### Question 20 — Answer: A

**Why A is correct:** What does `fmt` change? Only layout, to the canonical style: two-space indentation, and the `=` signs of consecutive one-line arguments aligned. The result is `ami           = var.ami_id`, with the other two arguments lined up under it.

**Why the others are wrong:**
- **B.** `fmt` never reorders arguments.
- **C.** Terraform has no rule about argument order, and `fmt` doesn't move lines.
- **D.** Indentation isn't significant in HCL. `fmt` fails only when the file has a real syntax error.

---

### Question 21 — Answer: B

**Why B is correct:** Which namespace and attribute identify the lookup result? The data prefix selects the data source. Its id attribute is the VPC identifier required by the subnet.

**Why the others are wrong:**
- **A.** This selects the ID of the managed VPC.
- **C.** The CIDR describes the looked-up network’s address range.
- **D.** This is the address range of the managed VPC.

---

### Question 22 — Answer: C

**Why C is correct:** What is `aws_instance.web` when the resource uses `count`? A list of instances. You select an instance first and read its attribute second. Inside `aws_eip.web`, `count.index` is the Elastic IP's own index, so `aws_instance.web[count.index].id` pairs each address with the instance at the same position.

**Why the others are wrong:**
- **A.** `.id` can't be read from the whole list. You must index the list first.
- **B.** The splat returns a list of all three IDs, but `instance` needs a single string.
- **D.** `count.index` is a value available inside a counted block, not an attribute of another resource.

---

### Question 23 — Answer: A

**Why A is correct:** Can a resource read its own attributes in its arguments? No. Terraform needs the arguments before it can create the object, so the plan fails with `Self-referential block: Configuration for aws_instance.web may not refer to itself`. (`terraform validate` doesn't catch this, but `plan` does.) `self` is available only in provisioners, `connection` blocks and postconditions. To tag an instance with its own ID, use a separate tagging resource, such as `aws_ec2_tag`.

**Why the others are wrong:**
- **B.** Terraform never fills in values over several applies. The reference is rejected.
- **C.** `(known after apply)` describes references to *other* objects whose values are pending, not references to the resource itself.
- **D.** `Cycle` errors involve two or more different objects. A self-reference has its own error.

---

### Question 24 — Answer: C

**Why C is correct:** Which artifact does the output command read? It reads the current state. Applying the output change records premium for subsequent queries.

**Why the others are wrong:**
- **A.** The command does not evaluate edited source files.
- **B.** It does not search for or consult a saved plan.
- **D.** An unapplied plan does not prevent reading the existing state.

---

### Question 25 — Answer: D

**Why D is correct:** Does passing `null` mean "use the default"? Only if the variable says so. Variables are nullable by default: an explicit `null` sets the variable to `null`, and the default applies only when the argument is omitted. With `nullable = false`, Terraform uses the default when the caller passes `null`, so `var.port` becomes 8080.

**Why the others are wrong:**
- **A.** That describes `nullable = false`, not the default behavior.
- **B.** A null number remains null. Converting it to a number does not turn it into zero or select the declared default.
- **C.** `null` is valid for every type. (`coalesce(var.custom_port, 8080)` at the caller would also work, but no error occurs.)

---

### Question 26 — Answer: D

**Why D is correct:** What does the second argument of `optional()` do? It supplies a non-null default for both omission and explicit null. At conversion, Terraform substitutes 50 for the caller’s null.

**Why the others are wrong:**
- **A.** That is `optional(number)` without a default, which leaves `null`.
- **B.** A null for this optional attribute is accepted and replaced by its declared default.
- **C.** Terraform has no zero values.

---

### Question 27 — Answer: B

**Why B is correct:** How do you read a map key that might be missing? `lookup(map, key, default)` returns the default when the key isn't present. HashiCorp's sample questions include this map-lookup pattern.

**Why the others are wrong:**
- **A.** Indexing with a missing key fails with `Invalid index`.
- **C.** `element()` takes a list and a numeric index, not a map and a key.
- **D.** Terraform evaluates arguments before calling the function, so the failing index stops it before `coalesce` runs. (`try(var.amis[var.region], "ami-0d123456789abcdef")` would work.)

---

### Question 28 — Answer: A

**Why A is correct:** How do you create a resource conditionally? Set `count` to `1` or `0` with a conditional expression. When the condition is false, the resource has no instances. Refer to it elsewhere with `[0]` or `one(aws_cloudwatch_dashboard.ops[*].id)`.

**Why the others are wrong:**
- **B.** The values are reversed. This creates the dashboard only outside production.
- **C.** `for_each` requires a map or a set of strings, not a boolean.
- **D.** The set contains one environment name in every environment, so it always creates one instance.

---

### Question 29 — Answer: A

**Why A is correct:** What does a reference already do? It creates an implicit dependency. Because the subnet reads `aws_vpc.main.id`, Terraform already orders the VPC first, and the explicit `depends_on` adds nothing. Use `depends_on` only for hidden dependencies that no expression captures. On data sources, unneeded `depends_on` can even postpone reads until apply.

**Why the others are wrong:**
- **B.** `depends_on` means "after", never "before".
- **C.** Two dependencies in the same direction don't form a cycle.
- **D.** Replacing a resource when another changes is the job of `replace_triggered_by`.

---

### Question 30 — Answer: C

**Why C is correct:** Why is there a cycle? Each group needs the other's ID before it can be created, so neither can go first. Separate rule resources, such as `aws_vpc_security_group_ingress_rule`, depend on *both* groups, while the groups no longer depend on each other: Terraform creates both groups, then the rules.

**Why the others are wrong:**
- **A.** `depends_on` only adds dependencies, and mutual `depends_on` is itself a cycle.
- **B.** The cycle exists in the configuration. Targeting one group still includes its dependency on the other, so planning still fails.
- **D.** Parallelism changes how many independent operations run at once, not the graph's edges.

---

### Question 31 — Answer: C

**Why C is correct:** Which condition guards an object before Terraform creates it? A `precondition` in that object's `lifecycle` block. It can reference the data source, it is checked during planning when the value is known, and a failure is an error reported against `aws_instance.app` with your `error_message`.

**Why the others are wrong:**
- **A.** `check` assertions only produce warnings, so the plan would continue.
- **B.** `self` isn't available in preconditions (`Invalid "self" reference`). A *postcondition* on the data source could use `self`, but its error would be reported against the data source, not the instance.
- **D.** An output precondition reports a failure against the output. The requirement attaches the failure to the instance.

---

### Question 32 — Answer: B

**Why B is correct:** What does `regex()` return? The matching substring, a string, when it matches, and an error when it doesn't. A string isn't a boolean, so even valid input fails with `Invalid variable validation result`. `can()` turns "evaluates without an error" into `true` or `false`, so valid values pass and invalid values fail with the custom message. (`startswith(var.ami_id, "ami-")`, available since Terraform 1.5, is another way.)

**Why the others are wrong:**
- **A.** Valid values pass, but for invalid ones `regex` fails (`Error in function call`) before the comparison, so the custom message never appears.
- **C.** With a single argument, `try` returns the string or re-raises the error, so it has both problems.
- **D.** `contains()` takes a list and a value. Passing a string as the first argument is an error.

---

### Question 33 — Answer: D

**Why D is correct:** Why does Terraform stop? A root module output that derives from a sensitive value must declare `sensitive = true`, which confirms that exporting it is deliberate. The CLI then shows `<sensitive>`. Remember that the value is still stored in plaintext in state, and that `terraform output -raw` or `-json` prints it.

**Why the others are wrong:**
- **A.** `nonsensitive()` removes the redaction, the opposite of the requirement.
- **B.** Root module outputs can't be ephemeral (`Ephemeral outputs are not allowed in context of a root module`).
- **C.** Removing the variable's marking exposes the password everywhere it is displayed.

---

### Question 34 — Answer: A

**Why A is correct:** How can a run authenticate to Vault without a stored secret? With workload identity. For every run, HCP Terraform issues a signed identity token. Vault's JWT auth method trusts HCP Terraform and maps the token to the role named in `TFC_VAULT_RUN_ROLE`. HCP Terraform then gives the run a short-lived Vault token. `TFC_VAULT_PROVIDER_AUTH = true` turns the feature on, and `TFC_VAULT_ADDR` sets the Vault address.

**Why the others are wrong:**
- **B.** `VAULT_TOKEN` is a stored, long-lived token. Marking it sensitive only hides it.
- **C.** It is the same stored token, delivered through a variable instead.
- **D.** An AppRole `secret_id` is a long-lived credential, and committing it to Git spreads it further.

---

### Question 35 — Answer: B

**Why B is correct:** Which module contains the source argument? A relative local source is resolved from the calling module’s directory. Here that caller is modules/service.

**Why the others are wrong:**
- **A.** The root working directory is not the caller of metrics.
- **C.** Terraform does not resolve this path from the VCS root.
- **D.** Local path resolution does not start in the provider installation directory.

---

### Question 36 — Answer: A (True)

**Why A is correct:** Where does a local module live after `init`? Where it already was. `init` records the module's directory in `.terraform/modules/modules.json` and reads it in place, so edits to a local module take effect without running `init` again (adding a new `module` block still needs `init`). Registry and Git modules, by contrast, are downloaded into `.terraform/modules`.

**Why the others are wrong:**
- **B.** A relative path module is read in place. Its source files are not copied into a separately installed package.

---

### Question 37 — Answer: D

**Why D is correct:** What does a module expose to its caller? Only its outputs, as `module.<NAME>.<OUTPUT>`. Its resources are private to it. Adding `output "vpc_id"` to the module makes `module.network.vpc_id` available in the root module.

**Why the others are wrong:**
- **A.** The root module can't reach into a module's resources. This fails with `Unsupported attribute`.
- **B.** Modules don't have state files of their own. All modules share the root module's state.
- **C.** Variables pass data *into* a module, not out of it.

---

### Question 38 — Answer: C

**Why C is correct:** What may appear in a `module` block? Meta-arguments (`source`, `version`, `count`, `for_each`, `providers`, `depends_on`) plus one argument for each variable the module declares. `region` matches no declared variable, so `validate` fails with `Unsupported argument: An argument named "region" is not expected here.`

**Why the others are wrong:**
- **A.** Terraform never silently ignores an argument.
- **B.** Provider settings aren't passed through module arguments; providers are passed with the `providers` map.
- **D.** It's an error, not a warning.

---

### Question 39 — Answer: D

**Why D is correct:** How far can `~>` move? Only the right-most component you write may increase. `~> 2.3.0` therefore means `>= 2.3.0, < 2.4.0`: every 2.3.x patch release, and never 2.4.0. Module constraints use the same syntax as provider constraints.

**Why the others are wrong:**
- **A.** `~> 2.3` means `>= 2.3.0, < 3.0.0`, which allows 2.4.0.
- **B.** A bare `2.3` means exactly 2.3.0, so no patch release is ever picked up.
- **C.** `>= 2.3.0` has no upper bound, so it allows 2.4.0 and even 3.x.

---

### Question 40 — Answers: B, C

**Why B and C are correct:** What does "local" limit? Sharing and coordination. The state is a file on one disk, so teammates can use it only if it is copied or committed (committing state is a security risk, because state holds secrets). The local backend does lock, through operating-system file locks, but those locks only coordinate processes on that machine.

**Why the others are wrong:**
- **A.** The local backend locks state with system APIs.
- **D.** It supports workspaces (`terraform.tfstate.d/<name>/`).
- **E.** The local backend can keep a backup of the prior state on its own disk.

---

### Question 41 — Answer: B (False)

**Why B is correct:** What does `-lock=false` turn off? The only thing that stops two runs from writing the state at the same time. With it, the backend no longer serializes writes, so concurrent runs can overwrite each other's results or leave a state that doesn't match reality. HashiCorp warns against disabling locking.

**Why the others are wrong:**
- **A.** Lock support alone cannot protect a run that has explicitly disabled Terraform’s acquisition of that lock.

---

### Question 42 — Answers: C, E

**Why C and E are correct:** Which controls protect a state snapshot that contains secrets? Protect the storage and restrict who can read it. `encrypt = true` turns on server-side encryption of the state object (`kms_key_id` selects a customer-managed key), and tight IAM policies on the bucket and key limit who can read it. Bucket versioning adds recovery on top.

**Why the others are wrong:**
- **A.** `sensitive` hides values in CLI output only. They remain in state.
- **B.** `use_lockfile` turns on S3-native locking. It has nothing to do with encryption.
- **D.** Versioning supports recovery. It does not restrict who can read the current state object.

---

### Question 43 — Answer: B (False)

**Why B is correct:** Can the root module configure a backend alongside its cloud integration? No. Terraform rejects the combination with `Conflicting 'cloud' and 'backend' configuration blocks are present`. A module declares either a `cloud` block or a `backend` block. For an extra copy of the state, export it with `terraform state pull` or download state versions from HCP Terraform.

**Why the others are wrong:**
- **A.** The cloud integration and a backend block are mutually exclusive in the root module.

---

### Question 44 — Answers: A, D

**Why A and D are correct:** How do you rename without replacing? Change the address in state. A `moved` block does it declaratively: the plan shows the move, and the apply records it. `terraform state mv` does it immediately and imperatively. Either way, the next plan shows no destroy or create.

**Why the others are wrong:**
- **B.** `-replace` forces destroy-and-create, the opposite of the goal.
- **C.** A refresh-only apply doesn't change addresses, so the next plan still destroys `web` and creates `app`.
- **E.** `create_before_destroy` still replaces the instance. It only changes the order of the steps.

---

### Question 45 — Answer: B

**Why B is correct:** How do you replace an object whose configuration hasn't changed? `terraform apply -replace="aws_instance.web"` (or `plan -replace`, available since 0.15.2) includes the replacement in the plan, so it is reviewed before anything changes, and the state is untouched until the apply.

**Why the others are wrong:**
- **A.** `taint` is deprecated, and it writes to the state immediately, before anyone reviews a plan (which also affects anyone else's runs).
- **C.** `state rm` makes Terraform forget the instance, so the apply creates a second one while the corrupted one keeps running unmanaged.
- **D.** A refresh-only apply updates state from reality. It never proposes a replacement.

---

### Question 46 — Answers: B, E

**Why B and E are correct:** What do import blocks add? Planning. The plan shows `N to import` before any state changes, many objects can be imported in one reviewed run, and that run can be a normal VCS-driven run in HCP Terraform, without anyone needing direct access to the state.

**Why the others are wrong:**
- **A.** Both approaches need a `resource` block. Import blocks can generate one with `-generate-config-out`, but that is an option you must request.
- **C.** Configuration generation is a one-time plan option that writes a *new* file. It never edits `main.tf` and doesn't repeat on later runs.
- **D.** Both approaches need the provider to read the object from the cloud.

---

### Question 47 — Answer: A

**Why A is correct:** Why does Terraform refuse? It never overwrites or appends to an existing file with `-generate-config-out`; the error is `Target generated file already exists`. Generated configuration is a starting point: review it, move it into your permanent files, delete `generated.tf` (or choose a new file name), and run the plan again.

**Why the others are wrong:**
- **B.** Saving a plan does not change the requirement for a new generated configuration file.
- **C.** `init` doesn't touch generated configuration files.
- **D.** A single plan can generate configuration for many `import` blocks.

---

### Question 48 — Answer: D

**Why D is correct:** How does show select its input? Passing a state file explicitly renders that snapshot. Omitting the path selects the working directory’s current state.

**Why the others are wrong:**
- **A.** The output command reads root outputs from the current state.
- **B.** Pull downloads the current state from the configured backend.
- **C.** Omitting the path selects current state, which has already changed.

---

### Question 49 — Answer: A

**Why A is correct:** Which stream do logs use? Standard error. `>` redirects standard output only, so the debug lines appeared in the terminal. Use `2> debug.log`, or set `TF_LOG_PATH` to write the logs to a file.

**Why the others are wrong:**
- **B.** There is no default log file. Without `TF_LOG_PATH`, nothing is written to disk.
- **C.** `TF_LOG` alone enables logging, to standard error.
- **D.** The global DEBUG setting enables core and provider logging. A provider-specific setting is optional.

---

### Question 50 — Answer: C

**Why C is correct:** What removes the confirmation step? The workspace's Auto-apply setting. With it, a successful plan, and passing policy checks, flows straight into the apply. In a VCS-driven workspace, a merge to the tracked branch therefore plans and applies.

**Why the others are wrong:**
- **A.** Auto-apply for run triggers applies to runs queued by a successful upstream apply. This run comes from a VCS merge.
- **B.** Run triggers queue runs in a workspace after *another* workspace applies. They don't remove confirmation.
- **D.** Speculative plans can never be applied.

---

### Question 51 — Answer: B (False)

**Why B is correct:** How does HCP Terraform schedule standard applies in one workspace? It queues them. The later standard run plans against the state left by the earlier one. Plan-only runs can bypass this queue.

**Why the others are wrong:**
- **A.** Resource-level independence does not let two standard applies concurrently modify a workspace’s state.

---

### Question 52 — Answer: C

**Why C is correct:** Which role grants applies and variable edits without administration? Write: it can plan and apply runs, read and write variables and state, and lock the workspace. Changing settings, managing team access and deleting the workspace are Admin-only.

**Why the others are wrong:**
- **A.** Read can view runs, variables and state, but can't queue plans.
- **B.** Plan can queue plans, but it can't apply runs or edit variables.
- **D.** Admin can also change settings and team access and delete the workspace, which is more than allowed.

---

### Question 53 — Answer: B

**Why B is correct:** How strict is a mandatory OPA policy? OPA has two levels. Advisory only warns. Mandatory stops the run, but a user with the Manage Policy Overrides permission can override the failure and let the run continue.

**Why the others are wrong:**
- **A.** Ordinary apply approval does not override a failed mandatory policy.
- **C.** That describes a Sentinel hard-mandatory policy in a policy set that doesn't allow overrides.
- **D.** Queueing plans does not grant the Manage Policy Overrides permission.

---

### Question 54 — Answer: D

**Why D is correct:** What can see a cost estimate before the apply? Policies. Cost estimation runs after the plan, and Sentinel policy checks run after cost estimation, so a policy can read the estimate. Sentinel's `tfrun` import exposes `prior_monthly_cost`, `proposed_monthly_cost` and `delta_monthly_cost`. Compare the cost delta as a decimal with 500. A hard-mandatory policy check in a set with overrides disabled prevents approval of an over-budget apply.

**Why the others are wrong:**
- **A.** At the pre-plan stage no plan exists yet, so there is no cost estimate.
- **B.** Health assessments run outside of runs and report drift and check results. They can't stop a run.
- **C.** `check` blocks can't see cost estimates, and they only produce warnings.

---

### Question 55 — Answer: A

**Why A is correct:** Which of these two sources has higher precedence? A workspace variable outranks an ordinary variable set, regardless of the set’s owner. The workspace variable outranks the project-scoped set, so the run uses `m6i.large`.

**Why the others are wrong:**
- **B.** That reverses the order. Only a *priority* variable set would win.
- **C.** Overlapping definitions are resolved by precedence, not rejected.
- **D.** Precedence never depends on when a value was saved. Sets at equal priority, ownership tier, and scope are ordered by name.

---

### Question 56 — Answer: D

**Why D is correct:** How do environments map to HCP Terraform workspaces? One workspace per environment. Each VCS workspace can track its own branch and has its own variables, state and permissions, while all three use the same repository. Promoting a change to production means merging it into `release`.

**Why the others are wrong:**
- **A.** An HCP Terraform workspace has exactly one state, so there are no CLI workspaces inside it.
- **B.** Separate organizations split billing, teams and administration, which makes sharing harder and is unnecessary here.
- **C.** `-target` isn't a promotion mechanism, and production would still follow `main`.

---

### Question 57 — Answer: C

**Why C is correct:** Which host does each command talk to? `terraform login` obtains a token for the host you name, and it defaults to `app.terraform.io`. The `cloud` block's `hostname` argument (or the `TF_CLOUD_HOSTNAME` environment variable) points the configuration at Terraform Enterprise. Both must name `tfe.acme.internal`.

**Why the others are wrong:**
- **A.** Without a hostname, `terraform login` targets `app.terraform.io`.
- **B.** `init` rejects `-backend-config` for `cloud` block configurations, because it "is only for state backends".
- **D.** `TF_CLOUD_ORGANIZATION` sets the organization name. The hostname variable is `TF_CLOUD_HOSTNAME`.
