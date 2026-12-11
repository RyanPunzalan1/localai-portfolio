# Retired prototypes

These four files are early prototypes from before the current LocalAI app. They are kept for the record only.

- They are not used by the app, the dashboard or the workbench, and CI does not run them.
- They were written before the project's current security rules (for example, approval for every write) and are not
  held to them. Do not run them on real data.
- One unit test still reads them: `tests/test_security.py` checks that every ChromaDB client in the project, including
  these files, turns telemetry off.

For the current code, start with the [README](../README.md) and [`../overview/architecture.md`](../overview/architecture.md).
