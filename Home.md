# Supply Chain Security Guard for GitHub

## Overview

This solution provides comprehensive supply chain security for GitHub Actions workflows through runtime monitoring, vulnerability scanning, and policy enforcement. It addresses the growing threat of supply chain attacks by implementing defense-in-depth security controls directly in your CI/CD pipeline.

## Key Components

### 1. StepSecurity Harden-Runner
Runtime security monitoring for GitHub Actions that provides:
- Network egress control and monitoring
- File system integrity monitoring
- Process execution tracking
- Real-time attack detection and prevention

### 2. Repository Rulesets
GitHub's native policy enforcement mechanism for:
- Enforcing security workflows across repositories
- Requiring status checks before merging
- Implementing branch protection rules
- Managing deployment environments

### 3. Vulnerability Scanning
Automated security scanning using Trivy for:
- Dependency vulnerability detection
- Container image scanning
- Infrastructure as Code security
- License compliance checking

## Why This Solution?

Recent supply chain attacks have demonstrated the critical need for runtime security in CI/CD pipelines:

- **January 2025**: The tj-actions/changed-files GitHub Action was compromised, affecting numerous repositories
- **2021**: The Codecov bash uploader attack exposed environment variables in thousands of CI/CD systems
- **2020**: The SolarWinds attack showed how build-time injection can compromise thousands of organizations

Traditional security tools focus on scanning code but miss runtime attacks. This solution provides real-time protection during workflow execution.

## Documentation Structure

- **[Getting Started](Getting-Started)** - Initial setup and configuration
- **[Architecture Overview](Architecture-Overview)** - Technical architecture and design
- **[Security Controls](Security-Controls)** - Detailed security mechanisms
- **[Implementation Guide](Implementation-Guide)** - Step-by-step deployment
- **[Operations Guide](Operations-Playbook)** - Day-to-day management
- **[FAQ](FAQ)** - Common questions and answers
- **[Troubleshooting](Troubleshooting)** - Problem resolution

## Quick Links

- [GitHub Repository](https://github.com/anubissbe/supply-chain-guard-github)
- [StepSecurity Documentation](https://docs.stepsecurity.io)
- [GitHub Actions Security Hardening](https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions)
- [OpenSSF Scorecard](https://github.com/ossf/scorecard)

## Support

For issues and questions:
- Open an issue in the [GitHub repository](https://github.com/anubissbe/supply-chain-guard-github/issues)
- Review existing [documentation](https://github.com/anubissbe/supply-chain-guard-github/tree/main/docs)
- Check the [FAQ](FAQ) for common questions

## License

This project is licensed under the MIT License. See the [LICENSE](https://github.com/anubissbe/supply-chain-guard-github/blob/main/LICENSE) file for details.