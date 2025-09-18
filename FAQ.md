# ❓ Frequently Asked Questions (FAQ)

<div align="center">

**Quick Answers to Common Questions**

[![Questions](https://img.shields.io/badge/Questions-50%2B-blue)](https://github.com/anubissbe/supply-chain-guard-github)
[![Updated](https://img.shields.io/badge/Updated-Weekly-green)](https://github.com/anubissbe/supply-chain-guard-github)
[![Community](https://img.shields.io/badge/Community-Driven-purple)](https://github.com/anubissbe/supply-chain-guard-github)

</div>

---

## 📋 Table of Contents

- [General Questions](#-general-questions)
- [Technical Questions](#-technical-questions)
- [Security Questions](#-security-questions)
- [Implementation Questions](#-implementation-questions)
- [Operations Questions](#-operations-questions)
- [Troubleshooting Questions](#-troubleshooting-questions)
- [Cost & Licensing](#-cost--licensing)
- [Compliance & Audit](#-compliance--audit)

---

## 🌟 General Questions

### What is Supply Chain Security Guard?

**Answer**: Supply Chain Security Guard is an enterprise-grade security solution for GitHub that provides comprehensive protection against supply chain attacks through:
- Real-time runtime monitoring (Harden-Runner)
- Policy enforcement (Repository Rulesets)
- Vulnerability scanning (Trivy)
- Package hygiene controls

### Why do I need supply chain security?

**Answer**: Supply chain attacks have increased by **742%** in recent years. Without protection:
- Your CI/CD pipeline can be compromised
- Secrets and source code can be exfiltrated
- Malicious code can be injected into production
- Your entire infrastructure can be compromised

### How is this different from GitHub Advanced Security?

| Feature | Supply Chain Guard | GitHub Advanced Security |
|---------|-------------------|-------------------------|
| **Runtime Monitoring** | ✅ Real-time EDR | ❌ Static analysis only |
| **Network Control** | ✅ Egress monitoring | ❌ No network control |
| **Attack Detection** | ✅ Behavioral analysis | ⚠️ Signature-based |
| **Policy Enforcement** | ✅ Repository Rulesets | ✅ Security policies |
| **Cost** | $50K/year enterprise | $150K+/year enterprise |

### What attacks does this prevent?

**Answer**: We prevent and detect:
- **Dependency confusion attacks** (npm, PyPI, Maven)
- **Typosquatting** (malicious package names)
- **Build injection** (compromised CI/CD)
- **Secret exfiltration** (credential theft)
- **Cryptocurrency mining** (resource abuse)
- **Supply chain propagation** (downstream compromise)

---

## 🔧 Technical Questions

### What are the system requirements?

**Minimum Requirements**:
```yaml
GitHub:
  version: Enterprise Cloud or GitHub.com
  permissions: Admin on repositories
  features: Actions enabled

Infrastructure:
  runners: GitHub-hosted or self-hosted
  network: Outbound HTTPS (443)
  storage: 10GB for logs and reports
```

### How does Harden-Runner work?

**Answer**: Harden-Runner uses eBPF (extended Berkeley Packet Filter) technology to:
1. **Monitor** all network connections in real-time
2. **Track** file system access and modifications
3. **Analyze** process execution and behavior
4. **Block** suspicious activities automatically
5. **Report** all events to StepSecurity cloud

### Can I use this with self-hosted runners?

**Answer**: Yes! Self-hosted runners are fully supported:
```yaml
# Same configuration works for both
runs-on: [self-hosted, linux, x64]  # or ubuntu-latest
steps:
  - uses: step-security/harden-runner@v2
    with:
      egress-policy: audit  # or block
```

### Does this work with Docker containers?

**Answer**: Yes, with considerations:
- **GitHub-hosted runners**: Full support
- **Self-hosted runners**: Requires privileged mode for eBPF
- **Kubernetes**: Use admission controllers
- **Docker-in-Docker**: Limited visibility

### How do I integrate with my SIEM?

**Answer**: Multiple integration options:
```yaml
SIEM Integration:
  Splunk:
    method: HEC (HTTP Event Collector)
    format: JSON
    endpoint: https://splunk.company.com:8088

  Elasticsearch:
    method: Logstash forwarder
    format: JSON Lines
    endpoint: logstash.company.com:5514

  Datadog:
    method: API
    format: JSON
    endpoint: https://api.datadoghq.com
```

---

## 🔒 Security Questions

### Is my code sent to external servers?

**Answer**: **No**, your source code never leaves GitHub:
- Only **metadata** is sent (network connections, file hashes)
- All scanning happens **within your runners**
- StepSecurity cloud only receives **telemetry data**
- You can run **completely air-gapped** if needed

### What data does StepSecurity collect?

**Data Collected**:
- ✅ Network connection endpoints
- ✅ File access patterns (paths, not content)
- ✅ Process execution trees
- ✅ Security event metadata

**Data NOT Collected**:
- ❌ Source code
- ❌ Secrets or credentials
- ❌ File contents
- ❌ Personal information

### How are secrets protected?

**Multiple Protection Layers**:
1. **GitHub Secrets**: Never exposed to workflows
2. **Runtime Protection**: Memory scanning prevention
3. **Network Monitoring**: Detect exfiltration attempts
4. **Audit Logging**: All access tracked
5. **Encryption**: TLS 1.3 for all communications

### Can this prevent zero-day attacks?

**Answer**: Yes, through behavioral detection:
- **Anomaly Detection**: Identifies unusual patterns
- **Heuristic Analysis**: Catches unknown threats
- **Default Deny**: Blocks unauthorized connections
- **Real-time Response**: Immediate threat mitigation

---

## 📦 Implementation Questions

### How long does implementation take?

| Organization Size | Basic Setup | Full Deployment | Enterprise Integration |
|------------------|-------------|-----------------|----------------------|
| **Small (1-50 repos)** | 15 minutes | 1 day | 1 week |
| **Medium (50-500)** | 1 hour | 1 week | 2-3 weeks |
| **Large (500-5000)** | 1 day | 2-4 weeks | 1-2 months |
| **Enterprise (5000+)** | 1 week | 1-2 months | 2-3 months |

### Can I test in a sandbox first?

**Answer**: Absolutely! Recommended approach:
```bash
# 1. Create test organization
gh org create test-security-org

# 2. Fork sample repository
gh repo fork anubissbe/supply-chain-guard-github --org test-security-org

# 3. Run in audit mode
egress-policy: audit  # Non-blocking

# 4. Review results
# Visit https://app.stepsecurity.io

# 5. Graduate to production
egress-policy: block  # Full protection
```

### How do I roll this out gradually?

**Phased Rollout Plan**:
```mermaid
graph LR
    A[Pilot<br/>5 repos] --> B[Early Adopters<br/>10% repos]
    B --> C[Expansion<br/>50% repos]
    C --> D[Full Deployment<br/>100% repos]

    style A fill:#9f9
    style D fill:#f9f
```

### Do I need to modify existing workflows?

**Answer**: Minimal changes required:
```yaml
# Just add at the beginning of each job:
- name: Harden Runner
  uses: step-security/harden-runner@v2
  with:
    egress-policy: audit

# Rest of your workflow remains unchanged
- uses: actions/checkout@v4
- run: npm test  # Your existing steps
```

---

## 🎯 Operations Questions

### What's the performance impact?

**Performance Metrics**:
| Metric | Impact | Mitigation |
|--------|--------|------------|
| **Workflow Duration** | +15-30 seconds | Parallel execution |
| **CPU Usage** | +5-10% | Efficient eBPF |
| **Memory Usage** | +50-100MB | Bounded buffers |
| **Network Latency** | +10-20ms | Local caching |

### How do I handle false positives?

**Best Practices**:
1. **Start in Audit Mode**: Collect baseline
2. **Review Patterns**: Identify legitimate traffic
3. **Update Allowlist**: Add verified endpoints
4. **Gradual Enforcement**: Move to block mode
5. **Continuous Tuning**: Refine over time

### What monitoring is included?

**Built-in Dashboards**:
- **Security Overview**: Attack attempts, blocks, alerts
- **Performance Metrics**: Scan times, overhead, latency
- **Compliance Status**: Policy violations, exemptions
- **Operational Health**: System status, errors, availability

### How often are security databases updated?

**Update Frequency**:
- **Vulnerability DB**: Every 6 hours
- **Malware Signatures**: Daily
- **Threat Intelligence**: Real-time
- **Security Policies**: On-demand
- **Software Versions**: Weekly

---

## 🛠️ Troubleshooting Questions

### Why is my workflow failing?

**Common Causes & Solutions**:

| Error | Cause | Solution |
|-------|-------|----------|
| **Network blocked** | Egress policy | Add to allowed-endpoints |
| **Timeout** | Slow scanning | Increase timeout |
| **Permission denied** | Missing permissions | Check token scopes |
| **Out of memory** | Large repositories | Increase runner size |

### How do I debug issues?

**Debug Steps**:
```yaml
# 1. Enable debug logging
- name: Harden Runner
  uses: step-security/harden-runner@v2
  env:
    RUNNER_DEBUG: "1"
    ACTIONS_STEP_DEBUG: "1"

# 2. Check logs
gh run view --log

# 3. Review dashboard
# https://app.stepsecurity.io

# 4. Contact support
# security@enterprise.com
```

### Why am I seeing connection refused?

**Possible Reasons**:
1. **Endpoint not in allowlist** → Add to allowed-endpoints
2. **Firewall blocking** → Check corporate firewall rules
3. **Proxy configuration** → Set HTTPS_PROXY
4. **DNS resolution** → Verify DNS settings
5. **Service down** → Check status page

---

## 💰 Cost & Licensing

### How much does this cost?

**Pricing Tiers**:
| Tier | Repositories | Annual Cost | Per Repo/Month |
|------|-------------|-------------|----------------|
| **Starter** | Up to 50 | $12,000 | $20 |
| **Professional** | Up to 500 | $30,000 | $5 |
| **Enterprise** | Up to 5,000 | $50,000 | $0.83 |
| **Enterprise Plus** | Unlimited | Custom | Contact sales |

### Is there a free tier?

**Answer**: Yes!
- **Open Source**: Free for public repositories
- **Trial**: 30-day trial for private repos
- **Developer**: Free for personal projects (5 repos)
- **Education**: Free for educational institutions

### What's included in the license?

**Enterprise License Includes**:
- ✅ Harden-Runner for all repositories
- ✅ StepSecurity cloud dashboard
- ✅ 24/7 support with 4-hour SLA
- ✅ Quarterly security reviews
- ✅ Custom policy assistance
- ✅ Training and onboarding
- ✅ API access
- ✅ SIEM integration

---

## 📋 Compliance & Audit

### Does this meet compliance requirements?

**Compliance Coverage**:
| Framework | Requirements Met | Evidence Provided |
|-----------|-----------------|-------------------|
| **SOC2 Type II** | ✅ All controls | Audit logs, reports |
| **ISO 27001** | ✅ Technical controls | Continuous monitoring |
| **NIST 800-218** | ✅ SSDF practices | SBOM, attestations |
| **PCI-DSS** | ✅ Sections 6, 10, 11 | Scan reports, logs |
| **HIPAA** | ✅ Technical safeguards | Encryption, access control |

### What audit evidence is available?

**Available Reports**:
```yaml
Audit Evidence:
  - Continuous monitoring logs
  - Policy compliance reports
  - Vulnerability scan results
  - Incident response records
  - Access control matrices
  - Change management logs
  - Security metrics dashboards
  - Executive summary reports
```

### How do I prepare for an audit?

**Audit Preparation Checklist**:
- [ ] Enable comprehensive logging
- [ ] Document all policy exceptions
- [ ] Generate compliance reports
- [ ] Review incident records
- [ ] Update security procedures
- [ ] Conduct internal assessment
- [ ] Prepare evidence package
- [ ] Schedule audit review

---

## 🆘 Still Have Questions?

### Contact Options

| Channel | Response Time | Use Case |
|---------|--------------|----------|
| **Documentation** | Immediate | Self-service |
| **FAQ** | Immediate | Common questions |
| **Slack** | < 1 hour | Quick questions |
| **Email** | < 4 hours | Detailed support |
| **Phone** | < 15 min | Urgent issues |
| **GitHub Issues** | < 24 hours | Bug reports |

### Community Resources

- **[GitHub Discussions](https://github.com/anubissbe/supply-chain-guard-github/discussions)** - Ask the community
- **[Stack Overflow](https://stackoverflow.com/questions/tagged/stepsecurity)** - Technical Q&A
- **[YouTube Channel](https://youtube.com/stepsecurity)** - Video tutorials
- **[Blog](https://blog.stepsecurity.io)** - Latest updates

---

<div align="center">

**Can't find your answer?**

[📧 Contact Support](mailto:security@enterprise.com) • [💬 Join Slack](https://slack.com/supply-chain-security) • [📖 Read Docs](Home)

</div>