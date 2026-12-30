

# Skills

## List of Skills
- repository-understanding
  - 



# Making a Skill

## Our instruction-writing framework
For important instructions, think in terms of:

Action → Target → Method → Evidence → Expected outcome → Fallback

## Seven important instruction engineering concepts
- Objective definition
  An objective defines the result the agent should achieve.
  A stronger objective specifies:
  - Target audience.
  - Required depth.
  - Desired outcome.
  - Evidence expectations.

- Scope boundaries
    Scope determines what the agent should include and exclude.

- Sequential instructions
    Some tasks have dependencies.

For example, we cannot accurately trace a request before identifying how that request enters the application.

A sequence such as the following is useful:
1. Discover.
2. Identify.
3. Trace.
4. Verify.
5. Report.
This establishes an order while allowing flexibility across different languages and frameworks.

-  Conditional instructions
    We don't want a skill that only works for FastAPI or Spring Boot.

    Consider these repository types.
    Repository type	Possible entry-point evidence
    FastAPI	Application initialization and ASGI configuration
    Spring Boot	Main application class
    Express	Server bootstrap and route registration

    We should teach the agent to adapt its exploration to the repository.

- Evidence grounding
    Suppose the agent finds Redis in package.json.

    Can it conclude that Redis is used for caching?

    No.

    Redis could be used for:
    - Caching.
    - Session storage.
    - Job queues.
    - Rate limiting.
    - Pub/sub.
    - Distributed coordination.
    The dependency establishes an indication of availability. Actual implementation references help establish its purpose.

    We'll use three evidence categories.
    Category	Meaning
    Verified	Directly supported by inspected evidence
    Inferred	Reasonable interpretation with incomplete evidence
    Unknown	    Insufficient information

- Failure handling
    What should our skill do when it encounters:
    - Missing README?
    - Missing dependencies?
    - Multiple conflicting manifests?
    - Inaccessible files?
    - Generated code?
    - An empty repository?
    - A very large monorepo?
    - Conflicting documentation?
    - An unsupported framework?
    We need instructions defining how to continue gracefully.

    An agent should be able to produce a useful partial result and describe its limitations.

- Output contracts
    An output contract defines what a successful response should contain.


# The seven dimensions of exploration control

| Limit | What it controls |
| :--- | :--- |
| Scope limit | Which parts of the repository are relevant |
| File limit | How many files should be inspected |
| Depth limit | How far dependencies should be followed |
| Tool-call limit | How many inspection operations should be performed |
| Context budget | How much information enters the model context |
| Completion condition | When sufficient evidence has been collected |
| Escalation condition | When to stop, report gaps or request a deeper analysis |

## Soft limits vs hard limits

This distinction is extremely important for AI infrastructure engineering.

| Soft limit | Hard limit |
| :--- | :--- |
| Written in skill instructions | Enforced programmatically |
| Agent is instructed to follow it | Runtime prevents violations |
| May be exceeded | Cannot be exceeded through the controlled interface |
| Depends on model adherence | Depends on deterministic enforcement |


# Exploration Strategies

Six core repository exploration strategies:

## 4.1 Exhaustive exploration

Attempts to inspect every file in the repository.

- **Advantages:** Potentially broad coverage.
- **Disadvantages:** High token consumption, latency, irrelevant context, and difficulty retaining important information.
- **When to use:** Small, bounded repositories or explicitly requested comprehensive inspections.
- **Our decision:** Do not use exhaustive exploration for Quick Overview.

## 4.2 Breadth-first exploration

Inspect major components before investigating individual implementations to establish high-level architecture (for example, understanding how `apps/` (`frontend/`, `backend/`, `worker/`), `packages/` (`shared/`, `database/`), and `infrastructure/` relate in a monorepo before reading every service).

- **Best suited for:** Quick Overview and initial onboarding.

## 4.3 Depth-first exploration

Follow one meaningful execution path through the system instead of exploring unrelated branches, establishing how an actual feature works:

```text
POST /orders → OrderController.create() → OrderService.createOrder() → OrderRepository.save() → Database
```

- **Best suited for:** Feature Deep Dive, representative workflow tracing, and debugging.

## 4.4 Entry-point-driven exploration

Start from known execution entry points and follow relevant registrations, imports, and calls—preventing the agent from guessing architecture from folder names.

| Repository type | Starting evidence |
| :--- | :--- |
| FastAPI | ASGI application and router registration |
| Spring Boot | Main application class and configuration |
| Express | Server bootstrap and route mounting |
| React | Application bootstrap and routing |
| Go | `main()` and registered handlers |
| CLI | Command dispatcher |
| Library | Public exports |
| Background worker | Consumer or job registration |

## 4.5 Hypothesis-driven exploration

Form a tentative hypothesis and search for evidence that confirms or disproves it (closely related to systematic debugging and scientific reasoning).

- **Example:** `package.json` lists Redis → **Hypothesis:** caching → **Evidence search:** inspect Redis imports, initialization, and call sites → **Finding:** used for background job queues → **Conclusion:** caching hypothesis disproved.

## 4.6 Budget-aware exploration

Weigh the value of additional evidence against resource consumption (foundation of context optimization). Before another inspection, consider:

- Which unresolved question will this inspection answer?
- Is that question relevant to the requested scope?
- Is there a smaller or more direct source of evidence?
- Do we already have sufficient information?
- Would additional exploration materially improve the answer?

## 5. Our selected strategy — Hybrid exploration

We will not implement one exploration strategy exclusively.

Instead, Quick Overview will combine several strategies.

- **Phase 1 — Scope and inventory:** Identify repository type and major components *(Bounded breadth-first)*
- **Phase 2 — Entry points and architecture:** Inspect bootstrap, registration and dependencies *(Entry-point-driven)*
- **Phase 3 — Representative workflow:** Follow one actual execution path *(Targeted depth-first)*
- **Phase 4 — Evidence verification:** Resolve important conflicting or missing evidence *(Hypothesis-driven)*

**Sufficient evidence or budget exhausted?**

- **Yes:** Generate report; include unresolved gaps.
- **No:** Targeted inspection; reassess evidence and budget.

Budget awareness applies throughout every phase.

This is our first meaningful agent workflow design. Later, in Stage 3, we can translate similar behavior into an execution state machine.

## 6. Coverage-First Exploration & Budget Allocation

### The problem with a flat stopping rule
A naive budget cutoff creates two failure modes:
- **Lopsided coverage:** If the agent explores sequentially and spends its budget deep-diving into the first module it sees, it hits the limit before ever inspecting entry points or workflows—leaving entire sections blank.
- **Unbounded searching:** If stopping conditions list required outputs without a concrete budget or pre-inspection check, the agent keeps reading files trying to eliminate every uncertainty.

### The solution: Coverage first, depth scaled to budget
Instead of exploring until the budget runs out, **guarantee an attempt at broad coverage first**, then scale depth using whatever budget remains (while reserving separate capacity for report synthesis):

1. **Pass 1 — Minimum viable coverage (~40% of exploration budget):** Establish a preliminary understanding of every core area (product purpose, layout, stack, entry points, major components, and a workflow candidate).
2. **Pass 2 — Adaptive depth (~40%):** Trace one representative workflow and key component relationships according to relevance and remaining budget.
3. **Pass 3 — Evidence verification (~20%):** Resolve material contradictions, verify critical claims, and document remaining gaps.

*These 40/40/20 splits are flexible starting guides, not rigid quotas—if a small repo finishes Pass 1 in 15%, unused budget shifts to depth or the agent finishes early.*

### Coverage ledger & per-step stopping gate
To decide what to inspect next without guessing, maintain a lightweight **coverage ledger** tracking each required area as `Verified`, `Partial`, `Unknown`, or `Not applicable`. Before every additional inspection:
- Identify the specific evidence gap it addresses and confirm it matters to the requested scope.
- Check remaining exploration budget and prefer the smallest sufficient source of evidence.
- Stop immediately once core areas have sufficient evidence, further reads add little value, access is blocked, or the budget is reached—and scale the report's detail to the evidence actually collected.

