# Domain 1: Infrastructure as Code (IaC) with Terraform — Study Guide (004)

> **Official 004 Blueprint Focus:** Objective 1 — Infrastructure as Code (IaC) with Terraform (`1a`, `1b`, `1c`).  
> **Tested Version:** Terraform 1.12

---

## 1. Explain What Infrastructure as Code (IaC) Is (`1a`)

**Infrastructure as Code (IaC)** is the engineering practice of provisioning, configuring, and managing infrastructure (virtual machines, networks, databases, DNS, SaaS resources) through machine-readable, version-controlled definition files rather than manual click-driven web consoles ("ClickOps") or interactive shell scripts.

### 1.1 Declarative vs. Imperative Paradigms

```
Paradigm        Philosophy               Engineer defines           Tool computes           Canonical Examples
──────────────────────────────────────────────────────────────────────────────────────────────────────────────────
Declarative     "What, not How"          Desired target state       Delta & step sequence      Terraform, CloudFormation,
                                                                    via dependency graph       Kubernetes YAML
Imperative      "How, step-by-step"      Exact sequence of API      Executes commands in       Bash + AWS CLI, Python
                                         commands to execute        written procedural order   Boto3 scripts
```

- **Declarative Execution in Terraform:** You declare *what* the final infrastructure should look like (e.g., 3 EC2 instances attached to a VPC). A normal plan refreshes the bindings in state against the remote objects, compares their attributes with your configuration, constructs a **Directed Acyclic Graph (DAG)**, and executes only the necessary Create, Read, Update, or Delete (CRUD) operations.
- **Idempotence:** Because Terraform is declarative and state-aware, an unchanged configuration with stable inputs and matching remote objects normally produces an empty plan:
  ```text
  No changes. Your infrastructure matches the configuration.
  ```
- **Immutable vs. Mutable Infrastructure:** Terraform favours an *immutable* approach. When an argument cannot be updated in place (for example, changing the `ami` of an `aws_instance`), Terraform **replaces** the object (`-/+` in the plan) instead of patching it. Configuration-management tools traditionally *mutate* long-lived servers in place, which is how hand-applied fixes cause drift between "identical" servers.

### 1.2 What Terraform Itself Provides (HashiCorp's "What is Terraform?" page)
| Capability | How Terraform delivers it |
| :--- | :--- |
| **Manage any infrastructure** | Thousands of providers on the Terraform Registry; any platform with an API can be managed |
| **Track your infrastructure** | The state file is the source of truth for what Terraform manages; `plan` compares it with configuration and the real world |
| **Automate changes** | Declarative configuration; Terraform builds a resource graph and creates/changes independent resources in parallel |
| **Standardize configurations** | Reusable **modules** encode approved patterns |
| **Collaborate** | Configuration lives in version control; HCP Terraform adds shared remote state, runs, access control and policy |

---

## 2. Describe the Advantages of IaC Patterns (`1b`)

1. **Consistency & Elimination of "Snowflake" Environments:** Identical HCL modules can provision `dev`, `staging`, and `prod` environments, reducing inconsistency. A later console edit can still introduce drift.
2. **Version Control & Peer Review (GitOps):** Storing `.tf` files in Git enables Pull Request code reviews, commit history auditing (`git blame`), rollback to known-good configurations, and automated CI/CD pipeline execution.
3. **Speed, Reproducibility & Disaster Recovery:** Versioned configurations can be reapplied to rebuild infrastructure during recovery or torn down after testing (`terraform destroy`) to optimize cloud FinOps spend.
4. **Self-Documenting Architecture:** The HCL codebase serves as living, documentation of the desired topology. A normal plan can reveal differences from live infrastructure.
5. **Automated Guardrails & Shift-Left Validation:** Run `terraform validate` to catch syntax and internal consistency errors. HCP Terraform can estimate costs and evaluate policy after planning. Custom conditions that depend on computed attributes may have to wait until apply.

---

## 3. Multi-Cloud, Hybrid Cloud & Service-Agnostic Workflows (`1c`)

Terraform is **cloud-agnostic and service-agnostic**:

```mermaid
flowchart TD
    HCL["Unified HCL2 Workflow<br/>(Write -> Init -> Plan -> Apply)"]
    
    HCL --> Public["Public Clouds<br/>(AWS, Azure, GCP, OCI)"]
    HCL --> Private["On-Prem / Hybrid<br/>(VMware vSphere, OpenStack, Nutanix)"]
    HCL --> SaaS["Platform & SaaS Providers<br/>(Kubernetes, Datadog, Cloudflare, GitHub, Vault)"]
```

### 3.1 Single Workflow Across Heterogeneous Layers
- **Multi-Cloud & Hybrid Cloud:** A single Terraform configuration can provision an on-premises VMware vSphere virtual machine, establish an AWS Transit Gateway VPN connection, and register the DNS record in Cloudflare in a single `terraform apply`.
- **Day 1 Provisioning vs. Day 2 Configuration Management:**
  - **Day 1 (Terraform's Core Strength):** Provisioning foundational cloud and network infrastructure, managed databases, Kubernetes clusters, and IAM policies.
  - **Day 2 (Configuration Management — Ansible, Chef, Puppet):** Managing in-guest OS packages, daemon configs, and software patches inside running VMs.

## 4. Exam-Critical Details

- Each provider authenticates to its own service. A working cloud credential does not authorize a second provider to manage DNS. For an API with no existing provider, a provider author can implement the resource type and its operations.
- After a partial apply, a fresh plan compares the declaration with the objects that already succeeded. With stable inputs and no other changes, it proposes the remaining work.

- If someone deletes a managed object while its resource block remains, a normal plan refreshes the binding and typically proposes creating the missing object. A refresh-only plan reports the external change without proposing to recreate it.
- References order operations across providers too. A DNS record using an instance's assigned address must wait for that value even if the record appears first in the file.
- The workflow transfers between clouds. Each provider defines its own types and arguments, so moving a compute workload to a different cloud requires adapting its resource configuration.
