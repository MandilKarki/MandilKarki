# Mandil Karki — Selected Engineering Projects

**Agentic AI systems · AI security · Cybersecurity engineering**

Three projects exploring a common engineering challenge: how to make AI-assisted systems useful, observable, governed and testable. Each project focuses on a different layer of the problem, from agent runtime design to security operations.

## Relay — Agent Harness and AI Security Laboratory

**Status:** Deployed research laboratory | **[Public source](https://github.com/MandilKarki/SoCHarness)**

### Problem
Agent frameworks make it easy to build demonstrations, but comparing their execution semantics, safety boundaries and investigation quality requires a controlled environment with observable runs.

### Engineering approach
- Built an interactive reference architecture for twelve harness components and comparative research across eleven frameworks and eight runtime mechanisms.
- Designed bounded, case-scoped tool execution, human approval, session continuity and recorded execution traces.
- Implemented evidence-grounding checks that distinguish cited records, unseen citations and unsupported claims. The checks are explicitly limited rules, not a general-purpose fact checker.
- Developed a labelled scenario test ground that separates investigation evidence from answer keys and grades completed runs.
- Implemented AI asset inventory and machine-readable bill-of-materials functionality, alongside threat modelling and intelligence research.

```mermaid
flowchart LR
 A[Investigation request] --> B[Guarded agent runtime]
 B --> C[Case-scoped tools]
 C --> D[Synthetic evidence]
 D --> B
 B --> E[Evidence citations and trace]
 E --> F[Grounding and scenario evaluation]
 B --> G[Human approval boundary]
```

### Evidence and limitations
Ten labelled synthetic scenarios provide a repeatable sanity check. They are not a statistically representative accuracy benchmark. Framework documentation and adapter availability do not imply that every framework has been live-verified. The deployed application is authentication-protected; the public repository is the primary reviewer entry point.

---

## Fusion — Unified Security Operations Research Platform

**Status:** Working simulation-based engineering project | **Source:** Private

### Problem
Security telemetry is fragmented across identity, endpoints, network, email, cloud and data protection systems. Investigation quality depends on connecting signals, retaining evidence provenance and governing response decisions.

### Engineering approach
- Designed a modular pipeline covering thirteen simulated security sensor sources, normalization, entity resolution, enrichment, detection and incident correlation.
- Implemented deterministic decision logic and domain-specific investigation agents, with optional language models used for explanation and assistance rather than authoritative response decisions.
- Added durable job processing with persisted state, restart recovery, retry and backoff, worker supervision, cancellation and approval waits.
- Implemented a policy-controlled response architecture with reversible operations, human approval, protected asset boundaries, shadow mode and audit logging.
- Developed read-only MCP tools, threat-informed response references and a React/TypeScript investigation console.
- Established evaluation gates that distinguish regression thresholds from non-negotiable safety checks.

```mermaid
flowchart LR
 A[Simulated security sensors] --> B[Normalize and resolve]
 B --> C[Detect and enrich]
 C --> D[Correlate incidents]
 D --> E[Investigation agents]
 E --> F[Deterministic decision]
 F --> G[Policy and approval]
 G --> H[Simulated response]
 H --> I[Audit and evaluation]
 E --> J[Optional LLM explanation]
```

### Evidence and limitations
The repository documents stateful simulation, vendor-shaped connector abstractions and synthetic evaluations. Vendor mappings are not validated against live enterprise tenants. The project is not an enterprise production deployment. Future architecture proposals are research plans rather than shipped capabilities.

---

## MandilOS — Model-Independent Agent Control Plane

**Status:** Deployed proof of concept | **Source:** Private

### Problem
Agentic applications often combine business logic, runtime orchestration, model integration and access control in ways that make them difficult to extend, evaluate or govern.

### Engineering approach
- Designed framework-neutral contracts and a centralized control plane that assembles identity, policy, memory, tools, budgets, approval and observability before handing execution to a replaceable runtime.
- Implemented declarative domain packs and a shared typed observation model; generated tool schemas and validation from domain declarations.
- Classified tools by their effects and applied policy, approval and auditing consistently across domains.
- Developed a pluggable model gateway, deterministic mock provider and two working runtime approaches.
- Built a Python API with streaming, approvals and traceability, plus offline evaluation of both model capability and harness containment.

```mermaid
flowchart LR
 A[Request] --> B[Control plane]
 B --> C[Policy and budget]
 C --> D[Runtime]
 D --> E[Model gateway]
 D --> F[Generated tools]
 F --> G[Approval and validation]
 G --> H[Typed observations]
 B --> I[Audit and traces]
 D --> I
```

### Evidence and limitations
The evaluation dataset contains 24 labelled cases. The repository records an experiment comparing generated and generic tool surfaces: 26 versus 9 offered tools, and 2,745 versus 1,250 tool-schema tokens. These are repository-reported experiment results, not independently rerun measurements or production benchmarks. An additional SDK adapter is documented as unverified. The deployed proof of concept is private; a synthetic-data demo would be the appropriate public artifact.

---

## Engineering atlases

Interactive references and technical research accompany the project ecosystem, covering security operations architectures, agent harness design, threat-informed defense and AI assurance. The Relay documentation and Fusion repository document these resources; public editions should be released only after source, licensing, ownership and confidentiality review.

## Technical research and manuscripts

Independent, AI-assisted working manuscripts under author review. These are unpublished drafts, not peer-reviewed publications. Public manuscript and citation links will be added after verification and authorized release.

| Manuscript | Research focus | Related engineering work |
|---|---|---|
| *Agent Harnesses: The Mycelium of Agentic Systems* | Runtime design, orchestration, memory, tool interfaces and evaluation | [Relay / SoCHarness](https://github.com/MandilKarki/SoCHarness), [MandilOS](#mandilos--model-independent-agent-control-plane) |
| *Agentic Cybersecurity: Architectures, Attacks, Autonomous Defense, and Continuous Assurance* | Agent security boundaries, defensive architectures, evaluation and assurance | [Fusion](#fusion--unified-security-operations-research-platform), [Relay](#relay--agent-harness-and-ai-security-laboratory) |
| *Data Security: From Information Flow to Agentic Privacy* | Information-flow security, DLP, privacy engineering and data-security governance | Enterprise data security and security automation |
| *J-Lens and J-Space: Reading, Testing, and Auditing Model Representations* | Model interpretability, representation analysis and audit methodology | Applied AI research and evaluation |

Publication records will distinguish reproducible experiments, research synthesis, proposed methods and unverified hypotheses. No employer endorsement or peer-review status is implied.

## Technical themes

- Agent harness engineering and runtime abstraction
- Stateful orchestration and durable execution
- MCP, bounded tool surfaces and evidence grounding
- Policy enforcement, human approval and auditability
- Synthetic evaluations, regression gates and security assurance
- Enterprise security telemetry and investigation architecture

## Links

- [GitHub profile](https://github.com/MandilKarki)
- [Relay public repository](https://github.com/MandilKarki/SoCHarness)

Private projects can be demonstrated through sanitized walkthroughs and synthetic-data examples. No private datasets or operational credentials are included.
