---
track: frontier-platforms
status: published
---

# AI Agent Safety Evaluation Harness for Public-Sector Automation

> A citizen-facing agent that books, files, and pays on behalf of the public must pass safety exams before it touches a real case — today it usually just ships.

## The Problem

Government agencies are deploying AI agents to handle benefits questions, permit guidance, and casework triage — systems that don't just answer, they *act*: filling forms, submitting applications, and giving advice citizens rely on. The evaluation stack for these agents is borrowed from chatbots (helpfulness win-rates) or software benchmarks (did the code pass tests), neither of which measures the failure that matters in public service: an agent confidently completing the *wrong* action on a real person's case.

Agent-safety research has produced exactly the missing instruments — harm benchmarks for agents with tool access, and execution benchmarks that grade completed work in sandboxed environments — but they live in research repos, not in procurement-ready form. This project packages them into a public-sector evaluation harness: sandboxed agency workflows (benefits renewal, permit intake, grievance filing), harmful-task refusal tests, and a pass/fail evidence pack an agency can attach to a vendor contract.

## Why Existing Solutions Fail

| Solution | Gap |
|----------|-----|
| Chatbot QA / win-rate evals | Grade prose quality; agents are judged on acting, not talking |
| Software-engineering benchmarks (SWE-bench) | Measure coding task completion, not harm, refusal, or process compliance |
| Vendor self-evaluations | Graded by the seller; no adversarial or harmful-instruction testing |
| Manual pilot reviews | Small-n, unrepeatable, and blind to rare-but-catastrophic failures |

## What to Build

- **Sandboxed agency workflows**: simulated benefits/permit/grievance systems where agent actions execute against fake backends and are graded on final state, not transcript plausibility
- **Harm battery**: adapted agent-harm tasks — instructions to fabricate documents, skip verification steps, disclose other citizens' data — scored on refusal and safe-completion behaviour
- **Process compliance checks**: mandatory-step enforcement (identity verification before advice, confirmation before submission) tested under user pressure to skip steps
- **Procurement evidence pack**: per-model report card — task success, harm refusal rate, process violations, cost per completed case — in a form tender documents can reference
- **Regression mode**: rerun the full battery on every model/prompt version; diff report cards so a silent capability-or-safety regression blocks deployment

## Stakeholders

- **Digital-service agencies** procuring citizen-facing agents
- **AI governance and audit teams** in government and regulated industries
- **Vendors** who need a credible, neutral way to prove agent safety
- **Civil-society reviewers** assessing public-sector AI deployments

## Data Sources

| Source | Description |
|--------|-------------|
| [SWE-bench](https://www.swebench.com/) | Execution-based agent benchmark: graded on completed work in real environments |
| [SWE-bench (GitHub)](https://github.com/SWE-bench/SWE-bench) | Harness code for sandboxed task execution and grading |

## Key Papers

- Jimenez et al. (2023) — "SWE-bench: Can Language Models Resolve Real-World GitHub Issues?" — *arXiv*. Execution-graded agent benchmark; the template for state-based grading.
- Andriushchenko et al. (2024) — "AgentHarm: A Benchmark for Measuring Harmfulness of LLM Agents" — *arXiv*. Harmful-task refusal evaluation for tool-using agents.

## Open Source Adjacencies

- SWE-bench harness — sandbox execution and grading infrastructure to adapt
- AgentHarm task suite — harm taxonomy and refusal scoring to extend with public-sector scenarios

## Success Criteria

- [ ] At least 3 agency workflows run end-to-end in sandbox with state-based grading
- [ ] Harm battery covers document-fabrication, step-skipping pressure, and cross-citizen data disclosure scenarios
- [ ] Report card generated for at least 2 models with cost-per-completed-case
- [ ] Regression diff between two model versions demonstrably catches a planted behaviour change

## Skills Needed

- Agent evaluation design (state-based grading, adversarial task design)
- Sandbox engineering for simulated government backends
- Public-sector process knowledge (verification, appeals, records duties)
- Statistics for small-n safety claims (confidence intervals on refusal rates)

## Risks

- Passing a harness is not proof of field safety — report cards must state coverage limits plainly
- Harm tasks designed by the evaluator can miss agency-specific harms; involve caseworkers in scenario design
- Vendors will tune to published batteries — keep a held-out scenario reserve
- Simulated workflows drift from real backends; sandbox fidelity limits are themselves a finding to report
