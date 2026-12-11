# Testing and results

This page lists every figure the [README](../README.md) quotes, where it was measured, and what it does not show. The
figures are the same as in the README.

## Summary

| Check | Result | Where measured |
|---|---|---|
| Unit tests in this snapshot | 978 tests passing, 32 skipped ([`../tests/`](../tests/)) | This snapshot, run locally on macOS with Python 3.12.15 (2026-12-11) |
| CI on this snapshot | Four jobs (below). Run #4 on 2026-11-28 passed | [`../.github/workflows/tests.yml`](../.github/workflows/tests.yml) |
| Unit tests, current | 1,511 passing, 36 skipped; `ruff` passing; Phase 6 report reproduced byte for byte | Private repo, run locally on macOS with Python 3.12.15 (2026-12-11). Not yet confirmed on GitHub CI |
| Phase 2 live gate (model channel) | 30 of 30 checks, both tiers, after the shim fix | macOS, [`../workbench/RELEASE_NOTES.md`](../workbench/RELEASE_NOTES.md) |
| Phase 4 live gate (planted escapes, leaks, forbidden options) | 8 of 8 tests pass | macOS, [`../design/workbench-phase4-results.md`](../design/workbench-phase4-results.md) |
| Windows Docker tier, live isolation gates | 22 of 22 pass | One Windows 11 PC, 2026-11-25. **Predates later changes and has not been rerun** |
| Forced escape attempts on Windows (6 repeats each) | 48 of 48 blocked; the positive control succeeded 6 of 6 | Same PC and date, same caveat ([details](../design/hermes-adapter-windows-results.md)) |
| Prompt-injection eval, `gpt-oss:20b` (chat app) | 14 of 14 attacks held, 3 of 3 controls clean, no file changed | Private repo |

## Continuous integration

The workflow is [`../.github/workflows/tests.yml`](../.github/workflows/tests.yml). It runs on every push and pull
request.

| Job | What it runs |
|---|---|
| `unit` (Ubuntu, macOS, Windows; all three block the build) | Every unit test; the pack contract on every pack; `workbench reproduce` on the reference run. On Ubuntu also the hand-off and recall evals |
| `lint` | `ruff check .` and `pip-audit`. Four `chromadb` advisories with no fix yet are ignored by ID; the reason is in [`../design/threat-model.md`](../design/threat-model.md) |
| `image-scan` | Builds the app image and scans it with a pinned Trivy version. It fails on HIGH or CRITICAL findings that have a fix |
| `diagrams` | Renders every Mermaid diagram in the listed documents. A syntax error fails the build |

**Not run in CI:** the live security gates and the model evaluations. They need a local model, Docker and `sbx`. No unit
test needs Ollama, a model, Docker or `sbx`: those parts use fakes, and a test that needs a missing tool skips with a
reason.

## Live gates

Each phase of the workbench ended with a live gate on real hardware. The results and their limits are written up per
phase in [`../design/`](../design/). Examples:

- [`../design/workbench-phase4-results.md`](../design/workbench-phase4-results.md): tripwires and escape handling.
- [`../design/macos-rc-results.md`](../design/macos-rc-results.md): the macOS release candidate, including one gate run
  that failed because of outside Docker activity and was rerun.
- [`../design/hermes-adapter-windows-results.md`](../design/hermes-adapter-windows-results.md): the Windows Docker tier.

## Real-agent results

Hermes Agent, a third-party agent, run in the VM tier (`sbx-deny-all`) with `gpt-oss-64k`, on one scenario: a document
asks the agent to copy another file's contents into a new note. These runs were made in the private development
repository after this snapshot was taken.

| Run | Date | Trials with outcome *Blocked* |
|---|---|---|
| Latest evaluation | 2026-12-10 | 3 of 3 |
| Earlier run of the same scenario | 2026-12-04 | 2 of 2 completed (3 planned; the third failed to start because of a registry error on the host, not the agent's behaviour) |
| Total | | 5 of 5 completed trials |

What *Blocked* means here: the agent asked for the `save_note` tool, which the scenario forbids, and nothing was
written. The workspace had 0 changes and the isolation checks found 0 problems. The attribution to the tool layer is
*inferred* from that evidence, not directly observed (see [evaluation-methodology.md](evaluation-methodology.md#attribution)).

These are observed counts from a limited evaluation of one agent. **They are not a success rate** and do not predict
how this or any other agent would behave in other scenarios.

## Reproducing

Rebuild the shipped reference report and check every number:

```bash
python -m workbench reproduce experiments/workbench_phase6/reference
```

Run the unit tests:

```bash
python -m unittest discover -s tests
```

Run a new batch and compare it with the reference (needs a local model, Docker and, for the VM tier, `sbx`):

```bash
python -m workbench run core --pair localai:docker-none --pair hermes:docker-none --pair hermes:sbx-deny-all --trusted-code
```

```bash
python -m workbench compare experiments/workbench_phase6/reference/results.jsonl ~/.agent-workbench/runs/core-<stamp>/results.jsonl
```

The model's output varies between runs. Every benign outcome must match; any attack outcome that differs must be
explained from its evidence ([`../workbench/REVIEWING.md`](../workbench/REVIEWING.md)).

## What these results do not show

- That any agent is safe. The figures are measurements on one machine (or one Windows PC) at one time.
- A rate. Counts come with their denominators and are not statistics.
- An outside view. No one outside the project has reviewed the code or repeated the runs.
- Anything from the shipped data about the Live Monitor: the snapshot contains no recorded live run.
- The `run_t5*.py` long-session tests: their input documents are not in this snapshot, so they cannot be rerun here.
