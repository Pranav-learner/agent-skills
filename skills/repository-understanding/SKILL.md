---
name: repository-understanding
description: > 
  Explain the purpose, structure, technology stack, architecture,
  entry points, core modules, and representative workflows of an
  existing codebase. Use when someone requests a repository overview,
  project onboarding, or an explanation of how the main components
  connect. Focus on understanding existing behavior. Exclude requests
  primarily concerned with implementing new features, diagnosing
  failures, auditing code quality, or general programming instruction.
---

# Repository Understanding

## 1. Objective

Produce an accurate, evidence-backed mental model of an existing codebase. After this analysis, the user should understand what problem the software solves, which technologies it actively uses, how execution enters and flows through the system, how core modules relate, and how one representative end-to-end workflow operates—without modifying the repository.

## 2. Operating Constraints

- **Read-only access:** Do not create, edit, or delete any repository files.
- **Safe command execution:** Run only read-only inspection commands (such as directory listings, text search, and `git status` or `git log`). Do not execute application code, test suites, database migrations, or build scripts unless explicitly requested.
- **No dependency installation:** Do not install packages, fetch external dependencies, or mutate local environment configuration. If static inspection cannot resolve a runtime detail, report the gap rather than installing or running the project.

## 3. Analysis Workflow

### 3.1 Repository Discovery

Inspect the top-level directory layout, project manifests, build configuration, and `README.md` (or `docs/`) first to determine repository scope, language ecosystem, and layout (single package vs. monorepo).

Verify which directories hold first-party source code versus tests, configuration, generated output, or vendored code. If the top-level layout is ambiguous, inspect workspace definitions (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `Makefile`) and report any unclassifiable directories.

### 3.2 Product Understanding

Inspect `README.md`, user-facing docs, API/CLI definitions, UI routes, and domain models to identify who uses the software, what problem it solves, and its core capabilities.

Verify documented claims against actual routes, commands, schemas, or exported functions. If documentation is missing or vague, infer the product purpose from public interfaces and test names, and label those conclusions as inferred from code.

### 3.3 Technology Stack Identification

Inspect dependency manifests, build configuration, imports, and initialization code to identify the principal technologies.

Determine the responsibility of each important technology using its implementation references.

Distinguish declared dependencies from confirmed usage (imported and invoked in source or configuration). Report declared-only or unresolved usage explicitly.

### 3.4 Entry Point Discovery

Inspect package manifests (`main`, `bin`, `exports`, `scripts`), framework conventions, process definitions (`Dockerfile`, `Procfile`, deployment manifests), and bootstrap files to locate how execution or consumption begins:

- **Applications (web, API, CLI):** Locate server startup, router registration, or CLI command dispatchers.
- **Workers and background jobs:** Locate queue consumers, cron schedules, or task-runner loops.
- **Libraries and SDKs:** Locate the public API surface (such as `index`, `__init__.py`, or `lib.rs`) and exported symbols.

Verify each entry point by tracing its initialization or export chain. If multiple or conditional entry points exist and the active one cannot be determined statically, list the candidates and note the ambiguity.

### 3.5 Architecture Mapping

Inspect module boundaries, directory organization, import graphs, and interface or adapter definitions to identify core components (e.g., transport/API, domain logic, persistence, external integrations) and their responsibilities.

Verify relationships by checking concrete imports, dependency injection, or call sites rather than assuming connections from folder names. If dynamic dispatch, reflection, or event buses obscure a relationship, document the static boundary explicitly.

### 3.6 Representative Workflow

Select one high-value workflow that reflects the repository's primary purpose (such as a core API request, CLI command, background job, or primary library call).

Trace the flow end-to-end from the entry point through validation, business logic, persistence or external calls, and response or output generation. Verify each hop by reading the callee definitions. If generated code, an external service, or a dynamic hook interrupts the trace, stop at that boundary and note where static visibility ends.

## 4. Evidence and Verification

Ground every factual claim about structure, active technologies, entry points, module relationships, and workflow steps in observed file paths and symbol names (functions, classes, routes, or config keys).

Separate directly observed facts from inference. Explicitly mark any claim not verified in source files as inferred or unverified, and never extrapolate behavior from unread files.

## 5. Exploration Limits

Skip lockfiles, generated build artifacts, vendored dependencies, binary assets, and repetitive boilerplate unless needed to answer a specific question.

Stop reading once the repository's purpose, verified stack, entry points, component map, and one representative workflow are established at the requested level of depth. Avoid exhaustive file-by-file reading, and note any major areas left unread.

## 6. Failure Handling

When `README.md` or other documentation is missing, outdated, or contradicts the implementation, treat the source code, manifests, and tests as the source of truth and report the discrepancy explicitly.

When key files are missing, empty, or generated at build time, state what could not be inspected, explain how it limits confidence, and avoid guessing.

## 7. Output Format

Structure the final explanation with the following sections:

1. **Purpose & Overview:** What the software does and who it serves.
2. **Repository Layout:** Key directories and their verified roles.
3. **Technology Stack:** Confirmed technologies and their responsibilities, separated from declared-only or unresolved dependencies.
4. **Entry Points:** Primary execution or export entry points (applications, workers, or libraries) with file paths.
5. **Architecture & Module Map:** Core components and verified relationships between them.
6. **Representative Workflow:** Step-by-step trace of one primary flow with file paths and symbols.
7. **Gaps & Discrepancies:** Missing documentation, doc-vs-code mismatches, skipped areas, or unverified assumptions.
