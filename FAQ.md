# Frequently Asked Questions

## General Questions

### What is the Supply Chain Security Guard?
A comprehensive security solution for GitHub Actions that provides runtime monitoring, vulnerability scanning, and policy enforcement. It uses StepSecurity Harden-Runner, Repository Rulesets, and Trivy to protect CI/CD pipelines from supply chain attacks.

### Why do I need runtime security for GitHub Actions?
Recent attacks like the tj-actions compromise (January 2025) and Codecov breach show that static security scanning isn't enough. Malicious code can execute during CI/CD workflows to exfiltrate secrets or inject backdoors. Runtime monitoring catches these attacks as they happen.

### How is this different from GitHub's built-in security features?
GitHub provides static analysis through Dependabot and code scanning. Our solution adds:
- **Runtime monitoring** of actual workflow execution
- **Network egress control** to prevent data exfiltration
- **Real-time attack detection** using eBPF technology
- **Centralized policy enforcement** across all repositories

## Setup & Configuration

### How long does setup take?
- Single repository: 5-10 minutes
- Organization-wide: 1-2 hours
- Enterprise deployment: 1-2 days with planning

### Do I need to modify all my existing workflows?
Yes, but it's minimal. Add Harden-Runner as the first step in each job:
```yaml
- uses: step-security/harden-runner@v2.10.2
  with:
    egress-policy: audit
```

### What's the difference between audit and block mode?
- **Audit mode**: Logs all network connections without blocking (recommended initially)
- **Block mode**: Blocks unauthorized connections (use after reviewing audit logs)

### Which endpoints should I allow?
Start with audit mode to discover your required endpoints. Common patterns:
- **Node.js**: registry.npmjs.org, registry.yarnpkg.com
- **Python**: pypi.org, files.pythonhosted.org
- **Docker**: ghcr.io, docker.io, registry-1.docker.io
- **GitHub**: github.com, api.github.com, objects.githubusercontent.com

## Troubleshooting

### Why is my workflow failing with "connection refused"?
The workflow is trying to connect to an endpoint not in your allowed list. Check the StepSecurity dashboard or workflow logs to identify the blocked endpoint, then add it to `allowed-endpoints`.

### Trivy scan is timing out - what should I do?
Large repositories or first-time scans can take longer. Solutions:
1. Increase the timeout in the Trivy action
2. Use `--skip-dirs` to exclude large directories
3. Enable caching with `cache: 'true'` in the action

### How do I fix "SARIF upload failed"?
SARIF upload requires `security-events: write` permission. Either:
1. Add the permission to your workflow
2. Remove the SARIF upload step if not needed
3. Use artifact upload instead for security reports

### My npm install is failing with network errors
Add npm registry endpoints to your allowed list:
```yaml
allowed-endpoints: >
  registry.npmjs.org:443
  registry.yarnpkg.com:443
```

## Security & Compliance

### Does this send my source code to external servers?
No. Your code never leaves GitHub's infrastructure. Harden-Runner only sends metadata (network connections, file access patterns) to StepSecurity's dashboard.

### Is this SOC2/HIPAA/PCI compliant?
The solution helps meet several compliance requirements:
- **Audit logging** for SOC2
- **Access controls** for HIPAA
- **Change monitoring** for PCI-DSS

However, compliance depends on your overall implementation.

### What data does StepSecurity collect?
- Network connection endpoints and ports
- File access patterns (not file contents)
- Process execution trees
- Workflow metadata

No source code, secrets, or sensitive data is collected.

### Can I use this in an air-gapped environment?
Partially. Harden-Runner can run without internet access, but you won't get:
- The web dashboard
- Automated vulnerability database updates
- Real-time threat intelligence

## Performance & Scalability

### What's the performance impact?
- **Workflow duration**: +15-30 seconds per job
- **CPU overhead**: ~5%
- **Memory overhead**: ~50MB

### How many repositories can this handle?
- **Repository Rulesets**: Unlimited repositories
- **StepSecurity dashboard**: Designed for enterprise scale
- **No per-repo licensing**: Organization-level pricing

### Does this work with self-hosted runners?
Yes, with the same configuration. Self-hosted runners may have better performance since the monitoring agent doesn't need to be installed on each run.

## Costs & Licensing

### What does this cost?
- **Harden-Runner**: Free tier for open source, paid plans starting at $29/month
- **Repository Rulesets**: Included with GitHub Enterprise
- **Trivy**: Open source and free

### Do I need GitHub Enterprise?
- **Repository Rulesets**: Yes, requires GitHub Enterprise
- **Harden-Runner**: Works with GitHub.com
- **Workflow implementation**: Works with any GitHub plan

## Advanced Topics

### Can I create custom policies?
Yes, through Repository Rulesets you can:
- Require specific workflow files
- Enforce status checks
- Set bypass permissions
- Create organization-wide policies

### How do I monitor multiple organizations?
Use the StepSecurity dashboard's organization view. You can:
- Aggregate data across organizations
- Set organization-specific policies
- Delegate access to team leads

### Can this detect supply chain attacks in dependencies?
Yes, through multiple layers:
- **Trivy**: Scans for known vulnerabilities
- **Harden-Runner**: Detects unusual runtime behavior
- **Network monitoring**: Catches data exfiltration attempts

### How do I integrate with my SIEM?
StepSecurity provides webhook integration. Configure webhooks to send events to:
- Splunk
- Datadog
- ELK stack
- Custom endpoints

## Getting Help

### Where can I find more documentation?
- [Main Repository](https://github.com/anubissbe/supply-chain-guard-github)
- [StepSecurity Docs](https://docs.stepsecurity.io)
- [GitHub Repository Rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets)

### How do I report issues?
Open issues on our [GitHub repository](https://github.com/anubissbe/supply-chain-guard-github/issues).

### Is there community support?
Yes, through:
- GitHub Discussions on our repository
- StepSecurity community forum
- Stack Overflow with tag `stepsecurity`