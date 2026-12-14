# OpenWOP — Open Workflow Orchestration Protocol

**OpenWOP is an open, wire-level protocol for durable multi-agent workflow orchestration.** It standardizes how AI agents, deterministic tools, sub-workflows, and human reviewers coordinate within a single suspendable and replayable run, enabling independent workflow engines, SDKs, debuggers, and agent runtimes to interoperate over a common contract.

- **Repository:** [github.com/saisaran-m/open-workflow-Orchestration-Protocol](https://github.com/saisaran-m/open-workflow-Orchestration-Protocol)
- **Issues & Discussions:** [Issues](https://github.com/saisaran-m/open-workflow-Orchestration-Protocol/issues) | [Discussions](https://github.com/saisaran-m/open-workflow-Orchestration-Protocol/discussions)
- **Security Policy:** [SECURITY.md](./SECURITY.md) | [Report a Vulnerability](https://github.com/saisaran-m/open-workflow-Orchestration-Protocol/security/advisories/new)
- **License:** [Apache-2.0](./LICENSE) (code and tooling) and [CC BY 4.0](./LICENSE-DOCS) (specification prose and contracts)

---

## Protocol Architecture

OpenWOP separates client interaction, wire transport, runtime orchestration, state persistence, and external ecosystem integrations into cleanly bounded architectural layers.

```mermaid
flowchart TB
    subgraph Clients["Client Layer"]
        SDK["SDKs (TypeScript / Python / Go)"]
        CLI["CLI & Developer Tools"]
        UI["Human Review & App Surfaces"]
    end

    subgraph Wire["Wire & Discovery Layer (REST + SSE + Webhooks)"]
        DISC["GET /.well-known/openwop<br/>Capability Advertisement"]
        NEG["OpenWOP-Version: 2<br/>Idempotency-Key & Auth Lanes"]
        STRM["Closed Event Envelope<br/>SSE (Last-Event-ID), Poll, Signed Webhooks"]
    end

    subgraph Runtime["Orchestration Runtime"]
        RUNS["Run Lifecycle<br/>Create / Cancel / Resume / Fork"]
        INTR["Durable Interrupts<br/>Approval, Clarification, Refinement"]
        RPLY["Deterministic Replay & Branching<br/>Side-Effect Suppression"]
        MULTI["Multi-Agent Execution<br/>Orchestrators, Workers, Sub-Workflows"]
    end

    subgraph State["Persistence, Identity & Security"]
        LOG["Append-Only Event Log & Eras"]
        CRED["Tenant Isolation & credentialRef<br/>OAuth Connector Flows"]
        AUDIT["Sandbox Policy & Audit Integrity"]
    end

    subgraph Interop["Ecosystem Interop & Packs"]
        MCP["MCP Tool Catalog"]
        A2A["A2A Cross-Host Messaging"]
        PACKS["Signed Packs<br/>Nodes, Agents, Chains, Forms, Connections"]
    end

    Clients --> Wire
    Wire --> Runtime
    Runtime --> State
    Runtime --> Interop
```

### Architectural Boundaries

- **Discovery-first negotiation:** Clients inspect `GET /.well-known/openwop` with `OpenWOP-Version: 2` before invoking optional capabilities, ensuring hosts and clients agree on supported profiles without hard-coded assumptions.
- **Wire-level durability:** Long-running steps and human approvals suspend execution via structured interrupts (`waiting-approval`) and persist to an append-only event log rather than pinning worker processes.
- **Deterministic replay and fork:** Runs can be replayed or branched from any event boundary with recorded-fact re-emission and idempotent side-effect suppression.
- **Zero-secret workflow definitions:** Workflows reference credentials indirectly via `credentialRef`; secret resolution remains isolated within host boundaries.
- **Protocol scope separation:** OpenWOP governs workflow execution and run state; tool invocation contracts are delegated to MCP and cross-host agent messaging to A2A.

---

## Core Capabilities & RFC Reference

This repository houses the protocol governance records, compatibility rules, operational guides, and 136 foundational RFCs ([`RFCS/`](./RFCS/)).

| Capability | Architectural Guarantee | Reference |
| --- | --- | --- |
| **Capability Discovery** | Hosts advertise supported protocol versions and optional profiles via `/.well-known/openwop`. | [RFC 0088](./RFCS/0088-core-standard-profile.md) |
| **Durable Interrupts** | Human-in-the-loop approval, clarification, and deployment gates suspend and resume against persisted state. | [RFC 0051](./RFCS/0051-approval-deployment-gate-primitive.md) |
| **Replay & Fork** | Runs fork into `replay` or `branch` modes with declared nondeterminism handling and side-effect suppression. | [RFC 0041](./RFCS/0041-multi-agent-replay-under-nondeterminism.md) |
| **Multi-Agent Execution** | Orchestrators, workers, fan-out/join sub-workflows, and reasoning events share unified causal tracking. | [RFC 0037](./RFCS/0037-multi-agent-execution-model.md), [RFC 0118](./RFCS/0118-parallel-subworkflow-fan-out-and-join.md) |
| **Idempotency & Webhooks** | `Idempotency-Key` request deduplication, signed webhook delivery, and replay protection. | [RFC 0093](./RFCS/0093-protocol-hardening-webhooks-tokens-idempotency.md) |
| **Identity & Credentials** | Tenant-workspace-principal isolation, host-managed credentials, and OAuth connector flows. | [RFC 0046](./RFCS/0046-host-credentials-capability.md), [RFC 0047](./RFCS/0047-host-oauth-connector-flows.md), [RFC 0048](./RFCS/0048-tenant-workspace-principal-identity-model.md) |
| **Extensibility Packs** | Signed, versioned bundles for agents, workflow chains, connections, and UI/form surfaces. | [RFC 0003](./RFCS/0003-agent-packs.md), [RFC 0013](./RFCS/0013-workflow-chain-packs.md) |
| **Cross-Host Interop** | Async durable A2A tasks alongside MCP tool integration. | [RFC 0100](./RFCS/0100-async-durable-a2a-tasks.md) |
| **Conformance Certification** | Mechanical verification via witness classes and signed certification bundles. | [RFC 0089](./RFCS/0089-conformance-certification-bundle.md) |

---

## Repository Structure

| Path | Description |
| --- | --- |
| [`RFCS/`](./RFCS/) | Architecture proposals and specifications (`0000-template.md` through `0135-workflow-chain-internal-visibility.md`). |
| [`QUICKSTART-10MIN.md`](./QUICKSTART-10MIN.md) | Rapid walkthrough covering a v2 host, `curl`, TypeScript SDK, and SSE streaming. |
| [`QUICKSTART.md`](./QUICKSTART.md) | End-to-end v2 walkthrough: discovery, auth, runs, webhooks, replay, packs, and conformance. |
| [`INTEROP-MATRIX.md`](./INTEROP-MATRIX.md) | Recorded conformance results across reference host implementations. |
| [`COMPATIBILITY.md`](./COMPATIBILITY.md) | Compatibility rules governing additive changes, safety fixes, and major bumps. |
| [`GOVERNANCE.md`](./GOVERNANCE.md) | Specification change process, decision rules, and project stewardship. |
| [`MAINTAINERS.md`](./MAINTAINERS.md) | Maintainer roster and review responsibilities. |
| [`SECURITY.md`](./SECURITY.md) | Vulnerability disclosure policy, response SLAs, and threat model index. |
| [`ROADMAP.md`](./ROADMAP.md) | Protocol milestones, standardization gates, and research references. |
| [`CONTRIBUTING.md`](./CONTRIBUTING.md) | Contribution guidelines, DCO sign-off requirements, and local verification checks. |
| [`PUBLISHING.md`](./PUBLISHING.md) | Release and package publishing procedures. |
| [`CHANGELOG.md`](./CHANGELOG.md) | Version history and release notes. |
| [`package.json`](./package.json) | Corpus metadata and validation scripts. |
| [`context7.json`](./context7.json) | Context7 indexing configuration and integration rules. |

---

## Quickstart & Conformance Tooling

Published protocol packages (2.x line):

- **Conformance Suite:** `@openwop/openwop-conformance` and `@openwop/spec-artifacts` (npm)
- **Client SDKs:** `@openwop/openwop` (TypeScript/npm), `openwop-client` (Python/PyPI), `github.com/openwop/openwop-sdks/go/v2` (Go)

Validate a host implementation against the v2 conformance suite:

```bash
npm install --legacy-peer-deps @openwop/openwop-conformance @openwop/spec-artifacts
OPENWOP_BASE_URL=https://your-host.example npx openwop-conformance --target-major 2
```

For step-by-step setup, see [`QUICKSTART-10MIN.md`](./QUICKSTART-10MIN.md) and [`QUICKSTART.md`](./QUICKSTART.md).

---

## Ecosystem Repositories

- **This Repository:** [saisaran-m/open-workflow-Orchestration-Protocol](https://github.com/saisaran-m/open-workflow-Orchestration-Protocol)
- **Client SDKs:** [openwop/openwop-sdks](https://github.com/openwop/openwop-sdks) (TypeScript, Python, Go)
- **Example & Reference Hosts:** [openwop/openwop-examples](https://github.com/openwop/openwop-examples)
- **Reference App:** [openwop/openwop-app](https://github.com/openwop/openwop-app)
- **Pack Registry:** [openwop/openwop-registry](https://github.com/openwop/openwop-registry)
- **CLI:** [openwop/openwop-cli](https://github.com/openwop/openwop-cli)

---

## Governance & Contributing

- Protocol proposals follow the process defined in [`RFCS/0001-rfc-process.md`](./RFCS/0001-rfc-process.md).
- Contribution workflow and DCO requirements are documented in [`CONTRIBUTING.md`](./CONTRIBUTING.md) and [`GOVERNANCE.md`](./GOVERNANCE.md).
- Please follow [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md) in all repository interactions.
- Report bugs or specification questions via [GitHub Issues](https://github.com/saisaran-m/open-workflow-Orchestration-Protocol/issues).

---

## License

This repository uses a dual open-licensing model (see [`NOTICE`](./NOTICE)):

- **Code, tooling, and scripts:** [Apache License 2.0](./LICENSE)
- **Specification prose, schemas, and fixtures:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](./LICENSE-DOCS)

Original copyright 2026 David Tufts and openwop contributors; repository modifications and distribution copyright 2026 [saisaran-m](https://github.com/saisaran-m).
