
<!-- ===================================================== -->
<!-- ENTERPRISE PLATFORM MESH | ENGINEERING PORTFOLIO       -->
<!-- ===================================================== -->

<p align="center">
  <img
    src="https://capsule-render.vercel.app/api?type=rect&height=230&color=0:020617,35:123B65,70:075985,100:0891B2&text=ENTERPRISE%20PLATFORM%20MESH&fontSize=36&fontColor=FFFFFF&fontAlignY=40&desc=CLOUD%20PLATFORM%20ENGINEERING%20%7C%20DEVSECOPS%20%7C%20ZERO%20TRUST&descAlignY=63&descSize=13&animation=fadeIn"
    width="100%"
    alt="Enterprise Platform Mesh engineering banner"
  />
</p>

<h1 align="center">Enterprise Platform Mesh</h1>

<p align="center">
  <strong>Cloud Infrastructure • Platform Engineering • DevSecOps • Cloud Security</strong>
</p>

<p align="center">
  <a href="https://github.com/kunalnios44-ctrl/enterprise-platform-mesh/actions/workflows/verify.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/kunalnios44-ctrl/enterprise-platform-mesh/verify.yml?branch=main&style=for-the-badge&label=VERIFY%20CI" alt="Verify CI status">
  </a>
  <a href="https://github.com/kunalnios44-ctrl/enterprise-platform-mesh/commits/main">
    <img src="https://img.shields.io/github/last-commit/kunalnios44-ctrl/enterprise-platform-mesh?style=for-the-badge" alt="Last commit">
  </a>
  <a href="https://github.com/kunalnios44-ctrl/enterprise-platform-mesh">
    <img src="https://img.shields.io/github/repo-size/kunalnios44-ctrl/enterprise-platform-mesh?style=for-the-badge" alt="Repository size">
  </a>
  <a href="https://github.com/kunalnios44-ctrl/enterprise-platform-mesh">
    <img src="https://img.shields.io/badge/PROJECT-OPEN%20SOURCE-16A34A?style=for-the-badge" alt="Open source">
  </a>
</p>

<p align="center">
  <a href="https://github.com/kunalnios44-ctrl/enterprise-platform-mesh/actions">
    <img src="https://img.shields.io/badge/LIVE-CI%2FCD%20EVIDENCE-2563EB?style=for-the-badge&logo=githubactions&logoColor=white" alt="CI CD evidence">
  </a>
  <a href="https://github.com/kunalnios44-ctrl/enterprise-platform-mesh/tree/main/docs">
    <img src="https://img.shields.io/badge/ARCHITECTURE-19%20ADRs-7C3AED?style=for-the-badge" alt="Architecture decisions">
  </a>
  <a href="https://github.com/kunalnios44-ctrl/enterprise-platform-mesh/tree/main/infra">
    <img src="https://img.shields.io/badge/IaC-TERRAFORM-7C3AED?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform">
  </a>
</p>

<p align="center">
  <a href="https://github.com/kunalnios44-ctrl/enterprise-platform-mesh">Repository</a> •
  <a href="https://github.com/kunalnios44-ctrl/enterprise-platform-mesh/actions">Live CI/CD</a> •
  <a href="https://github.com/kunalnios44-ctrl/enterprise-platform-mesh/tree/main/docs">Architecture</a> •
  <a href="https://github.com/kunalnios44-ctrl">GitHub Profile</a>
</p>

---

## 01. Engineering Overview

Enterprise Platform Mesh is an open-source platform engineering project focused on integrating cloud infrastructure, Kubernetes runtime controls, security enforcement, CI/CD automation, observability and operational resilience.

The project brings together:

- Kubernetes runtime guardrails and admission controls.
- Go-based platform agent and policy engine.
- Linux eBPF / Traffic Control network resilience.
- Zero Trust CI/CD and software supply-chain security.
- Terraform infrastructure automation and multi-cloud patterns.
- Container signing and GitOps-oriented delivery.
- Prometheus, Grafana and OpenTelemetry.
- Backup, disaster recovery and SLO verification.
- A security-focused FastAPI payment workload.

**Engineering objective:** Build an architecture where infrastructure, application workloads, security policies and operational verification work as connected engineering systems.

## 02. Live Engineering Evidence

Reviewers can independently inspect the implementation and verification evidence.

| Engineering evidence | Direct access |
|---|---|
| Complete source code | [Repository](https://github.com/kunalnios44-ctrl/enterprise-platform-mesh) |
| Automated CI/CD | [GitHub Actions](https://github.com/kunalnios44-ctrl/enterprise-platform-mesh/actions) |
| Main verification workflow | [verify.yml](https://github.com/kunalnios44-ctrl/enterprise-platform-mesh/actions/workflows/verify.yml) |
| Commit history | [Engineering history](https://github.com/kunalnios44-ctrl/enterprise-platform-mesh/commits/main) |
| Platform guardrails | [Source](https://github.com/kunalnios44-ctrl/enterprise-platform-mesh/tree/main/platform-guardrail) |
| Payment Core | [Application](https://github.com/kunalnios44-ctrl/enterprise-platform-mesh/tree/main/apps/payment-core) |
| Infrastructure | [Terraform / IaC](https://github.com/kunalnios44-ctrl/enterprise-platform-mesh/tree/main/infra) |
| Security controls | [Security](https://github.com/kunalnios44-ctrl/enterprise-platform-mesh/tree/main/security) |
| Linux eBPF | [BPF implementation](https://github.com/kunalnios44-ctrl/enterprise-platform-mesh/tree/main/bpf) |
| Observability | [Monitoring](https://github.com/kunalnios44-ctrl/enterprise-platform-mesh/tree/main/observability) |
| Disaster Recovery | [DR implementation](https://github.com/kunalnios44-ctrl/enterprise-platform-mesh/tree/main/dr-backup) |
| Architecture decisions | [19 ADRs](https://github.com/kunalnios44-ctrl/enterprise-platform-mesh/tree/main/docs) |

## 03. Platform Architecture

```mermaid
flowchart TD
    A["Developer / GitHub PR"] --> B["GitHub Actions CI/CD"]
    B --> C["Build and Test"]
    B --> D["Security Verification"]
    C --> E["Platform Guardrails"]
    D --> E

    E --> F["Go Policy Engine"]
    E --> G["OIDC / RBAC / IAM"]
    E --> H["Kubernetes Admission"]

    F --> I["Kubernetes Workloads"]
    G --> I
    H --> I

    I --> J["Go Platform Agent"]
    I --> K["Payment Core - FastAPI"]
    I --> L["Observability"]

    J --> M["Linux eBPF / TC"]
    L --> N["OpenTelemetry"]
    N --> O["Prometheus"]
    O --> P["Grafana"]

    Q["Terraform / Infrastructure"] --> R["Cloud Infrastructure Patterns"]
    R --> S["Backup / DR / SLO"]
    S --> T["Recovery Verification"]
```

The architecture separates the control plane, workload execution, security enforcement and operational monitoring.

## 04. Core Engineering Components

### 4.1 Platform Guardrails

Location: `platform-guardrail/`

- Go-based policy engine.
- Workload policy validation.
- Kubernetes runtime guardrails.
- Terraform verification.
- SLO evaluation.
- Configuration drift controls.
- Policy unit tests.
- Resilience verification.

### 4.2 Kubernetes Security

Location: `deploy/`

- Admission webhook.
- cert-manager TLS integration.
- Kubernetes runtime policies.
- ServiceAccount controls.
- Namespace security boundaries.
- OIDC and RBAC guardrails.
- Workload validation.

### 4.3 Zero Trust & Supply Chain

Location: `security/`

- Zero Trust CI gates.
- Container signing.
- Supply-chain attestations.
- Artifact integrity verification.
- Dependency security checks.
- Secretless authentication patterns.
- Least-privilege access.
- Admission policy enforcement.

### 4.4 Linux eBPF Network Resilience

Location: `bpf/chaos_tc.c`

- Linux Traffic Control.
- TC egress processing.
- IPv4 and TCP inspection.
- Destination-port policy.
- Controlled packet-drop behaviour.
- TCP control-flag protection.
- Policy statistics.

The eBPF implementation is designed for controlled network resilience testing and requires appropriate Linux environment validation.

### 4.5 Go Platform Agent

Location: `cmd/agent/`

- Go-based platform agent.
- Policy management.
- Runtime integration.
- Resilience controls.
- Platform verification.

### 4.6 Infrastructure as Code

Location: `infra/`

- Terraform and HCL.
- Infrastructure configuration.
- Multi-cloud infrastructure patterns.
- Plan verification.
- Policy validation.
- Configuration drift considerations.

### 4.7 Observability & SRE

Location: `observability/`

- Prometheus metrics.
- Grafana dashboards.
- OpenTelemetry Collector.
- Telemetry sampling guardrails.
- SLO verification.
- Operational monitoring.

### 4.8 Backup & Disaster Recovery

Location: `dr-backup/`

- Backup verification.
- Recovery objectives.
- Disaster recovery checks.
- Operational readiness.
- Recovery validation.

### 4.9 Payment Core Security

Location: `apps/payment-core/`

A security-focused FastAPI payment workload.

Implementation areas:

- API-key authentication.
- EU-region allowlist.
- IBAN Mod-97 validation.
- Monetary value handling.
- SQLite idempotency.
- Concurrent request testing.
- Pytest.
- Bandit.
- pip-audit.
- Docker non-root runtime.
- Container health checks.

This is an engineering prototype, not a production financial service.

---

## 05. CI/CD & Automated Verification

GitHub Actions provides the automated verification layer.

| Workflow | Purpose |
|---|---|
| `verify.yml` | Go build, vet and race-enabled tests |
| `ci-zero-trust-gate.yml` | Zero Trust verification |
| `backup-dr-verification.yml` | Backup and recovery checks |
| Payment Core DevSecOps | Application security testing |
| Container Signing / GitOps | Artifact integrity and delivery |
| Multi-Cloud Observability | Observability verification |

[**OPEN ALL LIVE WORKFLOW RUNS →**](https://github.com/kunalnios44-ctrl/enterprise-platform-mesh/actions)

### Verification lifecycle

```text
Source Code
    |
    v
Build
    |
    v
Unit Tests
    |
    v
Security Scanning
    |
    v
Policy Verification
    |
    v
Artifact Integrity
    |
    v
Deployment Controls
```

A green status represents successful execution of the configured workflow checks. Individual run logs provide the detailed evidence.

## 06. Technology Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,go,c,linux,docker,kubernetes,terraform,aws,azure,githubactions,prometheus,grafana" alt="Technology stack icons">
</p>

| Technology | Engineering role |
|---|---|
| Python | Automation and application testing |
| Go | Platform agent and policy engine |
| C | eBPF network processing |
| Linux | Networking and runtime |
| Docker | Containerization |
| Kubernetes | Workload orchestration |
| Terraform | Infrastructure as Code |
| AWS | Cloud infrastructure patterns |
| Azure | Cloud infrastructure patterns |
| GitHub Actions | CI/CD |
| Prometheus | Metrics |
| Grafana | Monitoring |
| OpenTelemetry | Telemetry |

## 07. Architecture Decision Records

**ADR-001 through ADR-019**

Architecture documentation captures engineering decisions around:

- Zero Trust supply-chain security.
- Disaster recovery and SLOs.
- CI artifact verification.
- Secretless authentication.
- Immutable artifacts.
- Progressive delivery and canary safety.
- Least-privilege IAM and RBAC.
- Configuration drift.
- Dependency hygiene.
- Failure isolation.
- Incident response.
- Telemetry and auditability.

[**EXPLORE ALL ARCHITECTURE DECISIONS →**](https://github.com/kunalnios44-ctrl/enterprise-platform-mesh/tree/main/docs)

## 08. Repository Structure

```text
enterprise-platform-mesh/
│
├── .github/
│   └── workflows/
│
├── apps/
│   └── payment-core/
│
├── bpf/
│   └── chaos_tc.c
│
├── cmd/
│   └── agent/
│
├── deploy/
│
├── docs/
│   └── ADR-001 ... ADR-019
│
├── dr-backup/
│
├── infra/
│
├── internal/
│   └── policy/
│
├── observability/
│
├── platform/
│
├── platform-guardrail/
│
├── security/
│
├── tools/
│
└── README.md
```

## 09. Engineering Principles

**Security by Design**

Security verification is part of the development and delivery lifecycle.

**Least Privilege**

Access and permissions should be restricted to required operations.

**Immutable Artifacts**

Build outputs should be identifiable and verifiable.

**Observable Systems**

Metrics and telemetry should support operational decisions.

**Verified Recovery**

A backup should not be considered reliable without recovery validation.

**Infrastructure as Code**

Infrastructure should be reproducible, reviewable and validated.

**Architecture Traceability**

Important decisions should be documented alongside implementation.

## 10. Current Development Status

Enterprise Platform Mesh is an actively developed engineering project.

The repository includes platform components, application workloads, security controls, infrastructure configuration, CI/CD workflows and architecture documentation.

Reviewers can independently examine:

- Source code and commit history.
- GitHub Actions execution logs.
- Go policy tests.
- Payment application tests.
- Terraform configuration.
- Kubernetes security manifests.
- Architecture Decision Records.

**Scope and limitations:** CI success does not independently prove production readiness, regulatory compliance, production-scale resilience or real multi-region availability. Those require environment-level testing and independent validation.

## 11. Engineering Areas Demonstrated

| Domain | Project evidence |
|---|---|
| Platform Engineering | Go agent and policy engine |
| Kubernetes | Runtime guardrails and admission |
| DevSecOps | Automated security verification |
| Cloud Infrastructure | Terraform and HCL |
| Linux Engineering | eBPF and Traffic Control |
| Supply Chain Security | Signing and attestations |
| SRE | Prometheus, Grafana and SLO |
| Resilience | Backup and recovery verification |
| Application Security | FastAPI Payment Core |

## 12. Project & Contact

<p align="center">
  <a href="https://github.com/kunalnios44-ctrl/enterprise-platform-mesh">
    <img src="https://img.shields.io/badge/EXPLORE-PROJECT-2563EB?style=for-the-badge&logo=github&logoColor=white" alt="Explore project">
  </a>
  <a href="https://github.com/kunalnios44-ctrl/enterprise-platform-mesh/actions">
    <img src="https://img.shields.io/badge/VIEW-LIVE%20CI%2FCD-16A34A?style=for-the-badge&logo=githubactions&logoColor=white" alt="View CI CD">
  </a>
</p>

<p align="center">
  <strong>Kunal Kashyap</strong>
  <br>
  Cloud Infrastructure • Platform Engineering • DevSecOps
  <br><br>
  <a href="https://github.com/kunalnios44-ctrl">GitHub Profile</a>
  <br>
  <a href="mailto:kunalnios44@gmail.com">kunalnios44@gmail.com</a>
</p>

<p align="center">
  <sub>Built through practical engineering, implementation, testing and continuous verification.</sub>
</p>
