<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Runbook — Golden Image Pipeline Operations</h1>
<h2>Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/68d8d684-ec0f-4e7b-88c2-4a1a5bccf85a#daily-operations">Daily Operations</a></li>
<li><a href="https://claude.ai/chat/68d8d684-ec0f-4e7b-88c2-4a1a5bccf85a#jenkins-upgrade-procedure">Jenkins Upgrade Procedure</a></li>
<li><a href="https://claude.ai/chat/68d8d684-ec0f-4e7b-88c2-4a1a5bccf85a#pipeline-failure-triage">Pipeline Failure Triage</a></li>
<li><a href="https://claude.ai/chat/68d8d684-ec0f-4e7b-88c2-4a1a5bccf85a#ami-deprecation">AMI Deprecation</a></li>
<li><a href="https://claude.ai/chat/68d8d684-ec0f-4e7b-88c2-4a1a5bccf85a#emergency-procedures">Emergency Procedures</a></li>
</ul>
<hr>
<h2>Daily Operations</h2>
<h3>Morning Health Check (5 minutes)</h3>
<pre><code class="language-bash"># 1. Verify both Jenkins controllers are healthy
curl -sf http://jenkins-blue:8080/api/json -u "$USER:$TOKEN" | jq '.mode'
curl -sf http://jenkins-green:8080/api/json -u "$USER:$TOKEN" | jq '.mode'

# 2. Check last AMI build status
aws ec2 describe-images   --filters "Name=tag:golden,Values=true"   --query 'sort_by(Images, &amp;CreationDate)[-1].[ImageId,CreationDate,Tags[?Key==`build_number`].Value]'   --output table

# 3. Check for failed builds in last 24h
# Login to Jenkins → Dashboard → filter by FAILED
</code></pre>
<h3>Checking Available Golden AMIs</h3>
<pre><code class="language-bash">aws ec2 describe-images   --owners self   --filters     "Name=tag:golden,Values=true"     "Name=tag:status,Values=approved"   --query 'Images[*].{ID:ImageId,Name:Name,Date:CreationDate,Build:Tags[?Key==`build_number`]|[0].Value}'   --output table
</code></pre>
<hr>
<h2>Jenkins Upgrade Procedure</h2>
<p><strong>Time required:</strong> ~90 minutes including monitoring<br>
<strong>Risk level:</strong> Low (Blue-Green strategy)<br>
<strong>Rollback time:</strong> &lt; 5 minutes</p>
<h3>Pre-Upgrade Checklist</h3>
<ul>
<li>[ ] Verify Green controller is healthy and connected to EFS</li>
<li>[ ] Check plugin compatibility matrix for new Jenkins version</li>
<li>[ ] Review changelog for breaking changes</li>
<li>[ ] Ensure no critical builds are in progress (or pause queue)</li>
<li>[ ] Verify Vault connectivity from Green</li>
</ul>
<h3>Upgrade Steps</h3>
<pre><code class="language-bash"># Step 1: Update jenkins.yaml with new version
vim jenkins/jcasc/jenkins.yaml
# Update: jenkins.version: "2.xxx"
git commit -m "chore: upgrade Jenkins to 2.xxx"
git push

# Step 2: Trigger upgrade pipeline
# Jenkins UI → golden-image-jenkins-upgrade → Build with Parameters
# Parameters: TARGET_VERSION=2.xxx, TARGET_CONTROLLER=green

# Step 3: Monitor smoke test output
# Pipeline logs show each test category result

# Step 4: If all tests pass — ALB switch happens automatically
# Verify: curl http://jenkins.internal/api/json | jq '.version'

# Step 5: If any test fails — pipeline aborts, Blue remains active
# Check: Jenkins green controller logs for error details
</code></pre>
<h3>Post-Upgrade Monitoring (30 minutes)</h3>
<p>Watch these metrics after switching to Green:</p>
<ul>
<li>Build queue depth (should return to normal)</li>
<li>Agent connection count (should match pre-upgrade baseline)</li>
<li>Failed build rate (should not exceed 5% above baseline)</li>
<li>Jenkins JVM heap usage (monitor for memory leaks in new version)</li>
</ul>
<hr>
<h2>Pipeline Failure Triage</h2>
<h3>Stage 1 Failure: Validate</h3>
<p><strong>Symptom:</strong> Packer validate or Ansible lint fails</p>
<pre><code class="language-bash"># Run locally to see exact error
packer validate -var "region=ap-south-1" -var "base_ami=ami-xxx" packer/golden-image.pkr.hcl
ansible-lint ansible/site.yml --profile=production
</code></pre>
<p><strong>Common causes:</strong></p>
<ul>
<li>Syntax error in Packer HCL (check line number in error)</li>
<li>Ansible lint rule violation (check rule ID in output)</li>
<li>Terraform format issue: run <code>terraform fmt -recursive</code></li>
</ul>
<hr>
<h3>Stage 2 Failure: Security Scan</h3>
<p><strong>Symptom:</strong> Gitleaks or Trivy blocks the build</p>
<p><strong>For Gitleaks:</strong></p>
<pre><code class="language-bash"># See exactly what was flagged
gitleaks detect --source . --report-format json --report-path leaks.json
cat leaks.json | jq '.[] | {file: .File, line: .StartLine, rule: .RuleID}'
</code></pre>
<p><strong>If it is a false positive:</strong></p>
<ol>
<li>Verify the finding is genuinely a false positive</li>
<li>Add to <code>.gitleaks.toml</code> with documented justification</li>
<li>Get security team approval before committing</li>
</ol>
<p><strong>For Trivy:</strong></p>
<pre><code class="language-bash"># Check what CVEs are blocking
trivy fs . --severity CRITICAL,HIGH --format table
</code></pre>
<p><strong>If no fix is available:</strong></p>
<ol>
<li>Add CVE to <code>.trivyignore</code> with justification and expiry date</li>
<li>Document in security tracker</li>
<li>Set review date for 30 days</li>
</ol>
<hr>
<h3>Stage 3 Failure: Build AMI</h3>
<p><strong>Symptom:</strong> Packer build fails mid-execution</p>
<pre><code class="language-bash"># Check Packer logs — very verbose output
# In Jenkins: expand the "Build Golden AMI" stage logs

# Most common: Ansible task failure
# Look for: "fatal:" in the Packer log output

# To debug locally (requires AWS access):
PACKER_LOG=1 packer build   -var "region=ap-south-1"   -var "base_ami=ami-xxx"   -debug   packer/golden-image.pkr.hcl
# -debug pauses after each step for inspection
</code></pre>
<p><strong>Common causes:</strong></p>
<ul>
<li>Base AMI no longer available (update BASE_AMI_ID in Jenkinsfile)</li>
<li>Ansible package not found in yum repo (network/repo issue)</li>
<li>IAM permission missing for Packer role</li>
<li>SSH connection timeout (EC2 instance slow to start)</li>
</ul>
<hr>
<h2>AMI Deprecation</h2>
<p>Golden AMIs have a 90-day lifecycle. Deprecate and deregister old AMIs:</p>
<pre><code class="language-bash"># List AMIs older than 90 days
aws ec2 describe-images   --owners self   --filters "Name=tag:golden,Values=true"   --query 'Images[?CreationDate&lt;=`2024-01-01`].[ImageId,Name,CreationDate]'   --output table

# Deprecate (marks as deprecated, still usable)
aws ec2 enable-image-deprecation   --image-id ami-xxx   --deprecate-at "2024-03-15T00:00:00.000Z"

# Deregister (after confirming no ASGs use it)
aws ec2 deregister-image --image-id ami-xxx

# Delete associated snapshots
aws ec2 describe-snapshots   --filters "Name=description,Values=*ami-xxx*"   --query 'Snapshots[*].SnapshotId'   --output text | xargs -I {} aws ec2 delete-snapshot --snapshot-id {}
</code></pre>
<hr>
<h2>Emergency Procedures</h2>
<h3>Jenkins Both Controllers Down</h3>
<pre><code class="language-bash"># Option 1: Fast recovery via JCasC (&lt; 30 minutes)
# Launch new EC2 from latest Jenkins AMI
# Mount EFS at /var/jenkins_home
# Jenkins reads jenkins.yaml on startup → fully configured

# Option 2: Restore from backup
aws s3 cp s3://company-backups/jenkins/jenkins-home-latest.tar.gz .
tar -xzf jenkins-home-latest.tar.gz -C /var/jenkins_home/
systemctl start jenkins

# Verify recovery:
curl -sf http://localhost:8080/api/json | jq '.mode'
</code></pre>
<h3>Corrupted Golden AMI Tagged Incorrectly</h3>
<pre><code class="language-bash"># Immediately revoke the incorrect tag
aws ec2 delete-tags   --resources ami-xxx   --tags Key=golden Key=status

# Tag as deprecated
aws ec2 create-tags   --resources ami-xxx   --tags Key=status,Value=deprecated Key=deprecation_reason,Value=incorrect_build

# Notify all teams via Slack
# Trigger emergency rebuild of golden AMI
</code></pre>
<hr>
<h2>Contacts</h2>

Role | Responsibility | Contact
-- | -- | --
Platform Engineer | Pipeline ownership, Jenkins HA | Kiran S
Security Team | Trivy/SonarQube gate approval | security@company.com
On-Call | Production incidents | PagerDuty rotation

</body></html><!--EndFragment-->
</body>
</html># Runbook — Golden Image Pipeline Operations

## Contents
- [[Daily Operations](https://claude.ai/chat/68d8d684-ec0f-4e7b-88c2-4a1a5bccf85a#daily-operations)](#daily-operations)
- [[Jenkins Upgrade Procedure](https://claude.ai/chat/68d8d684-ec0f-4e7b-88c2-4a1a5bccf85a#jenkins-upgrade-procedure)](#jenkins-upgrade-procedure)
- [[Pipeline Failure Triage](https://claude.ai/chat/68d8d684-ec0f-4e7b-88c2-4a1a5bccf85a#pipeline-failure-triage)](#pipeline-failure-triage)
- [[AMI Deprecation](https://claude.ai/chat/68d8d684-ec0f-4e7b-88c2-4a1a5bccf85a#ami-deprecation)](#ami-deprecation)
- [[Emergency Procedures](https://claude.ai/chat/68d8d684-ec0f-4e7b-88c2-4a1a5bccf85a#emergency-procedures)](#emergency-procedures)

---

## Daily Operations

### Morning Health Check (5 minutes)

```bash
# 1. Verify both Jenkins controllers are healthy
curl -sf http://jenkins-blue:8080/api/json -u "$USER:$TOKEN" | jq '.mode'
curl -sf http://jenkins-green:8080/api/json -u "$USER:$TOKEN" | jq '.mode'

# 2. Check last AMI build status
aws ec2 describe-images   --filters "Name=tag:golden,Values=true"   --query 'sort_by(Images, &CreationDate)[-1].[ImageId,CreationDate,Tags[?Key==`build_number`].Value]'   --output table

# 3. Check for failed builds in last 24h
# Login to Jenkins → Dashboard → filter by FAILED
```

### Checking Available Golden AMIs

```bash
aws ec2 describe-images   --owners self   --filters     "Name=tag:golden,Values=true"     "Name=tag:status,Values=approved"   --query 'Images[*].{ID:ImageId,Name:Name,Date:CreationDate,Build:Tags[?Key==`build_number`]|[0].Value}'   --output table
```

---

## Jenkins Upgrade Procedure

**Time required:** ~90 minutes including monitoring  
**Risk level:** Low (Blue-Green strategy)  
**Rollback time:** < 5 minutes

### Pre-Upgrade Checklist

- [ ] Verify Green controller is healthy and connected to EFS
- [ ] Check plugin compatibility matrix for new Jenkins version
- [ ] Review changelog for breaking changes
- [ ] Ensure no critical builds are in progress (or pause queue)
- [ ] Verify Vault connectivity from Green

### Upgrade Steps

```bash
# Step 1: Update jenkins.yaml with new version
vim jenkins/jcasc/jenkins.yaml
# Update: jenkins.version: "2.xxx"
git commit -m "chore: upgrade Jenkins to 2.xxx"
git push

# Step 2: Trigger upgrade pipeline
# Jenkins UI → golden-image-jenkins-upgrade → Build with Parameters
# Parameters: TARGET_VERSION=2.xxx, TARGET_CONTROLLER=green

# Step 3: Monitor smoke test output
# Pipeline logs show each test category result

# Step 4: If all tests pass — ALB switch happens automatically
# Verify: curl http://jenkins.internal/api/json | jq '.version'

# Step 5: If any test fails — pipeline aborts, Blue remains active
# Check: Jenkins green controller logs for error details
```

### Post-Upgrade Monitoring (30 minutes)

Watch these metrics after switching to Green:
- Build queue depth (should return to normal)
- Agent connection count (should match pre-upgrade baseline)
- Failed build rate (should not exceed 5% above baseline)
- Jenkins JVM heap usage (monitor for memory leaks in new version)

---

## Pipeline Failure Triage

### Stage 1 Failure: Validate

**Symptom:** Packer validate or Ansible lint fails

```bash
# Run locally to see exact error
packer validate -var "region=ap-south-1" -var "base_ami=ami-xxx" packer/golden-image.pkr.hcl
ansible-lint ansible/site.yml --profile=production
```

**Common causes:**
- Syntax error in Packer HCL (check line number in error)
- Ansible lint rule violation (check rule ID in output)
- Terraform format issue: run `terraform fmt -recursive`

---

### Stage 2 Failure: Security Scan

**Symptom:** Gitleaks or Trivy blocks the build

**For Gitleaks:**
```bash
# See exactly what was flagged
gitleaks detect --source . --report-format json --report-path leaks.json
cat leaks.json | jq '.[] | {file: .File, line: .StartLine, rule: .RuleID}'
```

**If it is a false positive:**
1. Verify the finding is genuinely a false positive
2. Add to `.gitleaks.toml` with documented justification
3. Get security team approval before committing

**For Trivy:**
```bash
# Check what CVEs are blocking
trivy fs . --severity CRITICAL,HIGH --format table
```

**If no fix is available:**
1. Add CVE to `.trivyignore` with justification and expiry date
2. Document in security tracker
3. Set review date for 30 days

---

### Stage 3 Failure: Build AMI

**Symptom:** Packer build fails mid-execution

```bash
# Check Packer logs — very verbose output
# In Jenkins: expand the "Build Golden AMI" stage logs

# Most common: Ansible task failure
# Look for: "fatal:" in the Packer log output

# To debug locally (requires AWS access):
PACKER_LOG=1 packer build   -var "region=ap-south-1"   -var "base_ami=ami-xxx"   -debug   packer/golden-image.pkr.hcl
# -debug pauses after each step for inspection
```

**Common causes:**
- Base AMI no longer available (update BASE_AMI_ID in Jenkinsfile)
- Ansible package not found in yum repo (network/repo issue)
- IAM permission missing for Packer role
- SSH connection timeout (EC2 instance slow to start)

---

## AMI Deprecation

Golden AMIs have a 90-day lifecycle. Deprecate and deregister old AMIs:

```bash
# List AMIs older than 90 days
aws ec2 describe-images   --owners self   --filters "Name=tag:golden,Values=true"   --query 'Images[?CreationDate<=`2024-01-01`].[ImageId,Name,CreationDate]'   --output table

# Deprecate (marks as deprecated, still usable)
aws ec2 enable-image-deprecation   --image-id ami-xxx   --deprecate-at "2024-03-15T00:00:00.000Z"

# Deregister (after confirming no ASGs use it)
aws ec2 deregister-image --image-id ami-xxx

# Delete associated snapshots
aws ec2 describe-snapshots   --filters "Name=description,Values=*ami-xxx*"   --query 'Snapshots[*].SnapshotId'   --output text | xargs -I {} aws ec2 delete-snapshot --snapshot-id {}
```

---

## Emergency Procedures

### Jenkins Both Controllers Down

```bash
# Option 1: Fast recovery via JCasC (< 30 minutes)
# Launch new EC2 from latest Jenkins AMI
# Mount EFS at /var/jenkins_home
# Jenkins reads jenkins.yaml on startup → fully configured

# Option 2: Restore from backup
aws s3 cp s3://company-backups/jenkins/jenkins-home-latest.tar.gz .
tar -xzf jenkins-home-latest.tar.gz -C /var/jenkins_home/
systemctl start jenkins

# Verify recovery:
curl -sf http://localhost:8080/api/json | jq '.mode'
```

### Corrupted Golden AMI Tagged Incorrectly

```bash
# Immediately revoke the incorrect tag
aws ec2 delete-tags   --resources ami-xxx   --tags Key=golden Key=status

# Tag as deprecated
aws ec2 create-tags   --resources ami-xxx   --tags Key=status,Value=deprecated Key=deprecation_reason,Value=incorrect_build

# Notify all teams via Slack
# Trigger emergency rebuild of golden AMI
```

---

## Contacts

| Role | Responsibility | Contact |
|------|---------------|---------|
| Platform Engineer | Pipeline ownership, Jenkins HA | Kiran S |
| Security Team | Trivy/SonarQube gate approval | security@company.com |
| On-Call | Production incidents | PagerDuty rotation |