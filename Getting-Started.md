# Getting Started

This guide will help you implement supply chain security controls in your GitHub repository.

## Prerequisites

Before you begin, ensure you have:

- A GitHub repository with Actions enabled
- Administrator or maintainer permissions on the repository
- Basic familiarity with GitHub Actions workflows

## Installation Options

### Option 1: Quick Setup (Recommended)

1. **Copy the demo workflow** to your repository:

```bash
# Navigate to your repository
cd your-repository

# Create the workflows directory if it doesn't exist
mkdir -p .github/workflows

# Download the workflow file
curl -o .github/workflows/supply-chain-security.yml \
  https://raw.githubusercontent.com/anubissbe/supply-chain-guard-github/main/.github/workflows/supply-chain-security.yml

# Commit and push
git add .github/workflows/supply-chain-security.yml
git commit -m "Add supply chain security workflow"
git push
```

2. **Verify the workflow is running**:
   - Go to the "Actions" tab in your GitHub repository
   - You should see "Supply Chain Security Guard" workflow
   - Click on it to see the execution details

### Option 2: Manual Configuration

If you want to integrate security controls into existing workflows:

1. **Add Harden-Runner to your workflow**:

```yaml
jobs:
  your-job:
    runs-on: ubuntu-latest
    steps:
      # Add this as the FIRST step in each job
      - name: Harden Runner
        uses: step-security/harden-runner@v2.10.2
        with:
          egress-policy: audit
          disable-sudo: true
          allowed-endpoints: >
            github.com:443
            api.github.com:443
            objects.githubusercontent.com:443
            registry.npmjs.org:443
            registry.yarnpkg.com:443

      # Your existing steps follow...
      - uses: actions/checkout@v4
      # ... rest of your workflow
```

2. **Add vulnerability scanning**:

```yaml
      - name: Run Trivy vulnerability scanner
        uses: aquasecurity/trivy-action@0.33.0
        with:
          scan-type: 'fs'
          scan-ref: '.'
          format: 'table'
          severity: 'CRITICAL,HIGH'
          ignore-unfixed: true
```

## Configuration

### Harden-Runner Modes

Start with **audit mode** to observe network activity without blocking:

```yaml
egress-policy: audit  # Non-blocking, logs all network connections
```

After reviewing the network activity in the [StepSecurity dashboard](https://app.stepsecurity.io), switch to **block mode**:

```yaml
egress-policy: block  # Blocks unauthorized network connections
allowed-endpoints: >
  github.com:443
  api.github.com:443
  # Add your required endpoints here
```

### Customizing Allowed Endpoints

Based on your workflow needs, you may need to allow additional endpoints:

**For Node.js projects**:
```yaml
allowed-endpoints: >
  github.com:443
  api.github.com:443
  registry.npmjs.org:443
  registry.yarnpkg.com:443
```

**For Python projects**:
```yaml
allowed-endpoints: >
  github.com:443
  api.github.com:443
  pypi.org:443
  files.pythonhosted.org:443
```

**For Docker builds**:
```yaml
allowed-endpoints: >
  github.com:443
  api.github.com:443
  ghcr.io:443
  docker.io:443
  registry-1.docker.io:443
  auth.docker.io:443
  production.cloudflare.docker.com:443
```

## Viewing Security Reports

### StepSecurity Dashboard

1. After your workflow runs, visit [https://app.stepsecurity.io](https://app.stepsecurity.io)
2. You'll see:
   - Network connections made during the workflow
   - File access patterns
   - Process execution trees
   - Security recommendations

### Workflow Artifacts

Security reports are saved as workflow artifacts:

1. Go to the Actions tab in your repository
2. Click on a workflow run
3. Scroll to "Artifacts" section
4. Download `security-reports-{run-number}`

The artifacts include:
- `vulnerability-report.json` - Detailed vulnerability data
- `security-report.html` - Human-readable report
- `security-summary.md` - Quick overview

## Setting Up Repository Rulesets

To enforce security workflows across your repository:

1. Go to **Settings** → **Rules** → **Rulesets**
2. Click **New ruleset** → **New branch ruleset**
3. Configure:
   - **Name**: Supply Chain Security
   - **Enforcement status**: Active
   - **Target branches**: Include default branch
   - **Rules**:
     - ✅ Require status checks to pass
     - Add status check: "Supply Chain Security Enforcement"

## Production Deployment

For production use, use the stricter workflow configuration:

```bash
# Use the production workflow instead
curl -o .github/workflows/supply-chain-security.yml \
  https://raw.githubusercontent.com/anubissbe/supply-chain-guard-github/main/.github/workflows/supply-chain-security-production.yml
```

Key differences in production mode:
- `egress-policy: block` - Blocks unauthorized connections
- `exit-code: 1` - Fails workflow on vulnerabilities
- Stricter vulnerability thresholds

## Troubleshooting

### Common Issues

**Workflow not running**:
- Ensure Actions are enabled in Settings → Actions → General
- Check that the YAML syntax is valid
- Verify the workflow file is in `.github/workflows/`

**Network connection blocked**:
- Start with `egress-policy: audit` to identify required endpoints
- Add legitimate endpoints to `allowed-endpoints`
- Check the StepSecurity dashboard for blocked connections

**Trivy scanner timeout**:
- For large repositories, the scan may take longer
- Increase the timeout or exclude certain directories

**Permission errors**:
- Ensure the workflow has necessary permissions
- For private repositories, tokens may need additional scopes

## Next Steps

1. **Monitor the dashboard** at [app.stepsecurity.io](https://app.stepsecurity.io)
2. **Review security reports** generated by the workflow
3. **Tune the configuration** based on your needs
4. **Apply to more repositories** once comfortable
5. **Set up organization-wide policies** using Repository Rulesets

## Getting Help

- Review the [FAQ](FAQ) for common questions
- Check the [documentation](https://github.com/anubissbe/supply-chain-guard-github/tree/main/docs)
- Open an [issue](https://github.com/anubissbe/supply-chain-guard-github/issues) for bugs or questions
- See [StepSecurity documentation](https://docs.stepsecurity.io) for Harden-Runner details