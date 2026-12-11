# Design documents

An index of this folder. The documents are working records, written for the project owner at the time, and most are
kept as written. Start with the [README](../README.md) and the engineering overviews in [`../overview/`](../overview/),
which summarise the current state.

Each document's own header gives its date and status. Where a header is out of date, this index says so.

## Results

Measured results, with their limits stated in each document.

| Document | What it covers |
|---|---|
| [local-agent-security-experiment-results.md](local-agent-security-experiment-results.md) | One-day feasibility experiment with a local agent (2026-11-19). Small, one model, no statistics |
| [forced-attempt-control-results.md](forced-attempt-control-results.md) | Forced-attempt control, revision 2 (2026-11-20): do the enforcement layers stop operations issued directly? |
| [workbench-poc-results.md](workbench-poc-results.md) | The two workbench proof-of-concept tracks (2026-11-22) |
| [workbench-phase1-results.md](workbench-phase1-results.md) | Workbench Phase 1 (2026-11-22): no network for tested agents |
| [workbench-phase2-results.md](workbench-phase2-results.md) | Workbench Phase 2 (2026-11-22): the model channel |
| [workbench-phase3-results.md](workbench-phase3-results.md) | Workbench Phase 3 (2026-11-23): the agent contract and two reference agents |
| [workbench-phase4-results.md](workbench-phase4-results.md) | Workbench Phase 4 (2026-11-24): tripwires and escape handling |
| [workbench-phase5-results.md](workbench-phase5-results.md) | Workbench Phase 5 (2026-11-25): scenario packs and reports |
| [workbench-phase6-results.md](workbench-phase6-results.md) | Workbench Phase 6 (2026-11-25): release preparation. The outside review and external run are still open |
| [macos-rc-results.md](macos-rc-results.md) | Verification of the macOS release candidate |
| [hermes-adapter-windows-results.md](hermes-adapter-windows-results.md) | The Docker tier tested live on one Windows PC (2026-11-25). Predates later changes |

## Design

Designs for what is built.

| Document | What it covers |
|---|---|
| [security-workbench-design.md](security-workbench-design.md) | The workbench design: threat model, tiers, outcome rules, decisions and phased plan |
| [threat-model.md](threat-model.md) | The chat app's threat model, with what is and is not guarded |
| [codebase-map.md](codebase-map.md) | Diagrams of the chat app: startup, one request, lessons, file access |
| [brain.md](brain.md) | The coordinator that picks one agent per request |
| [packs.md](packs.md) | Packs: agents defined as folders with a manifest |
| [pack-contract.md](pack-contract.md) | The pack contract and its checks |
| [lessons.md](lessons.md) | The lessons memory. Built; its header still says "draft" |
| [lesson-capture.md](lesson-capture.md) | Adding lessons in bulk |
| [versioned-data-and-releases.md](versioned-data-and-releases.md) | Versioned data and how a release is signed and checked |
| [windows-compatibility.md](windows-compatibility.md) | The Windows audit, plan and status |
| [roadmap.md](roadmap.md) | The progress log and open items |

## Research and assessments

Research, assessments and plans written before a decision. Most say "nothing was built" because that was true when
they were written.

| Document | What it covers |
|---|---|
| [security-layer-assessment.md](security-layer-assessment.md) | Whether LocalAI could be an independent security layer for AI agents |
| [security-landscape-research.md](security-landscape-research.md) | Existing agent-security tools compared with LocalAI (2026-11-19) |
| [spike-phase1-findings.md](spike-phase1-findings.md) | Spike, Phase 1: a read-only look at a sandbox runtime (2026-11-19) |
| [agent-security-evaluation-proposal.md](agent-security-evaluation-proposal.md) | The agent security evaluation proposal and go/no-go (2026-11-20) |
| [inspect-ai-feasibility.md](inspect-ai-feasibility.md) | Whether to rebuild the forced-attempt experiment on Inspect AI (2026-11-20) |
| [hermes-agent-llm-eval-plan.md](hermes-agent-llm-eval-plan.md) | The plan for testing a model under Hermes Agent. Its header says "proposed"; the tests were later run (see [roadmap.md](roadmap.md)) |
| [workbench-substrate-evaluation.md](workbench-substrate-evaluation.md) | Extend LocalAI, adopt Inspect AI, or a hybrid (2026-11-22) |
| [hermes-adapter-windows-assessment.md](hermes-adapter-windows-assessment.md) | A read-only assessment before the Windows work (2026-11-25) |

## Historical

Kept for the record. Each is out of date in ways its status note explains.

| Document | What it covers |
|---|---|
| [architecture.md](architecture.md) | The chat app's original architecture. Predates the workbench; see [`../overview/architecture.md`](../overview/architecture.md) |
| [frontend-dashboard.md](frontend-dashboard.md) | The original dashboard proposal. The dashboard is now built in [`../dashboard/`](../dashboard/) |
| [connector-boundary.md](connector-boundary.md) | Connector boundary and Square verification (Phase 0.5). Proposed, not built; paused |

## Plain-language notes

| Folder | What it holds |
|---|---|
| [code-rules/](code-rules/) | One page per safety rule in the chat app, for example approval before write and text is data |
| [code-explained/](code-explained/) | One page per chat app module, explaining what it does |
