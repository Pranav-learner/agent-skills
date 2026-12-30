# Repository Understanding — Activation Cases

## Metadata

- Skill: repository-understanding
- Version: 0.1.0-draft
- Evaluation type: Manual
- Status: Not executed

## Positive Cases

### P1 — Repository onboarding

Request: "I just joined this project—can you explain how this repo is structured and what the main entry points are?"

Expected activation: Yes

Expected mode: Standard Overview

Reason: Explicitly asks for directory layout and entry points to orient in an unfamiliar codebase.

Actual activation: Untested

Result: Untested

### P2 — Webhook processing

Request: "Where are incoming webhook payloads validated and processed in this codebase?"

Expected activation: Yes

Expected mode: Future mode (targeted flow lookup)

Reason: Asks to locate a specific responsibility and trace where it lives across modules. Marked as a future-mode case.

Actual activation: Untested

Result: Untested

### P3 — Authentication orientation

Request: "I need to change how auth tokens are refreshed, but I've never worked in this codebase before—which files are involved and how do they connect?"

Expected activation: Yes

Expected mode: Future mode (targeted change-prep orientation)

Reason: Indirectly requests codebase orientation and control-flow mapping before making a change, without mentioning "repository understanding" or "architecture". Marked as a future-mode case.

Actual activation: Untested

Result: Untested

### P4 — Quick overview without "repository"

Request: "Give me a quick five-minute rundown of what this codebase does, what tech stack it uses, and where the main app starts."

Expected activation: Yes

Expected mode: Quick Overview

Reason: Requests a fast, high-level orientation (purpose, stack, and entry point) without using the word "repository".

Actual activation: Untested

Result: Untested

## Negative Cases

### N1 — Feature planning

Request: "Help me design the database schema and step-by-step implementation plan for adding multi-tenant role-based access control."

Expected activation: No

Reason: Tests the boundary with `feature-planning`: the user is scoping and designing a new feature rather than mapping existing code.

Actual activation: Untested

Result: Untested

### N2 — Debugging

Request: "My integration tests for the billing service are failing with a 500 error—can you help me find the bug and fix it?"

Expected activation: No

Reason: Tests the boundary with `debugging-mentor`: the primary goal is diagnosing a failing test and root-causing a bug rather than understanding the codebase structure.

Actual activation: Untested

Result: Untested

### N3 — Markdown formatting

Request: "Can you format this Markdown table so the columns align neatly and fix the heading hierarchy?"

Expected activation: No

Reason: Unrelated text-formatting task with no codebase exploration or architecture-understanding intent.

Actual activation: Untested

Result: Untested

## Ambiguous Cases

### A1 — Codebase orientation + feature planning

Request: "I'm new to this codebase and need to add a webhook retry mechanism—can you walk me through how background jobs currently work here and outline a plan for adding retries?"

Expected activation: Ambiguous (activate `repository-understanding` first for orientation, then hand off or sequence with `feature-planning`)

Reason: Combines two intents—mapping existing background-job architecture (`repository-understanding`) and designing a new retry feature (`feature-planning`). Tests whether the agent sequences orientation before planning rather than jumping straight to design on unverified code.

Actual activation: Untested

Result: Untested
