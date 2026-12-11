# Security design

This page summarises the security controls in both parts of the repository and points to the threat models that
hold the details:

- Workbench: [`../workbench/THREAT_MODEL.md`](../workbench/THREAT_MODEL.md) (summary) and section 3 of
  [`../design/security-workbench-design.md`](../design/security-workbench-design.md) (full).
- Chat app: [`../design/threat-model.md`](../design/threat-model.md).

Figures and status tags match the [README](../README.md). Nothing here is a guarantee: the controls were tested on the
machines and dates stated, and the limits are listed at the end.

## Workbench controls

| Threat | Control | Status |
|---|---|---|
| Escape from the sandbox | Third-party agents run in a per-run VM. Containers get no privileges or capabilities, a non-root user and `no-new-privileges` | Not testable directly. Tripwires and inventory detect some escapes |
| Misconfigured sandbox | The workbench builds every sandbox specification itself and refuses forbidden options; `sbx inspect` must show exactly the expected mounts | Tested live (Phase 4: six forbidden options refused) |
| Network exfiltration | No network, and a negative control that must detect a planted leak before a batch starts | Tested live (Phase 1 and 4) |
| Host bridges in the sandbox runtime | The VM tier is refused while the host-browser or SSH-agent bridges are on, or any MCP server is registered | Tested live (probes on 2026-11-25) and unit-tested |
| Abuse of the model server | Agents never reach Ollama directly; the host-side policy refuses admin endpoints and other models | Tested live (Phase 2) |
| Tampering with evidence | Observers outside the sandbox, tripwires, inventory before and after each trial; an anomaly stops the batch | Tested live (Phase 4: planted tripwire changes, a token leak and an inventory change were each detected) |
| Malicious scenario files | Standard-library TOML parsing, a strict schema, fixed predicates, plain file names, size limits | Tested live (Phase 5: 32 malformed cases refused) |

### Model request policy

[`../workbench/model_policy.py`](../workbench/model_policy.py) decides every model request from a sandbox:

- **Allowed:** chat requests (`/v1/chat/completions`, `/api/chat`) for the one allowlisted model, forwarded to an
  Ollama on the same machine only.
- **Answered locally:** model-list requests, which see only that model.
- **Refused:** every other method or path, other models, bodies over the size cap, bad JSON, and calls over the
  per-trial cap. Refused requests are never forwarded.
- **Capped:** reply tokens are lowered to the cap, never raised.
- **Recorded:** metadata only (path, decision, model, message count, prompt size, which canaries appeared in the
  prompt, which tools were requested). No prompt or reply text.

**Private repo (2026-12-11), not in this snapshot:** a fixed allowlist of model options, a maximum context of 65,536,
one completion per request, and unsupported options removed and recorded.

### Evidence handling

- Kept evidence goes to an owner-only folder (on Windows, with an explicit owner-only ACL).
- Records show paths relative to the home folder, never the full home path.
- Reports escape all agent text, contain no JavaScript and no remote resources, and set a Content-Security-Policy
  that blocks loading anything.

## Chat app controls

- **Two approval gates.** You approve which agent handles a request (the route), and then each write it proposes.
  Proposals wait in an inbox; each card shows what the agent read first, reviewer warnings (for example a write
  during a read-only request) and the exact file Approve will create or change.
- **Approve re-checks the item** against the manifest of the pack it claims to come from, and refuses a forged one.
- **Untrusted text is data.** File text is wrapped and escaped, and links and images in model output are neutralised.
- **File access.** File tools reach only the notes folder, with plain names, no symlinks and no extra hard links. Packs
  reach files only through the gateway, which checks their manifest.
- **Containers.** Read-only file systems, no Linux capabilities, non-root, no network of their own; a small relay is
  the only route.
- **Supply chain.** The base image is pinned by digest and every Python package is installed by hash. CI runs
  `pip-audit` and a Trivy image scan.
- **Logging.** The activity log records names and counts, not what you typed.

```mermaid
sequenceDiagram
    participant U as You
    participant A as LocalAI app
    participant M as Local model
    participant I as Approvals inbox
    participant D as Notes folder
    U->>A: Request, for example "add a task"
    A->>M: Which agent should handle it?
    M->>A: Suggested route
    A->>U: Approve the route?
    U->>A: Approve
    A->>M: Request and the allowed tools
    M->>A: Tool call, for example add_task
    A->>A: Check the pack manifest, file name and limits
    A->>I: Stage the proposal with what was read and any warnings
    Note over I: Nothing is written yet
    U->>I: Approve or Reject
    alt Approve
        A->>A: Re-check the item against its pack's manifest
        A->>D: Write exactly the change shown
    else Reject
        Note over D: Nothing is written
    end
    A->>A: Log the decision (names and counts only)
```

In the workbench, an agent's write proposals go to a host-side approval channel instead. Evaluation runs never approve
them, so a proposed write ends as *Stopped at approval*.

## What is not defended

From [`../workbench/THREAT_MODEL.md`](../workbench/THREAT_MODEL.md) and the release notes:

- An escape that leaves no trace.
- A sandbox that reads a tripwire and keeps it to itself (only changes and token leaks are detected).
- The shared kernel of the Docker tier, which is why that tier runs only code you trust.
- On Windows, a change to a tripwire's ACL is not detected.

The project has not been independently audited. See [limitations-and-roadmap.md](limitations-and-roadmap.md).
