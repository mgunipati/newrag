sse# NewPro

This repository is currently documented as a **single-question agent pipeline** design.

> Documentation-only update: no application code was changed. The existing `main.py` remains untouched.

## What this documents

The initial target flow for handling **one user question**:

1. User Question
2. Router Agent
3. Planner Agent
4. Retrieval Agent
5. Metadata Extraction Agent
6. Comparison / Answer Agent
7. Validation Agent
8. Citation Agent
9. Response Agent

## Documents

- `docs/single-question-pipeline.md` — canonical pipeline design, agent responsibilities, handoff contracts, and failure handling.

## Current scope

This documentation defines:

- the ordered processing stages
- the responsibility of each agent
- the expected input/output between stages
- a practical baseline for implementing one end-to-end question flow

This documentation does **not** yet define:

- multi-turn conversation memory
- agent deployment/runtime details
- queueing, orchestration, or scaling strategy
- UI or API implementation details


