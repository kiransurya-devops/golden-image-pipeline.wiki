<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Golden Image IaC Pipeline — Project Wiki</h1>
<blockquote>
<p><strong>Production AMI build pipeline using Jenkins HA + Packer + Ansible</strong>
Built at AU Technology Consulting | 2022–Present</p>
</blockquote>
<hr>
<h2>Quick Navigation</h2>

Page | Description
-- | --
Home | Project overview, architecture, results
Architecture Deep Dive | Full system design and component breakdown
Jenkins HA Setup | Blue-Green Jenkins controller configuration
Packer Build Process | AMI build template walkthrough
Ansible Hardening | CIS Level 1 hardening role documentation
DevSecOps Pipeline | Security scanning and gate configuration
Terraform Modules | Infrastructure-as-code for build infrastructure
Runbook | Day-to-day operations and incident response
FAQ | Common questions and troubleshooting


<hr>
<h2>Repository Structure</h2>
<pre><code>golden-image-pipeline/
├── Jenkinsfile                     # Main pipeline definition
├── packer/
│   ├── golden-image.pkr.hcl        # Primary Packer build template
│   └── scripts/
│       └── validate.sh             # Post-build validation script
├── ansible/
│   ├── site.yml                    # Master playbook
│   ├── roles/
│   │   ├── base-hardening/         # CIS Level 1 controls
│   │   ├── java-runtime/           # JDK installation &amp; config
│   │   └── monitoring-agent/       # CloudWatch agent setup
│   └── group_vars/
│       └── all.yml                 # Global variables
├── terraform/
│   └── modules/
│       ├── ec2-ami-validation/     # Test instance provisioning
│       ├── security-group/         # Build SG rules
│       └── iam-roles/              # Packer IAM permissions
├── jenkins/
│   ├── jcasc/
│   │   └── jenkins.yaml            # Full controller config as code
│   └── shared-libs/
│       └── vars/                   # Reusable pipeline functions
├── tests/
│   └── inspec/                     # CIS compliance test profiles
├── docs/
│   ├── architecture.md
│   └── runbook.md
└── .github/
    └── workflows/
        └── ci.yml                  # GitHub Actions validation
</code></pre>
<hr>
<h2>Getting Started</h2>
<p>See the <a href="https://claude.ai/chat/Architecture-Deep-Dive">Architecture Deep Dive</a> page for full setup instructions.</p>
<p><strong>Quick validation (no AWS needed):</strong></p>
<pre><code class="language-bash">git clone https://github.com/kiransurya-devops/golden-image-pipeline.git
cd golden-image-pipeline
packer validate packer/golden-image.pkr.hcl
ansible-lint ansible/site.yml
terraform -chdir=terraform/ validate
</code></pre>
<hr>
<h2>Author</h2>
<p><strong>Kiran S</strong> — Senior DevOps Engineer</p>
<ul>
<li>LinkedIn: <a href="https://linkedin.com/in/kiransurya-devops">linkedin.com/in/kiransurya-devops</a></li>
<li>GitHub: <a href="https://github.com/kiransurya-devops">github.com/kiransurya-devops</a></li>
<li>Email: suryakiran029@gmail.com</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Golden Image IaC Pipeline — Project Wiki

> **Production AMI build pipeline using Jenkins HA + Packer + Ansible**
> Built at AU Technology Consulting | 2022–Present

---

## Quick Navigation

| Page | Description |
|------|-------------|
| [[Home](https://claude.ai/chat/Home)](Home) | Project overview, architecture, results |
| [[Architecture Deep Dive](https://claude.ai/chat/Architecture-Deep-Dive)](Architecture-Deep-Dive) | Full system design and component breakdown |
| [[Jenkins HA Setup](https://claude.ai/chat/Jenkins-HA-Blue-Green-Setup)](Jenkins-HA-Blue-Green-Setup) | Blue-Green Jenkins controller configuration |
| [[Packer Build Process](https://claude.ai/chat/Packer-Build-Process)](Packer-Build-Process) | AMI build template walkthrough |
| [[Ansible Hardening](https://claude.ai/chat/Ansible-Hardening-Playbooks)](Ansible-Hardening-Playbooks) | CIS Level 1 hardening role documentation |
| [[DevSecOps Pipeline](https://claude.ai/chat/DevSecOps-Pipeline-Gates)](DevSecOps-Pipeline-Gates) | Security scanning and gate configuration |
| [[Terraform Modules](https://claude.ai/chat/Terraform-Infrastructure)](Terraform-Infrastructure) | Infrastructure-as-code for build infrastructure |
| [[Runbook](https://claude.ai/chat/Runbook-Operations)](Runbook-Operations) | Day-to-day operations and incident response |
| [[FAQ](https://claude.ai/chat/FAQ)](FAQ) | Common questions and troubleshooting |

---

## Project Overview

This project delivers a fully automated, security-hardened AMI (Amazon Machine Image)
build pipeline that replaced a manual, error-prone process taking 3 days with a
fully automated pipeline completing in under 4 hours.

### The Problem We Solved

Before this pipeline existed, the organisation faced three critical problems:

**Problem 1 — Speed:** AMI provisioning required 3 days of manual effort involving
SSH-ing into base instances, manually running commands, and taking snapshots. Every
environment needed separate manual work, causing inconsistencies.

**Problem 2 — Drift:** Without a standardised build process, AMIs across 12 services
had diverged configurations. The same application behaved differently across Dev,
Staging, and Production because underlying OS configurations differed.

**Problem 3 — Risk:** Jenkins upgrades were high-risk events with no rollback strategy.
A failed upgrade during peak development hours caused multi-hour outages, blocking
120+ daily builds.

### The Solution

A fully automated IaC pipeline using Jenkins HA (Blue-Green), HashiCorp Packer,
and Ansible with CIS Level 1 hardening, DevSecOps security gates, and immutable
artifact tagging.

---

## Key Results

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| AMI provisioning time | 3 days | 4 hours | **94% reduction** |
| Configuration drift incidents | Frequent | Near zero | **40% reduction** |
| Post-upgrade Jenkins incidents | Frequent | Rare | **40% reduction** |
| Jenkins disaster recovery time | Hours | < 30 minutes | **Sub-30-min RTO** |
| Release cadence | Ad-hoc | Bi-weekly | **Standardised** |
| Manual AMI cycles | Regular | Eliminated | **100% automated** |

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     Trigger Sources                              │
│   Git Push  │  Scheduled Cron  │  Manual Trigger                │
└──────────────────────┬──────────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────────┐
│                Jenkins HA Platform (Blue-Green)                  │
│                                                                  │
│   ┌─────────────────┐          ┌─────────────────┐             │
│   │  Blue Controller│◄── ALB ──►│ Green Controller│             │
│   │   (ACTIVE)      │          │   (STANDBY)     │             │
│   └────────┬────────┘          └─────────────────┘             │
│            │ Shared EFS (Jenkins Home)                          │
└────────────┼────────────────────────────────────────────────────┘
             │
┌────────────▼────────────────────────────────────────────────────┐
│                    CI/CD Pipeline Stages                         │
│                                                                  │
│  Stage 1        Stage 2         Stage 3        Stage 4          │
│  Validate   →   Security    →   Build AMI  →   Test AMI         │
│  (Packer/       Scan            (Packer +       (InSpec +        │
│   Ansible/      (Trivy +         Ansible)        CIS Check)      │
│   Terraform)    Gitleaks)                                        │
│                                                                  │
│  Stage 5                                                         │
│  Tag & Promote AMI → golden=true → Share to accounts            │
└─────────────────────────────────────────────────────────────────┘
             │
┌────────────▼────────────────────────────────────────────────────┐
│                 AWS Golden AMI Registry                          │
│   Tags: golden=true | status=approved | environment=production  │
│   Shared to: Dev Account | Staging Account | Prod Account       │
└─────────────────────────────────────────────────────────────────┘
```

---

## Technology Stack

| Component | Technology | Version | Purpose |
|-----------|------------|---------|---------|
| CI/CD Orchestration | Jenkins HA | 2.440+ | Pipeline execution, Blue-Green HA |
| Config as Code | JCasC | Latest | Jenkins controller reproducibility |
| AMI Build | HashiCorp Packer | 1.10+ | Immutable AMI creation |
| Configuration Management | Ansible | 2.15+ | CIS hardening, runtime installation |
| Infrastructure | Terraform | 1.6+ | Build infrastructure provisioning |
| Container Scanning | Trivy | Latest | Base AMI and filesystem security scan |
| Code Quality | SonarQube | 9.x | SAST quality gates |
| Dependency Scanning | OWASP DC | Latest | Third-party vulnerability scan |
| Compliance Testing | Chef InSpec | 5.x | CIS benchmark validation |
| Secret Detection | Gitleaks | 8.x | Pre-commit secret scanning |
| Notifications | Slack | — | Build status and alerts |

---

## Repository Structure

```
golden-image-pipeline/
├── Jenkinsfile                     # Main pipeline definition
├── packer/
│   ├── golden-image.pkr.hcl        # Primary Packer build template
│   └── scripts/
│       └── validate.sh             # Post-build validation script
├── ansible/
│   ├── site.yml                    # Master playbook
│   ├── roles/
│   │   ├── base-hardening/         # CIS Level 1 controls
│   │   ├── java-runtime/           # JDK installation & config
│   │   └── monitoring-agent/       # CloudWatch agent setup
│   └── group_vars/
│       └── all.yml                 # Global variables
├── terraform/
│   └── modules/
│       ├── ec2-ami-validation/     # Test instance provisioning
│       ├── security-group/         # Build SG rules
│       └── iam-roles/              # Packer IAM permissions
├── jenkins/
│   ├── jcasc/
│   │   └── jenkins.yaml            # Full controller config as code
│   └── shared-libs/
│       └── vars/                   # Reusable pipeline functions
├── tests/
│   └── inspec/                     # CIS compliance test profiles
├── docs/
│   ├── architecture.md
│   └── runbook.md
└── .github/
    └── workflows/
        └── ci.yml                  # GitHub Actions validation
```

---

## Getting Started

See the [[Architecture Deep Dive](https://claude.ai/chat/Architecture-Deep-Dive)](Architecture-Deep-Dive) page for full setup instructions.

**Quick validation (no AWS needed):**
```bash
git clone https://github.com/kiransurya-devops/golden-image-pipeline.git
cd golden-image-pipeline
packer validate packer/golden-image.pkr.hcl
ansible-lint ansible/site.yml
terraform -chdir=terraform/ validate
```

---

## Author

**Kiran S** — Senior DevOps Engineer
- LinkedIn: [[linkedin.com/in/kiransurya-devops](https://linkedin.com/in/kiransurya-devops)](https://linkedin.com/in/kiransurya-devops)
- GitHub: [[github.com/kiransurya-devops](https://github.com/kiransurya-devops)](https://github.com/kiransurya-devops)
- Email: suryakiran029@gmail.com
