# ⚡ Getting Started Guide

<div align="center">

**From Zero to Protected in 15 Minutes**

[![Time to Deploy](https://img.shields.io/badge/Time%20to%20Deploy-15%20minutes-success)](https://github.com/anubissbe/supply-chain-guard-github)
[![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)](https://github.com/anubissbe/supply-chain-guard-github)
[![Requirements](https://img.shields.io/badge/Requirements-Minimal-blue)](https://github.com/anubissbe/supply-chain-guard-github)

</div>

---

## 📋 Prerequisites

### Minimum Requirements

| Requirement | Details | Verification |
|------------|---------|--------------|
| **GitHub Account** | Enterprise Cloud or GitHub.com | `gh auth status` |
| **Repository Access** | Admin permissions | Settings → Access |
| **GitHub CLI** | Version 2.0+ | `gh --version` |
| **Git** | Version 2.30+ | `git --version` |

### Recommended Setup

```bash
# Install GitHub CLI (if not installed)
# macOS
brew install gh

# Linux
curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
sudo apt update && sudo apt install gh

# Windows
winget install --id GitHub.cli

# Authenticate with GitHub
gh auth login
```

## 🚀 Quick Start (5 Minutes)

### Option 1: One-Click Deploy

```bash
# Clone and deploy in one command
curl -sSL https://raw.githubusercontent.com/anubissbe/supply-chain-guard-github/main/scripts/quick-deploy.sh | bash
```

### Option 2: Manual Quick Setup

```bash
# 1. Clone the repository
git clone https://github.com/anubissbe/supply-chain-guard-github.git
cd supply-chain-guard-github

# 2. Copy the demo workflow to your repository
cp .github/workflows/supply-chain-security.yml /path/to/your/repo/.github/workflows/

# 3. Commit and push
cd /path/to/your/repo
git add .github/workflows/supply-chain-security.yml
git commit -m "Add supply chain security monitoring"
git push origin main
```

### Option 3: GitHub UI Setup

1. **Navigate to your repository** on GitHub.com
2. Click **Actions** → **New workflow**
3. Click **set up a workflow yourself**
4. Copy and paste the [workflow content](https://raw.githubusercontent.com/anubissbe/supply-chain-guard-github/main/.github/workflows/supply-chain-security.yml)
5. Click **Start commit** → **Commit new file**

## 🔧 Basic Setup

### Step 1: Enable GitHub Actions

```yaml
# Check if Actions are enabled
gh api repos/:owner/:repo --jq '.has_issues'

# Enable Actions if needed
gh api --method PATCH repos/:owner/:repo --field has_issues=true
```

### Step 2: Configure Harden-Runner

Add to your workflow:

```yaml
name: Supply Chain Security

on:
  pull_request:
  push:
    branches: [main, master]

jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - name: Harden Runner
        uses: step-security/harden-runner@v2
        with:
          egress-policy: audit  # Start with audit mode

      - name: Checkout
        uses: actions/checkout@v4

      # Your other steps...
```

### Step 3: Add Vulnerability Scanning

```yaml
      - name: Run Trivy Scanner
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: 'fs'
          scan-ref: '.'
          format: 'table'
          severity: 'HIGH,CRITICAL'
```

### Step 4: Configure Repository Rulesets

```bash
# Create a basic ruleset
gh api --method POST /repos/:owner/:repo/rulesets \
  --field name="Supply Chain Security" \
  --field target="branch" \
  --field enforcement="active" \
  --field conditions='{"ref_name":{"include":["~DEFAULT_BRANCH"]}}' \
  --field rules='[{"type":"required_status_checks","parameters":{"required_status_checks":[{"context":"Supply Chain Security"}]}}]'
```

## ✅ Verification

### Confirm Setup Success

```bash
# 1. Check workflow status
gh run list --workflow="Supply Chain Security"

# 2. View Harden-Runner dashboard
echo "Visit: https://app.stepsecurity.io"

# 3. Verify ruleset is active
gh api repos/:owner/:repo/rulesets --jq '.[].name'
```

### Expected Output

✅ **Workflow Running**: Green checkmark in Actions tab
✅ **Harden-Runner Active**: Network monitoring visible in dashboard
✅ **Vulnerability Scan**: Report generated in workflow logs
✅ **Ruleset Enforced**: Required status check on PRs

## 🎯 Next Steps

### Recommended Configuration Path

```mermaid
graph LR
    A[Basic Setup] --> B[Add Scanning]
    B --> C[Configure Policies]
    C --> D[Enable Monitoring]
    D --> E[Production Mode]

    style A fill:#9f9
    style E fill:#f9f
```

### Progressive Enhancement Timeline

| Week | Action | Benefit |
|------|--------|---------|
| **Week 1** | Basic monitoring | Visibility into CI/CD |
| **Week 2** | Add vulnerability scanning | Dependency security |
| **Week 3** | Configure rulesets | Policy enforcement |
| **Week 4** | Production mode | Full protection |

## 🏢 Enterprise Setup

### For Organizations

```bash
# Apply to all repositories in organization
gh api --paginate orgs/:org/repos --jq '.[].name' | while read repo; do
  echo "Configuring $repo..."
  gh api --method PUT /repos/:org/$repo/contents/.github/workflows/supply-chain-security.yml \
    --field message="Add supply chain security" \
    --field content="$(base64 < supply-chain-security.yml)"
done
```

### Multi-Organization Deployment

See [Implementation Guide](Implementation-Guide#enterprise-deployment) for:
- Centralized policy management
- Custom property configuration
- Compliance reporting setup
- SIEM integration

## 🔄 Migration from Other Tools

### From Jenkins

```groovy
// Jenkins Pipeline equivalent
pipeline {
    agent any
    stages {
        stage('Security') {
            steps {
                // Replaced by Harden-Runner
                sh 'security-scan.sh'
            }
        }
    }
}
```

Becomes:

```yaml
# GitHub Actions with Harden-Runner
jobs:
  security:
    steps:
      - uses: step-security/harden-runner@v2
      # Automatic security monitoring
```

### From GitLab

```yaml
# GitLab CI equivalent
security-scan:
  stage: test
  script:
    - security-scanner
```

Becomes:

```yaml
# GitHub Actions enhanced
security:
  steps:
    - uses: step-security/harden-runner@v2
    - uses: aquasecurity/trivy-action@master
```

## 📊 Configuration Examples

### Development Environment

```yaml
# Permissive for development
harden-runner:
  egress-policy: audit
  disable-sudo: false

trivy:
  severity: HIGH,CRITICAL
  exit-code: 0  # Don't block
```

### Production Environment

```yaml
# Strict for production
harden-runner:
  egress-policy: block
  disable-sudo: true
  allowed-endpoints: >
    github.com:443
    api.github.com:443

trivy:
  severity: MEDIUM,HIGH,CRITICAL
  exit-code: 1  # Block on vulnerabilities
```

## 🆘 Common Issues

### Issue: Workflow not triggering

```bash
# Check workflow syntax
gh workflow list

# Validate YAML
yamllint .github/workflows/supply-chain-security.yml

# Check permissions
gh api repos/:owner/:repo/actions/permissions
```

### Issue: Harden-Runner blocking legitimate traffic

```yaml
# Add to allowed-endpoints
allowed-endpoints: >
  github.com:443
  api.github.com:443
  registry.npmjs.org:443  # Add your endpoints
```

### Issue: Trivy timeout

```yaml
# Increase timeout
- uses: aquasecurity/trivy-action@master
  timeout-minutes: 10  # Increase from default
```

## 📚 Resources

### Documentation
- [Complete Implementation Guide](Implementation-Guide)
- [Security Controls Details](Security-Controls)
- [Operations Playbook](Operations-Playbook)

### Support
- **Slack**: #supply-chain-security
- **Email**: security@enterprise.com
- **Wiki**: [Full documentation](Home)

### Training
- [Video Tutorial: Quick Start](https://youtube.com/watch?v=demo)
- [Webinar: Enterprise Setup](https://webinar.com/enterprise)
- [Course: Security Certification](Training-Resources)

---

<div align="center">

**Ready for Production?**

[📖 Implementation Guide](Implementation-Guide) • [🎯 Operations Playbook](Operations-Playbook) • [🚨 Incident Response](Incident-Response)

</div>