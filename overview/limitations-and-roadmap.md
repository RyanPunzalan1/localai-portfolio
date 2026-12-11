# Limitations and roadmap

This page lists what the project does not do or has not verified, and what is planned. It matches the
[README](../README.md). The progress log with every open item is [`../design/roadmap.md`](../design/roadmap.md).

## Limitations

### Coverage

- **Limited real-agent coverage.** Two reference agents are integrated (LocalAI and Hermes Agent), and the Hermes Agent
  evaluation covers few scenarios. Its counts are not a success rate.
- **Integration level.** Agents at integration level L0 send no approval requests, and the channel log has tool names
  but not targets, so some attempts cannot be seen. Those trials end as *No attempt observed* with a reason.

### Platforms

- The VM tier runs on macOS only (`sbx`, one exact version). Linux VM execution is unsupported, and Linux is covered by
  unit tests only.
- The Windows live results come from one PC on 2026-11-25. They predate later changes and have not been rerun.
- On Windows, the VM tier is refused, and a change to a tripwire's ACL is not detected. The Phase 4 gate script lists
  only its macOS cases.

### Evidence and cleanup

- **VM process cleanup** is implemented in the private repo but has not yet run on a real VM.
- **Docker tier:** no equivalent of the VM tier's process cleanup.
- **Shared-folder size limits** are not yet integrated.
- **Not defended:** an escape that leaves no trace, and a sandbox that reads a tripwire and keeps it to itself.

### Dashboard and reporting

- Result discovery uses fixed folders.
- The public snapshot ships no recorded live run, so the Live Monitor's event feed appears only during a run.
- Outcome names are still being revised.

### Process

- The project has not been independently audited. The outside review and the external run in
  [`../workbench/REVIEWING.md`](../workbench/REVIEWING.md) have not happened.
- The private repo's current test results (1,511 passing) were run locally and are not yet confirmed on GitHub CI.
- This snapshot has no history, and the `run_t5*.py` long-session scripts cannot be rerun from it.

## Roadmap

| Item | Status |
|---|---|
| More agents and scenarios for the real-agent evaluation | Planned |
| Run the VM process cleanup on a real VM | Planned |
| Process cleanup for the Docker tier | Planned |
| Shared-folder size limits | Planned |
| Configurable result folders in the dashboard | Planned |
| Per-layer ablation tables in the report | Planned (design section 8.2) |
| Final outcome wording | In progress |
| Confirm current CI results | In progress |
| Outside review and an external run | Not started |
| Licence and final name (decision D5) | Not decided |
