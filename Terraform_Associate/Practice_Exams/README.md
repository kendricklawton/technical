# HashiCorp Certified: Terraform Associate (004) — Practice Exams Suite

Scenario-based practice exams for the **HashiCorp Certified: Terraform Associate (004)** certification, which tests **Terraform 1.12**. Every question has a complete Socratic explanation and an analysis of why each wrong option fails. Every answer was checked against the official documentation or a real Terraform CLI run.

---

## What the Real Exam Looks Like

| Item | Detail |
| :--- | :--- |
| Duration | 1 hour, online proctored, English |
| Question types | Multiple choice, multiple answer ("Select TWO"), true/false |
| Question count | Not published by HashiCorp |
| Passing score | Not published by HashiCorp |
| Domain weights | Not published, so every objective (1a–8d) is fair game |
| Product version | Terraform 1.12 (Community Edition and HCP Terraform) |

Use the scenarios to practice choosing between plausible actions under a specific constraint. After scoring, explain why the closest alternative fails.

---

## Practice Exam Catalog

| # | Exam | Questions | Time | Objectives | Answers |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [IaC, Fundamentals, Core Workflow & Configuration](./Practice_Exam_1.md) | 25 | 30 min | 1a–4h | At the end of the file |
| 2 | [Modules, State Management & Maintaining Infrastructure](./Practice_Exam_2.md) | 25 | 30 min | 5a–7c | At the end of the file |
| 3 | [HCP Terraform & Cross-Domain Synthesis](./Practice_Exam_3.md) | 25 | 30 min | 8a–8d, plus a 10-question review of 2a, 3d, 4e–4h, 6d and 7a | At the end of the file |
| 4 | [Full-Length Final Simulation](./Practice_Exam_4_Full_Length_Simulation.md) | 57 | 60 min | All 37 objectives | [Separate answer key](./Practice_Exam_4_Answer_Key.md) |

The four exams contain 132 questions. The 32 domain quizzes, four per domain, contain another 420. Each quiz has 9, 11, 21, 20, 10, 11, 10, or 13 questions in Domains 1–8 respectively.

**What each exam emphasizes:**
- **Practice Exam 1:**
  - State as the source of truth
  - Provider constraints and the lock file
  - Init, validate, plan and apply behavior
  - Saved plans
  - Data source timing
  - References and complex types
  - `create_before_destroy` collisions
  - Custom conditions
  - Sensitive values vs. ephemeral values and write-only arguments
- **Practice Exam 2:**
  - Module sources and registry addressing
  - Module scope and provider passing
  - `count`/`for_each` modules
  - `get -update`
  - Local backend workspaces and locking
  - `force-unlock`
  - Non-interactive migration (`-force-copy`)
  - Backend credentials and remote state outputs
  - Refresh-only, `moved`, `removed` and `state rm`
  - Import IDs, the CLI vs. `import` blocks, `for_each` imports
  - State inspection and logging
- **Practice Exam 3:**
  - VCS-driven and CLI-driven runs
  - `.terraformignore`
  - Policy override rules, policy set scope and run task stages
  - Sentinel vs. OPA
  - Sensitive workspace variables
  - Projects, `cloud` block tags and projects, `TF_CLOUD_*` variables, `TF_TOKEN_*` credentials and the `tfe` provider
  - Synthesis questions on constraints, exit codes, `for` grouping, `for_each` references, destroy order, `check` blocks, ephemeral values, drift and import blocks
- **Practice Exam 4:** every objective from 1a to 8d, spread across the eight domains. It ends with a per-domain score table that points you to the study guide to re-read.

---

## Scoring Rubric

- A **"Select TWO"** question counts as correct only if **both** choices are right.
- **Target 80% or higher on every exam:** 20 / 25 on Practice Exams 1–3, and 46 / 57 on Practice Exam 4. HashiCorp doesn't publish its passing score, so aim high.
- **Guessed answers count as misses** when you review. Read the explanation for every question you weren't sure of, even if you got it right.
- **Two or more misses in one domain:** re-read that domain's Study Guide, especially its *Exam-Critical Details* section, and take one of its quizzes that you have not taken yet before the next exam.

| Score on Practice Exam 4 | What to do next |
| :--- | :--- |
| 52–57 (≥ 90%) | Ready. Review section 9 of the [Master Cheat Sheet](../Terraform_Associate_004_Master_Cheat_Sheet.md) and book the exam |
| 46–51 (≥ 80%, < 90%) | Nearly ready. Re-study the domains where you lost the most points, then retake your weakest practice exam |
| Below 46 (< 80%) | Not yet. Work through the weak domains' study guides and quizzes, then retake Practice Exams 1–3 before attempting 4 again |

---

## 004 Objectives Matrix

| Objective | Official 004 Exam Domain | Sub-Objectives |
| :--- | :--- | :--- |
| **1** | **Infrastructure as Code (IaC) with Terraform** | `1a` Explain what IaC is · `1b` Describe the advantages of IaC patterns · `1c` Explain how Terraform manages multi-cloud, hybrid cloud, and service-agnostic workflows |
| **2** | **Terraform Fundamentals** | `2a` Install and version Terraform providers · `2b` Describe how Terraform uses providers · `2c` Write Terraform configuration using multiple providers · `2d` Explain how Terraform uses and manages state |
| **3** | **Core Terraform Workflow** | `3a` Describe the Terraform workflow · `3b` Initialize a Terraform working directory · `3c` Validate a Terraform configuration · `3d` Generate and review an execution plan · `3e` Apply changes · `3f` Destroy Terraform-managed infrastructure · `3g` Apply formatting and style adjustments |
| **4** | **Terraform Configuration** | `4a` Use and differentiate resource and data blocks · `4b` Refer to resource attributes and create cross-resource references · `4c` Use variables and outputs · `4d` Understand and use complex types · `4e` Write dynamic configuration using expressions and functions · **`4f` Define resource dependencies in configuration** · **`4g` Validate configuration using custom conditions** · **`4h` Understand best practices for managing sensitive data, including secrets management with Vault** |
| **5** | **Terraform Modules** | `5a` Explain how Terraform sources modules · `5b` Describe variable scope within modules · `5c` Use modules in configuration · `5d` Manage module versions |
| **6** | **Terraform State Management** | `6a` Describe the local backend · `6b` Describe state locking · `6c` Configure remote state using the backend block · `6d` Manage resource drift and Terraform state |
| **7** | **Maintain Infrastructure with Terraform** | `7a` Import existing infrastructure · `7b` Use the CLI to inspect state · `7c` Describe when and how to use verbose logging |
| **8** | **HCP Terraform** | `8a` Use HCP Terraform to create infrastructure · `8b` Describe collaboration and governance features · **`8c` Describe how to organize and use workspaces and projects** · `8d` Configure and use HCP Terraform integration |

Objectives in **bold** highlight areas of emphasis in 004. The track uses short labels for navigation. [HashiCorp’s exam content list](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004) gives the full wording.
