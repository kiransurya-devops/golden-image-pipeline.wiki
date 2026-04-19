<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Architecture Deep Dive — Golden Image Pipeline</h1>
<h2>Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/68d8d684-ec0f-4e7b-88c2-4a1a5bccf85a#jenkins-ha-architecture">Jenkins HA Architecture</a></li>
<li><a href="https://claude.ai/chat/68d8d684-ec0f-4e7b-88c2-4a1a5bccf85a#blue-green-upgrade-strategy">Blue-Green Upgrade Strategy</a></li>
<li><a href="https://claude.ai/chat/68d8d684-ec0f-4e7b-88c2-4a1a5bccf85a#packer-build-architecture">Packer Build Architecture</a></li>
<li><a href="https://claude.ai/chat/68d8d684-ec0f-4e7b-88c2-4a1a5bccf85a#ansible-hardening-architecture">Ansible Hardening Architecture</a></li>
<li><a href="https://claude.ai/chat/68d8d684-ec0f-4e7b-88c2-4a1a5bccf85a#security-gate-architecture">Security Gate Architecture</a></li>
<li><a href="https://claude.ai/chat/68d8d684-ec0f-4e7b-88c2-4a1a5bccf85a#ami-tagging-and-promotion">AMI Tagging and Promotion</a></li>
</ul>
<hr>
<h2>Jenkins HA Architecture</h2>
<h3>Why Blue-Green for Jenkins?</h3>
<p>Traditional Jenkins upgrades are high-risk. A failed plugin update or
incompatible configuration can take down the entire CI platform,
blocking all 120+ daily builds.</p>
<p>The Blue-Green strategy eliminates this risk by maintaining two
identical Jenkins controller instances at all times.</p>
<h3>Controller Configuration</h3>
<p>Both controllers are configured identically using Jenkins Configuration
as Code (JCasC). The <code>jenkins.yaml</code> file in Git defines:</p>
<ul>
<li>Security realm (LDAP/OIDC integration)</li>
<li>Authorization strategy (Role-based access)</li>
<li>Agent configurations (Kubernetes dynamic agents)</li>
<li>Credentials (referenced from HashiCorp Vault, not stored in JCasC)</li>
<li>Shared library registrations</li>
<li>Plugin versions (pinned, not floating)</li>
</ul>
<pre><code>┌──────────────────────────────────────────────┐
│                  Git Repository               │
│                  jenkins.yaml                 │
│             (JCasC Configuration)             │
└──────────┬───────────────────────────────────┘
           │ Identical config applied to both
           ▼
┌──────────────────┐      ┌──────────────────┐
│  Blue Controller │      │ Green Controller  │
│   Port 8080      │      │   Port 8080      │
│   ACTIVE         │      │   STANDBY        │
└────────┬─────────┘      └────────┬─────────┘
         │                         │
         └──────────┬──────────────┘
                    │
         ┌──────────▼──────────┐
         │   Shared EFS        │
         │   /var/jenkins_home │
         │   (Jobs, builds,    │
         │    workspace cache) │
         └─────────────────────┘
</code></pre>
<h3>Shared Storage Design</h3>
<p>Both controllers mount the same EFS volume for Jenkins home. This means:</p>
<ul>
<li>Job configurations persist across controller switches</li>
<li>Build history is available regardless of which controller is active</li>
<li>No manual data migration during upgrades</li>
</ul>
<p><strong>EFS Configuration:</strong></p>
<ul>
<li>Multi-AZ mount targets for HA</li>
<li>Encrypted at rest (KMS)</li>
<li>Throughput mode: Provisioned (prevents performance degradation during heavy builds)</li>
</ul>
<hr>
<h2>Blue-Green Upgrade Strategy</h2>
<h3>Upgrade Sequence</h3>
<pre><code>Step 1: Prepare Green (Standby)
────────────────────────────────
ALB → Blue (100% traffic)
Install new Jenkins version on Green
Apply new jenkins.yaml from Git
Start Green controller

Step 2: Smoke Test Green
────────────────────────────────
Automated test suite runs against Green:
  ✓ API health: GET /api/json → 200 OK
  ✓ Agent connectivity: All K8s agents connect
  ✓ Plugin compatibility: All plugins load without error
  ✓ Credential accessibility: Vault integration responds
  ✓ Build trigger: Sample job executes successfully

Step 3: Switch or Rollback
────────────────────────────────
IF all tests pass:
  ALB → Green (100% traffic)
  Blue becomes new Standby
  
IF any test fails:
  Green is stopped and reverted
  Blue continues serving all traffic
  Alert sent to DevOps team
  Incident created for investigation

Step 4: Post-Switch Validation
────────────────────────────────
Monitor Green for 30 minutes:
  - Error rate in logs
  - Build success rate
  - Agent connection stability
</code></pre>
<h3>Smoke Test Details</h3>
<p>The automated smoke test suite covers four critical categories:</p>
<p><strong>Category 1 — API Health</strong></p>
<pre><code class="language-bash">curl -sf http://green-jenkins:8080/api/json   -u "$JENKINS_USER:$API_TOKEN" | jq '.mode'
# Expected: "NORMAL"
</code></pre>
<p><strong>Category 2 — Agent Connectivity</strong></p>
<pre><code class="language-bash"># Verify all configured agents are online
curl -sf http://green-jenkins:8080/computer/api/json   -u "$JENKINS_USER:$API_TOKEN"   | jq '.computer[] | select(.offline==true) | .displayName'
# Expected: empty (no offline agents)
</code></pre>
<p><strong>Category 3 — Plugin Compatibility</strong></p>
<pre><code class="language-bash">curl -sf http://green-jenkins:8080/pluginManager/api/json?depth=1   -u "$JENKINS_USER:$API_TOKEN"   | jq '.plugins[] | select(.hasUpdate==true) | .shortName'
# Reviewed for known breaking changes
</code></pre>
<p><strong>Category 4 — Credential Resolution</strong></p>
<pre><code class="language-bash"># Trigger a test job that resolves Vault credentials
curl -X POST http://green-jenkins:8080/job/credential-test/build   -u "$JENKINS_USER:$API_TOKEN"
</code></pre>
<hr>
<h2>Packer Build Architecture</h2>
<h3>How Packer Creates the Golden AMI</h3>
<pre><code>1. Packer reads golden-image.pkr.hcl
           │
           ▼
2. AWS API: Launch temporary EC2 instance
   - Source AMI: Hardened Amazon Linux 2023
   - Instance type: t3.medium (build only)
   - IAM profile: packer-build-role (no long-lived keys)
   - IMDSv2: Required (prevents SSRF attacks)
   - EBS: Encrypted (gp3, 30GB)
           │
           ▼
3. Wait for cloud-init completion
           │
           ▼
4. SSH connection established (ephemeral key)
           │
           ▼
5. Ansible provisioner runs:
   - base-hardening role (CIS Level 1)
   - java-runtime role (JDK 17)
   - monitoring-agent role (CloudWatch agent)
           │
           ▼
6. Validation script runs:
   - Service health checks
   - Security compliance spot-checks
   - Package inventory recorded
           │
           ▼
7. AMI snapshot taken
   SSH key destroyed
   Temporary EC2 terminated
           │
           ▼
8. AMI tagged:
   golden=true
   status=approved
   build_number=&lt;jenkins_build&gt;
   git_commit=&lt;sha&gt;
   created_date=&lt;date&gt;
           │
           ▼
9. AMI shared to target AWS accounts
10. Manifest written to S3 (artifact tracking)
</code></pre>
<h3>Security Hardening Applied During Build</h3>

Control | Implementation | CIS Reference
-- | -- | --
No root SSH | PermitRootLogin no | CIS 5.2.10
SSH key only | PasswordAuthentication no | CIS 5.2.11
Max auth tries | MaxAuthTries 3 | CIS 5.2.7
IP forwarding disabled | net.ipv4.ip_forward=0 | CIS 3.1.1
SYN cookies enabled | net.ipv4.tcp_syncookies=1 | CIS 3.2.8
ASLR enabled | kernel.randomize_va_space=2 | CIS 1.6.1
Password complexity | minlen=14, dcredit=-1 | CIS 5.4.1
Unused filesystems | Disabled via modprobe | CIS 1.1.x
Auditd enabled | Installed and started | CIS 4.1
SSH idle timeout | ClientAliveInterval 300 | CIS 5.2.16


<hr>
<h2>Security Gate Architecture</h2>
<p>Every pipeline run passes through four mandatory security gates:</p>
<pre><code>Gate 1: Secret Detection (Pre-Build)
  Tool: Gitleaks
  Scans: All files in repository
  Blocks on: Any credential, API key, or token found
  
Gate 2: Filesystem Security (Pre-Build)
  Tool: Trivy (fs mode)
  Scans: Ansible roles, scripts, configs
  Blocks on: Critical or High severity misconfigurations

Gate 3: SAST Code Quality (Post-Build)
  Tool: SonarQube
  Scans: All Groovy (Jenkinsfile), Python, Shell scripts
  Blocks on: Quality gate failure (Critical/High issues or &lt; 80% coverage)

Gate 4: AMI Vulnerability Scan (Post-Build)
  Tool: Trivy (AMI mode via disk image)
  Scans: Final built AMI OS packages
  Blocks on: Critical CVEs in installed packages
</code></pre>
<p>No AMI is tagged <code>golden=true</code> unless all four gates pass.</p>
<hr>
<h2>AMI Tagging and Promotion</h2>
<h3>Tag Schema</h3>
<p>Every golden AMI receives a consistent set of tags enabling automated
discovery by EC2 Auto Scaling Groups, Packer data sources, and
compliance auditing tools.</p>
<pre><code class="language-hcl">tags = {
  Name              = "golden-image-production-2024-03-15"
  golden            = "true"
  status            = "approved"
  environment       = "production"
  build_number      = "147"
  git_commit        = "abc123f"
  base_ami          = "ami-0f58b397bc5c1f2e8"
  ansible_version   = "2.15.8"
  cis_compliant     = "true"
  created_date      = "2024-03-15"
  created_by        = "jenkins-pipeline"
  deprecate_after   = "2024-06-15"   # 90-day lifecycle
}
</code></pre>
<h3>Multi-Account Promotion</h3>
<p>After tagging, the AMI is shared to target AWS accounts using
RAM (Resource Access Manager) or direct AMI sharing:</p>
<pre><code>Build Account (111111111111)
        │
        │ aws ec2 modify-image-attribute
        │ --launch-permission Add
        ▼
Dev Account (222222222222)
Staging Account (333333333333)
Production Account (444444444444)
</code></pre>
<p>Each account's Auto Scaling Groups and Packer pipelines can
discover the latest golden AMI using tag-based queries:</p>
<pre><code class="language-bash">aws ec2 describe-images   --owners 111111111111   --filters     "Name=tag:golden,Values=true"     "Name=tag:status,Values=approved"   --query 'sort_by(Images, &amp;CreationDate)[-1].ImageId'   --output text
</code></pre></body></html><!--EndFragment-->
</body>
</html># Architecture Deep Dive — Golden Image Pipeline

## Contents
- [[Jenkins HA Architecture](https://claude.ai/chat/68d8d684-ec0f-4e7b-88c2-4a1a5bccf85a#jenkins-ha-architecture)](#jenkins-ha-architecture)
- [[Blue-Green Upgrade Strategy](https://claude.ai/chat/68d8d684-ec0f-4e7b-88c2-4a1a5bccf85a#blue-green-upgrade-strategy)](#blue-green-upgrade-strategy)
- [[Packer Build Architecture](https://claude.ai/chat/68d8d684-ec0f-4e7b-88c2-4a1a5bccf85a#packer-build-architecture)](#packer-build-architecture)
- [[Ansible Hardening Architecture](https://claude.ai/chat/68d8d684-ec0f-4e7b-88c2-4a1a5bccf85a#ansible-hardening-architecture)](#ansible-hardening-architecture)
- [[Security Gate Architecture](https://claude.ai/chat/68d8d684-ec0f-4e7b-88c2-4a1a5bccf85a#security-gate-architecture)](#security-gate-architecture)
- [[AMI Tagging and Promotion](https://claude.ai/chat/68d8d684-ec0f-4e7b-88c2-4a1a5bccf85a#ami-tagging-and-promotion)](#ami-tagging-and-promotion)

---

## Jenkins HA Architecture

### Why Blue-Green for Jenkins?

Traditional Jenkins upgrades are high-risk. A failed plugin update or
incompatible configuration can take down the entire CI platform,
blocking all 120+ daily builds.

The Blue-Green strategy eliminates this risk by maintaining two
identical Jenkins controller instances at all times.

### Controller Configuration

Both controllers are configured identically using Jenkins Configuration
as Code (JCasC). The `jenkins.yaml` file in Git defines:

- Security realm (LDAP/OIDC integration)
- Authorization strategy (Role-based access)
- Agent configurations (Kubernetes dynamic agents)
- Credentials (referenced from HashiCorp Vault, not stored in JCasC)
- Shared library registrations
- Plugin versions (pinned, not floating)

```
┌──────────────────────────────────────────────┐
│                  Git Repository               │
│                  jenkins.yaml                 │
│             (JCasC Configuration)             │
└──────────┬───────────────────────────────────┘
           │ Identical config applied to both
           ▼
┌──────────────────┐      ┌──────────────────┐
│  Blue Controller │      │ Green Controller  │
│   Port 8080      │      │   Port 8080      │
│   ACTIVE         │      │   STANDBY        │
└────────┬─────────┘      └────────┬─────────┘
         │                         │
         └──────────┬──────────────┘
                    │
         ┌──────────▼──────────┐
         │   Shared EFS        │
         │   /var/jenkins_home │
         │   (Jobs, builds,    │
         │    workspace cache) │
         └─────────────────────┘
```

### Shared Storage Design

Both controllers mount the same EFS volume for Jenkins home. This means:
- Job configurations persist across controller switches
- Build history is available regardless of which controller is active
- No manual data migration during upgrades

**EFS Configuration:**
- Multi-AZ mount targets for HA
- Encrypted at rest (KMS)
- Throughput mode: Provisioned (prevents performance degradation during heavy builds)

---

## Blue-Green Upgrade Strategy

### Upgrade Sequence

```
Step 1: Prepare Green (Standby)
────────────────────────────────
ALB → Blue (100% traffic)
Install new Jenkins version on Green
Apply new jenkins.yaml from Git
Start Green controller

Step 2: Smoke Test Green
────────────────────────────────
Automated test suite runs against Green:
  ✓ API health: GET /api/json → 200 OK
  ✓ Agent connectivity: All K8s agents connect
  ✓ Plugin compatibility: All plugins load without error
  ✓ Credential accessibility: Vault integration responds
  ✓ Build trigger: Sample job executes successfully

Step 3: Switch or Rollback
────────────────────────────────
IF all tests pass:
  ALB → Green (100% traffic)
  Blue becomes new Standby
  
IF any test fails:
  Green is stopped and reverted
  Blue continues serving all traffic
  Alert sent to DevOps team
  Incident created for investigation

Step 4: Post-Switch Validation
────────────────────────────────
Monitor Green for 30 minutes:
  - Error rate in logs
  - Build success rate
  - Agent connection stability
```

### Smoke Test Details

The automated smoke test suite covers four critical categories:

**Category 1 — API Health**
```bash
curl -sf http://green-jenkins:8080/api/json   -u "$JENKINS_USER:$API_TOKEN" | jq '.mode'
# Expected: "NORMAL"
```

**Category 2 — Agent Connectivity**
```bash
# Verify all configured agents are online
curl -sf http://green-jenkins:8080/computer/api/json   -u "$JENKINS_USER:$API_TOKEN"   | jq '.computer[] | select(.offline==true) | .displayName'
# Expected: empty (no offline agents)
```

**Category 3 — Plugin Compatibility**
```bash
curl -sf http://green-jenkins:8080/pluginManager/api/json?depth=1   -u "$JENKINS_USER:$API_TOKEN"   | jq '.plugins[] | select(.hasUpdate==true) | .shortName'
# Reviewed for known breaking changes
```

**Category 4 — Credential Resolution**
```bash
# Trigger a test job that resolves Vault credentials
curl -X POST http://green-jenkins:8080/job/credential-test/build   -u "$JENKINS_USER:$API_TOKEN"
```

---

## Packer Build Architecture

### How Packer Creates the Golden AMI

```
1. Packer reads golden-image.pkr.hcl
           │
           ▼
2. AWS API: Launch temporary EC2 instance
   - Source AMI: Hardened Amazon Linux 2023
   - Instance type: t3.medium (build only)
   - IAM profile: packer-build-role (no long-lived keys)
   - IMDSv2: Required (prevents SSRF attacks)
   - EBS: Encrypted (gp3, 30GB)
           │
           ▼
3. Wait for cloud-init completion
           │
           ▼
4. SSH connection established (ephemeral key)
           │
           ▼
5. Ansible provisioner runs:
   - base-hardening role (CIS Level 1)
   - java-runtime role (JDK 17)
   - monitoring-agent role (CloudWatch agent)
           │
           ▼
6. Validation script runs:
   - Service health checks
   - Security compliance spot-checks
   - Package inventory recorded
           │
           ▼
7. AMI snapshot taken
   SSH key destroyed
   Temporary EC2 terminated
           │
           ▼
8. AMI tagged:
   golden=true
   status=approved
   build_number=<jenkins_build>
   git_commit=<sha>
   created_date=<date>
           │
           ▼
9. AMI shared to target AWS accounts
10. Manifest written to S3 (artifact tracking)
```

### Security Hardening Applied During Build

| Control | Implementation | CIS Reference |
|---------|---------------|---------------|
| No root SSH | PermitRootLogin no | CIS 5.2.10 |
| SSH key only | PasswordAuthentication no | CIS 5.2.11 |
| Max auth tries | MaxAuthTries 3 | CIS 5.2.7 |
| IP forwarding disabled | net.ipv4.ip_forward=0 | CIS 3.1.1 |
| SYN cookies enabled | net.ipv4.tcp_syncookies=1 | CIS 3.2.8 |
| ASLR enabled | kernel.randomize_va_space=2 | CIS 1.6.1 |
| Password complexity | minlen=14, dcredit=-1 | CIS 5.4.1 |
| Unused filesystems | Disabled via modprobe | CIS 1.1.x |
| Auditd enabled | Installed and started | CIS 4.1 |
| SSH idle timeout | ClientAliveInterval 300 | CIS 5.2.16 |

---

## Security Gate Architecture

Every pipeline run passes through four mandatory security gates:

```
Gate 1: Secret Detection (Pre-Build)
  Tool: Gitleaks
  Scans: All files in repository
  Blocks on: Any credential, API key, or token found
  
Gate 2: Filesystem Security (Pre-Build)
  Tool: Trivy (fs mode)
  Scans: Ansible roles, scripts, configs
  Blocks on: Critical or High severity misconfigurations

Gate 3: SAST Code Quality (Post-Build)
  Tool: SonarQube
  Scans: All Groovy (Jenkinsfile), Python, Shell scripts
  Blocks on: Quality gate failure (Critical/High issues or < 80% coverage)

Gate 4: AMI Vulnerability Scan (Post-Build)
  Tool: Trivy (AMI mode via disk image)
  Scans: Final built AMI OS packages
  Blocks on: Critical CVEs in installed packages
```

No AMI is tagged `golden=true` unless all four gates pass.

---

## AMI Tagging and Promotion

### Tag Schema

Every golden AMI receives a consistent set of tags enabling automated
discovery by EC2 Auto Scaling Groups, Packer data sources, and
compliance auditing tools.

```hcl
tags = {
  Name              = "golden-image-production-2024-03-15"
  golden            = "true"
  status            = "approved"
  environment       = "production"
  build_number      = "147"
  git_commit        = "abc123f"
  base_ami          = "ami-0f58b397bc5c1f2e8"
  ansible_version   = "2.15.8"
  cis_compliant     = "true"
  created_date      = "2024-03-15"
  created_by        = "jenkins-pipeline"
  deprecate_after   = "2024-06-15"   # 90-day lifecycle
}
```

### Multi-Account Promotion

After tagging, the AMI is shared to target AWS accounts using
RAM (Resource Access Manager) or direct AMI sharing:

```
Build Account (111111111111)
        │
        │ aws ec2 modify-image-attribute
        │ --launch-permission Add
        ▼
Dev Account (222222222222)
Staging Account (333333333333)
Production Account (444444444444)
```

Each account's Auto Scaling Groups and Packer pipelines can
discover the latest golden AMI using tag-based queries:

```bash
aws ec2 describe-images   --owners 111111111111   --filters     "Name=tag:golden,Values=true"     "Name=tag:status,Values=approved"   --query 'sort_by(Images, &CreationDate)[-1].ImageId'   --output text
```