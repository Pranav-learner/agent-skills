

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


# Things to keep in mind for Exploration Limit
Do not limit the agent from learning
-   The seven dimensions of exploration control
-   Limit	What it controls
-   Scope limit	Which parts of the repository are relevant
-   File limit	How many files should be inspected
-   Depth limit	How far dependencies should be followed
-   Tool-call limit	How many inspection operations should be performed
-   Context budget	How much information enters the model context
-   Completion condition	When sufficient evidence has been collected
-   Escalation condition	When to stop, report gaps or request a deeper analysis

## Soft limits vs hard limits

This distinction is extremely important for AI infrastructure engineering.

| Soft limit | Hard limit |
| :--- | :--- |
| Written in skill instructions | Enforced programmatically |
| Agent is instructed to follow it | Runtime prevents violations |
| May be exceeded | Cannot be exceeded through the controlled interface |
| Depends on model adherence | Depends on deterministic enforcement |