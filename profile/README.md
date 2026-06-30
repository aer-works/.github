# AER — Agent Execution Runtime

AER lets you define pipelines of AI roles — Architect, Critic, Implementer, Reviewer — bind each role to whichever model or tool does it best, and run that pipeline reliably, resumably, and without babysitting the handoffs by hand.

It is scoped to a single developer's local machine, built for consumer subscriptions (not metered API access), and designed to work across AI vendors without tying any scheduling or execution logic to what an LLM is.

---

## Repositories

| Repo | Description |
|---|---|
| [aer-core](https://github.com/aer-works/aer-core) | Rust process supervision engine. Deterministic spawn, event observation, cancellation, and a C FFI for language bindings. |
| [aer-flow](https://github.com/aer-works/aer-flow) | .NET workflow engine. Reads pipeline definitions, dispatches steps to workers via aer-core, and guarantees replayable execution from a durable event log. |

For full context on what AER is and why it exists: [AER Overview](https://github.com/aer-works/aer-flow/blob/main/spec/AER%20Overview.md).
