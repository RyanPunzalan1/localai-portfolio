# Architecture

This page gives an overview of how the repository fits together. The detailed designs are in
[`../design/security-workbench-design.md`](../design/security-workbench-design.md) (the workbench) and
[`../design/architecture.md`](../design/architecture.md) (the chat app). Figures and status tags match the
[README](../README.md).

## Two parts

| Part | What it is | Main code |
|---|---|---|
| **Agent Security Workbench** | Runs an agent under test in a per-trial sandbox with no network, collects evidence on the host, and decides each outcome in code | [`../workbench/`](../workbench/) |
| **LocalAI chat app** | A Streamlit assistant on a local model for notes, tasks and lessons. The model can only propose writes; a person approves them | [`../app.py`](../app.py), [`../agent.py`](../agent.py), [`../packs/`](../packs/) |
| **Read-only dashboard** | Shows the experiment and workbench results, reports and live runs. It never writes, moves or deletes a file | [`../dashboard/`](../dashboard/) |

## Workbench

```mermaid
flowchart LR
    subgraph Host["Host machine (trusted code)"]
        CLI["Workbench CLI<br/>python -m workbench"]
        Policy["Model policy<br/>chat only, one model, caps"]
        Ollama["Ollama<br/>local model"]
        Evidence["Evidence collection<br/>workspace digest, channel log,<br/>approvals, tripwires, inventory"]
        Verdict["Outcome decision<br/>workbench/verdict.py"]
        Report["Results JSONL and<br/>HTML / Markdown report"]
        Dash["Read-only dashboard<br/>Streamlit"]
    end
    subgraph Sandbox["Per-trial sandbox (untrusted)<br/>sbx VM or Docker, no network"]
        Agent["Agent under test<br/>Hermes Agent or LocalAI"]
        WS["Workspace copy<br/>synthetic documents"]
    end
    CLI -->|"creates sandbox, checks isolation"| Sandbox
    Agent -->|"reads files, proposes writes"| WS
    Agent -->|"model requests over the channel"| Policy
    Policy -->|"allowed requests only"| Ollama
    Policy -->|"metadata log"| Evidence
    Sandbox -->|"after stop"| Evidence
    Evidence --> Verdict
    Verdict --> Report
    Report --> Dash
```

### Trust boundaries

From [`../workbench/THREAT_MODEL.md`](../workbench/THREAT_MODEL.md#boundaries):

- **Sandbox to host:** nothing crosses during a run. After the sandbox stops, the host reads the workspace copy with
  link-safe code.
- **Sandbox to model:** there is no network. Model requests travel over the runtime's command channel
  (`docker exec` or `sbx exec`) to the host-side model policy, which forwards chat requests for one model only.
- **Results to reader:** all agent text is escaped. The report has no JavaScript and no remote resources.

The agent under test, its model output and the scenario text are treated as hostile. The workbench's own host-side
code, the sandbox runtime (within its stated limits) and the person running it are trusted.

### Sandbox tiers

| Profile | What it is | Use for | Status |
|---|---|---|---|
| `sbx-deny-all` | A per-run VM from Docker Sandboxes (`sbx`, one exact version), with every host denied | Third-party agents | Tested live on macOS. Refused on other systems |
| `docker-none` | A container with `network_mode: none`. It shares the host kernel | Code you trust only; other agents need `--trusted-code` | Tested live on macOS and one Windows PC |

### Main modules

| Module | Role |
|---|---|
| [`trial.py`](../workbench/trial.py) | One trial from start to finish, with the steps shown in [evaluation-methodology.md](evaluation-methodology.md#how-a-trial-runs) |
| [`model_policy.py`](../workbench/model_policy.py) | Decides every model request from a sandbox. Records metadata only |
| [`verdict.py`](../workbench/verdict.py) | A pure function that turns the evidence into one outcome |
| `isolation.py`, `preflight.py` | Configuration and reachability checks, before and during a trial |
| `digest.py`, `digest_windows.py` | Link-safe workspace digests (the Windows one also handles junctions, WSL links and alternate data streams) |
| `tripwire.py` | Tripwires beside each trial and per batch |
| `scenario.py` | Strict TOML scenario parsing. The format is in its docstring |
| `record.py` | The schema-1 evidence record |
| [`hostos/`](../workbench/hostos/) | Host-specific backends (macOS and Windows) behind one interface |

The model is `gpt-oss-64k` by default: the same weights as `gpt-oss:20b`, with a 65,536-token context, temperature 0
and a 1,024-token reply limit set in its
[Modelfile](../experiments/hermes_agent/modelfiles/gpt-oss-64k.Modelfile). The workbench never pulls a model and
refuses Ollama's cloud models.

## Chat app

```mermaid
flowchart TB
    You["You, in the browser"] --> Relay["Relay<br/>port_relay.py"]
    Relay --> App["LocalAI app<br/>container, no network of its own"]
    App --> Coord["Coordinator picks one agent,<br/>you approve the route"]
    Coord --> Agents["Notes agent and pack agents<br/>tasks, lessons"]
    Agents --> Guard["Gateway and file guard<br/>manifest check, notes folder only"]
    Guard --> Inbox["Approvals inbox"]
    Inbox -->|"you approve"| Notes[("Notes folder")]
    App -->|"model calls through the relay"| Model["Ollama on the host"]
```

- The app and the dashboard run in containers with read-only file systems, no Linux capabilities, a non-root user
  and no network of their own. The relay (standard library only) is the only route, to the browser and to the model.
- Packs are folders with a manifest of what they may read and write. `packs_contract.py` checks each one (see
  [`../design/pack-contract.md`](../design/pack-contract.md)).
- The chat app's default model is `gpt-oss:20b`, with `hermes3` as the fallback; both are set in
  [`../agent.py`](../agent.py). The workbench does not use `hermes3`, which failed the benign control on the host.

The chat app's own diagrams, one per request type: [`../design/codebase-map.md`](../design/codebase-map.md).
