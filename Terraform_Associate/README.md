# HashiCorp Certified: Terraform Associate (004) Master Curriculum

Welcome to the comprehensive, exam-grade curriculum for the **HashiCorp Certified: Terraform Associate (004)** certification.

This curriculum follows the **Terraform Associate (004)** content list for **Terraform 1.12**. Four areas of emphasis in 004 are listed below.
- **4f:** `depends_on` and `create_before_destroy` lifecycle rules *(Define resource dependencies in configuration)*
- **4g:** custom conditions: `validation`, `precondition`, `postcondition`, `check` *(Validate configuration using custom conditions)*
- **4h:** ephemeral values and write-only arguments *(Understand best practices for managing sensitive data, including secrets management with Vault)*
- **8c:** organizing HCP Terraform workspaces and projects *(Describe how to organize and use workspaces and projects)*

### How to use this track (two-week plan)
1. **Days 1–8: one domain per day.** Read the Study Guide, then take the domain's Quiz 1 without notes. Re-read the explanation for every question you missed *or guessed*.
2. **Days 9–11:** Practice Exams 1–3, one per day. Use the objective beside each missed question in the answer key to find the corresponding study guide section.
3. **Day 12:** Practice Exam 4 (57 questions, 60 minutes, closed book). Aim for 80% or higher.
4. **Days 13–14:** the [Master Cheat Sheet](./Terraform_Associate_004_Master_Cheat_Sheet.md) (section 9 lists the exam traps), then Quizzes 2–4 for the domains where you missed the most questions. Re-take any questions you missed.

For each question, identify the detail that rules out the closest alternative, then check your reasoning against the explanation. On "Select TWO" questions, judge each option as true or false on its own, because eliminating options helps less than it does on single-answer questions.

It also covers the modern workflows the 1.12 documentation uses throughout: `import`/`moved`/`removed` blocks, refresh-only mode, S3-native state locking (`use_lockfile`), variable sets, dynamic provider credentials and run triggers.

## Exam Format (verified December 2026)

| Item | Detail |
| :--- | :--- |
| Exam | HashiCorp Certified: Terraform Associate (004), which replaces the 003 exam |
| Product version tested | Terraform 1.12 (Community Edition and HCP Terraform) |
| Duration | 1 hour, online proctored, English |
| Question types | Multiple choice, multiple answer ("Select TWO"), true/false |
| Price | $70.50 USD plus locally applicable taxes and fees (no free retake) |
| Validity | 2 years |
| Question count & passing score | Not published by HashiCorp. Practice Exam 4 uses 57 questions in 60 minutes as a full-length rehearsal |
| Domain weights | HashiCorp publishes none, so every objective (1a–8d) is fair game |

**Official resources:** [Exam content list (004)](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004) · [Learning path (004)](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-study-004) · [Sample questions (004)](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-questions-004) · [Certification page](https://developer.hashicorp.com/certifications/terraform-associate)

---

## Official 004 Exam Blueprint & Domain Matrix

| Domain | Official 004 Exam Objective | Sub-Objectives | Core 004 Competencies & Deliverables |
| :--- | :--- | :--- | :--- |
| **[Domain 1](./Domain_1_IaC_with_Terraform/Study_Guide.md)** | **1. Infrastructure as Code (IaC) with Terraform** | `1a` – `1c` | What IaC is, Declarative vs. Imperative, Idempotence, Multi-cloud / Hybrid cloud / Service-agnostic workflows, Day 1 vs. Day 2 operations · 4 quizzes of 9 questions |
| **[Domain 2](./Domain_2_Terraform_Fundamentals/Study_Guide.md)** | **2. Terraform Fundamentals** | `2a` – `2d` | Provider plugin architecture (gRPC), `required_providers`, Version constraints (`~>`, `>=`), Dependency Lock File (`.terraform.lock.hcl`), Multi-platform checksums (`terraform providers lock`), Multiple provider instances (`alias`), State fundamentals · 4 quizzes of 11 questions |
| **[Domain 3](./Domain_3_Core_Terraform_Workflow/Study_Guide.md)** | **3. Core Terraform Workflow** | `3a` – `3g` | Core workflow (`Write` $\rightarrow$ `Plan` $\rightarrow$ `Apply`), `terraform init` vs. `terraform get`, `terraform validate`, `terraform plan` (`-out`, `-refresh-only`), `terraform apply` (`-auto-approve`, `-replace`), `terraform destroy`, `terraform fmt` (`-check`, `-recursive`), `terraform console`, `terraform graph`, `terraform show` · 4 quizzes of 21 questions |
| **[Domain 4](./Domain_4_Terraform_Configuration/Study_Guide.md)** | **4. Terraform Configuration** | `4a` – `4h` | `resource` vs. `data` blocks, Cross-resource references, Variables & Precedence, Outputs, Complex types (`list`, `map`, `set`, `object`, `tuple`), High-yield Built-in Functions (`lookup`, `element`, `merge`, `flatten`, `try`, `can`, `templatefile`), `count` vs. `for_each`, `dynamic` blocks, `depends_on` & `lifecycle` (`create_before_destroy`, `prevent_destroy`, `ignore_changes`, `replace_triggered_by`), **Custom Conditions (`validation`, `precondition`, `postcondition`, `check`)**, **Ephemeral Values (`ephemeral` block, `ephemeral = true`) & Write-Only Arguments (`_wo`)**, Optional background on provisioners and `terraform_data` · 4 quizzes of 20 questions |
| **[Domain 5](./Domain_5_Terraform_Modules/Study_Guide.md)** | **5. Terraform Modules** | `5a` – `5d` | Root vs. Child modules, Module sources (Local, Public/Private Registry, Git `?ref=`, S3), Variable scope & encapsulation, Calling child modules & accessing outputs, Module version constraints & registry naming standards · 4 quizzes of 10 questions |
| **[Domain 6](./Domain_6_Terraform_State_Management/Study_Guide.md)** | **6. Terraform State Management** | `6a` – `6d` | Local backend (`terraform.tfstate`), State locking (`use_lockfile = true`, `force-unlock`; DynamoDB locking deprecated), Remote backends (`s3`, `azurerm`, `gcs`), partial backend configuration, `terraform_remote_state` data source, CLI Workspaces (`list`, `show`, `select`, `new`, `delete`), **Managing Drift & Declarative State Refactoring (`-refresh-only`, `moved` blocks, `removed` blocks)** · 4 quizzes of 11 questions |
| **[Domain 7](./Domain_7_Maintain_Infrastructure/Study_Guide.md)** | **7. Maintain Infrastructure with Terraform** | `7a` – `7c` | **Importing existing infrastructure (`import` block with `-generate-config-out` & `terraform import` CLI)**, Inspecting & manipulating state (`terraform state list`, `show`, `mv`, `rm`, `pull`), Verbose logging (`TF_LOG`, `TF_LOG_CORE`, `TF_LOG_PROVIDER`, `TF_LOG_PATH`) · 4 quizzes of 10 questions |
| **[Domain 8](./Domain_8_HCP_Terraform/Study_Guide.md)** | **8. HCP Terraform** | `8a` – `8d` | Creating infrastructure with HCP Terraform (workspaces, runs, remote operations), Collaboration & Governance (**Teams & permissions, Sentinel & OPA policy enforcement, Private Registry, Health Assessments & Drift Detection, Dynamic Provider Credentials, Explorer, Change Requests**), **Organizing Workspaces & Projects (Projects, Variable Sets & precedence, Run Triggers, `tfe_outputs`)**, Integration (`cloud` block, `terraform login`, state migration, execution modes, workspace Terraform version), HCP Terraform vs. Terraform Enterprise · 4 quizzes of 13 questions |
| **[Practice Exams](./Practice_Exams/README.md)** | **Comprehensive Practice Exams Suite** | **Suite** | **4 practice exams (132 questions)**, plus **32 domain quizzes (420 questions, four per domain)**. They test Terraform 1.12 behavior. The quizzes use the real exam's question types and length (256 multiple choice, 84 "Select TWO", 80 true/false), and every answer includes a full distractor analysis |

---

## Quick Navigation & Core References

- **[Terraform Associate (004) Master Cheat Sheet](./Terraform_Associate_004_Master_Cheat_Sheet.md):** Complete 004 CLI Reference, Variable Precedence, Custom Conditions (`precondition`/`postcondition`/`check`), Ephemeral & Write-Only (`_wo`) Secrets, Declarative `moved`/`removed`/`import` blocks, Built-in Functions and HCP Terraform Projects/Workspaces. **Section 9 lists the verified exam traps**, so read it the day before the exam.
- **Domain Quizzes (32 quizzes, 420 questions):** four per domain. Each study guide ends with an **Exam-Critical Details** section for review.
  - Domain 1 (9 questions each): [Quiz 1](./Domain_1_IaC_with_Terraform/Quiz_1.md) · [Quiz 2](./Domain_1_IaC_with_Terraform/Quiz_2.md) · [Quiz 3](./Domain_1_IaC_with_Terraform/Quiz_3.md) · [Quiz 4](./Domain_1_IaC_with_Terraform/Quiz_4.md)
  - Domain 2 (11 questions each): [Quiz 1](./Domain_2_Terraform_Fundamentals/Quiz_1.md) · [Quiz 2](./Domain_2_Terraform_Fundamentals/Quiz_2.md) · [Quiz 3](./Domain_2_Terraform_Fundamentals/Quiz_3.md) · [Quiz 4](./Domain_2_Terraform_Fundamentals/Quiz_4.md)
  - Domain 3 (21 questions each): [Quiz 1](./Domain_3_Core_Terraform_Workflow/Quiz_1.md) · [Quiz 2](./Domain_3_Core_Terraform_Workflow/Quiz_2.md) · [Quiz 3](./Domain_3_Core_Terraform_Workflow/Quiz_3.md) · [Quiz 4](./Domain_3_Core_Terraform_Workflow/Quiz_4.md)
  - Domain 4 (20 questions each): [Quiz 1](./Domain_4_Terraform_Configuration/Quiz_1.md) · [Quiz 2](./Domain_4_Terraform_Configuration/Quiz_2.md) · [Quiz 3](./Domain_4_Terraform_Configuration/Quiz_3.md) · [Quiz 4](./Domain_4_Terraform_Configuration/Quiz_4.md)
  - Domain 5 (10 questions each): [Quiz 1](./Domain_5_Terraform_Modules/Quiz_1.md) · [Quiz 2](./Domain_5_Terraform_Modules/Quiz_2.md) · [Quiz 3](./Domain_5_Terraform_Modules/Quiz_3.md) · [Quiz 4](./Domain_5_Terraform_Modules/Quiz_4.md)
  - Domain 6 (11 questions each): [Quiz 1](./Domain_6_Terraform_State_Management/Quiz_1.md) · [Quiz 2](./Domain_6_Terraform_State_Management/Quiz_2.md) · [Quiz 3](./Domain_6_Terraform_State_Management/Quiz_3.md) · [Quiz 4](./Domain_6_Terraform_State_Management/Quiz_4.md)
  - Domain 7 (10 questions each): [Quiz 1](./Domain_7_Maintain_Infrastructure/Quiz_1.md) · [Quiz 2](./Domain_7_Maintain_Infrastructure/Quiz_2.md) · [Quiz 3](./Domain_7_Maintain_Infrastructure/Quiz_3.md) · [Quiz 4](./Domain_7_Maintain_Infrastructure/Quiz_4.md)
  - Domain 8 (13 questions each): [Quiz 1](./Domain_8_HCP_Terraform/Quiz_1.md) · [Quiz 2](./Domain_8_HCP_Terraform/Quiz_2.md) · [Quiz 3](./Domain_8_HCP_Terraform/Quiz_3.md) · [Quiz 4](./Domain_8_HCP_Terraform/Quiz_4.md)
- **[Practice Exams Suite](./Practice_Exams/README.md):**
  - [Practice Exam 1: IaC, Fundamentals, Core Workflow & Configuration (25 Questions, Objectives 1–4)](./Practice_Exams/Practice_Exam_1.md)
  - [Practice Exam 2: Modules, State Management & Maintaining Infrastructure (25 Questions, Objectives 5–7)](./Practice_Exams/Practice_Exam_2.md)
  - [Practice Exam 3: HCP Terraform & Cross-Domain Synthesis (25 Questions, Objective 8 + review)](./Practice_Exams/Practice_Exam_3.md)
  - [Practice Exam 4: Full-Length Final Simulation (57 Questions, 60 Minutes, All Objectives)](./Practice_Exams/Practice_Exam_4_Full_Length_Simulation.md), with its [separate answer key](./Practice_Exams/Practice_Exam_4_Answer_Key.md)
