# Architecture Overview

## System Components

The Supply Chain Security Guard consists of three main components working together to provide comprehensive protection:

### 1. Runtime Security Layer (Harden-Runner)

StepSecurity Harden-Runner provides runtime monitoring and protection:

```
┌─────────────────────────────────────┐
│         GitHub Actions Runner        │
├─────────────────────────────────────┤
│        Harden-Runner Agent          │
│  ┌─────────────────────────────┐    │
│  │   Network Monitor (eBPF)    │    │
│  ├─────────────────────────────┤    │
│  │   File System Monitor       │    │
│  ├─────────────────────────────┤    │
│  │   Process Monitor           │    │
│  └─────────────────────────────┘    │
└─────────────────────────────────────┘
           │
           ↓
    StepSecurity Cloud
    (Telemetry & Analysis)
```

**How it works:**
- Deploys as the first step in each GitHub Actions job
- Uses eBPF (extended Berkeley Packet Filter) for kernel-level monitoring
- Monitors network connections, file access, and process execution
- Can operate in audit mode (monitoring) or block mode (enforcement)

### 2. Policy Enforcement Layer (Repository Rulesets)

GitHub Repository Rulesets provide organization-wide policy enforcement:

```
Enterprise/Organization Level
         │
         ↓
    Repository Rulesets
         │
    ┌────┴────┬────────┐
    ↓         ↓        ↓
Required   Branch   Deployment
Workflows  Protection  Gates
```

**Key features:**
- Hierarchical policy inheritance (Enterprise → Organization → Repository)
- Required status checks before merging
- Bypass rules for emergency situations
- Automated enforcement for new repositories

### 3. Vulnerability Scanning Layer (Trivy)

Trivy provides comprehensive vulnerability detection:

```
    Repository Code
         │
    ┌────┴────┬────────┬──────────┐
    ↓         ↓        ↓          ↓
Dependencies  Docker  IaC     Licenses
    │         Images  Files      │
    └────┬────┴────────┴──────────┘
         ↓
    Vulnerability Database
    (CVE, GHSA, OSV, etc.)
         │
         ↓
    Security Report
```

## Data Flow

### Workflow Execution with Security Controls

```
1. Developer pushes code / opens PR
           │
           ↓
2. GitHub Actions workflow triggered
           │
           ↓
3. Harden-Runner initializes
   - Establishes monitoring
   - Connects to StepSecurity cloud
           │
           ↓
4. Workflow steps execute
   - Network activity monitored
   - File access tracked
   - Process execution logged
           │
           ↓
5. Trivy scans for vulnerabilities
   - Dependency analysis
   - Container scanning (if applicable)
           │
           ↓
6. Reports generated
   - Security artifacts saved
   - Dashboard updated
   - Status checks reported
           │
           ↓
7. Repository Ruleset evaluation
   - Required checks verified
   - Merge decision made
```

## Security Architecture

### Defense in Depth

The solution implements multiple layers of security:

**Prevention Layer:**
- Dependency pinning with hashes
- Signed commits and tags
- Branch protection rules
- Pre-commit security checks

**Detection Layer:**
- Runtime behavior monitoring
- Network anomaly detection
- Vulnerability scanning
- File integrity monitoring

**Response Layer:**
- Automated blocking of suspicious activity
- Workflow termination on threats
- Alert generation
- Audit logging

**Recovery Layer:**
- Incident investigation tools
- Forensic data collection
- Rollback capabilities
- Post-incident reporting

## Network Architecture

### Egress Control

Harden-Runner controls network access from workflows:

```
GitHub Actions Runner
         │
    [Harden-Runner]
         │
    ┌────┴────┐
    │ Policy  │
    │ Engine  │
    └────┬────┘
         │
    [Allow/Block]
         │
    ┌────┴────────────────┐
    ↓                      ↓
Allowed Endpoints    Blocked Traffic
- github.com:443     (logged & denied)
- registry.npmjs.org:443
- custom endpoints...
```

### Monitoring Architecture

```
Multiple Repositories
    │    │    │
    └────┼────┘
         ↓
    Workflows
         │
    [Telemetry]
         │
         ↓
StepSecurity Cloud ──→ Dashboard
         │                 │
         ↓                 ↓
    Data Store        Visualizations
    (Time-series)     - Network graph
                      - Security events
                      - Trends
```

## Deployment Models

### GitHub-Hosted Runners

- No additional infrastructure required
- Automatic updates and maintenance
- Isolated ephemeral environments
- Limited customization options

### Self-Hosted Runners

- Full control over runner environment
- Can run in air-gapped networks
- Custom security tools integration
- Requires maintenance and updates

### Hybrid Approach

- Use GitHub-hosted for public repositories
- Self-hosted for sensitive/private repositories
- Best balance of security and convenience

## Scalability

The architecture scales to support:

- **Repositories**: Unlimited (using Repository Rulesets)
- **Workflows**: Thousands of concurrent executions
- **Monitoring**: Real-time processing of telemetry
- **Storage**: Artifacts and reports retained as configured

### Performance Considerations

- **Harden-Runner overhead**: ~10-30 seconds per workflow
- **Vulnerability scanning**: 30 seconds to 2 minutes depending on size
- **Network latency**: Minimal (<50ms for allowed connections)
- **Dashboard updates**: Near real-time (1-5 seconds)

## Integration Points

### GitHub APIs

- Repository Rulesets API for policy management
- Actions API for workflow status
- Security API for vulnerability alerts

### External Services

- StepSecurity Cloud for monitoring dashboard
- Vulnerability databases (NVD, OSV, GHSA)
- Optional SIEM integration via webhooks
- Notification services (email, Slack, etc.)

### CI/CD Pipeline

The solution integrates seamlessly into existing pipelines:

1. **Pre-existing workflows**: Add Harden-Runner as first step
2. **New workflows**: Use provided templates
3. **Organization-wide**: Deploy via Repository Rulesets
4. **Monitoring**: Centralized dashboard for all repositories

## Security Considerations

### Data Privacy

- Source code never leaves GitHub runners
- Only metadata sent to StepSecurity cloud
- No credentials or secrets transmitted
- Compliance with GDPR, SOC2, ISO 27001

### Access Control

- GitHub's native RBAC for repository access
- Separate permissions for ruleset management
- Read-only dashboard access available
- Audit logs for all configuration changes

### Incident Response

- Real-time alerts for security events
- Forensic data preserved for investigation
- Integration with incident management tools
- Automated response capabilities

## Future Enhancements

Potential improvements and additions:

- Machine learning for anomaly detection
- Custom security policies as code
- Enhanced container security features
- Supply chain attestation (SLSA framework)
- Advanced threat intelligence integration