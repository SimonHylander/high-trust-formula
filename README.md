# High trust formula

This repo expands how we verify software, so that people and agents can change code and trust the result. Each change earns that trust through evidence from six layers:

1. [Static analysis](#1-static-analysis) checks the code without running it.
2. [Testing](#2-testing) runs the code on chosen and generated inputs.
3. [Formal methods](#3-formal-methods) prove properties for every input or state in scope.
4. [Runtime verification](#4-runtime-verification) checks what the running system does.
5. [The feedback loop](#5-the-feedback-loop) makes layers 1 to 4 fast and repeatable enough for agents to use.
6. [Agent judgement](#6-agent-judgement) covers what the other layers cannot express as a check.

**Status:** this README is the plan. The repo contains no checks yet.

## 1. Static analysis

| Check | What it catches |
| --- | --- |
| Type checking | Values used in ways their types do not allow |
| Custom lint rules | Mistakes and banned patterns specific to this codebase |
| Formatters | Style differences that add noise to a diff |
| Architecture and import-boundary checks | Imports that cross a module boundary |
| Dependency rules | Packages that are banned, undeclared, or used in the wrong place |
| Detection of dead code and unused exports | Code that nothing uses |

## 2. Testing

We favor integration and end-to-end tests, and write fewer unit tests.

| Technique | What it does |
| --- | --- |
| Integration tests | Run several real modules together |
| End-to-end tests | Run a whole user flow through the complete system |
| Snapshot, expect, and golden tests | Compare the output with a reviewed, committed copy |
| Property-based testing | Generates inputs and checks that a stated rule holds for each one |
| Fuzzing | Sends malformed and unexpected inputs to find crashes and hangs |
| Model-based testing | Runs random sequences of operations against the system and a simple model, then compares them |
| Differential testing | Gives the same input to two implementations and compares the results |
| Mutation testing | Adds bugs to the code on purpose and reports the ones that no test catches |

Mutation testing measures the tests themselves. A mutant that survives shows behavior that the tests do not check.

## 3. Formal methods

A test covers the inputs it runs. A proof covers every input that its assumptions allow.

| Method | What it establishes |
| --- | --- |
| Model checking with TLA+ | A design holds its invariants in every reachable state of a bounded model |
| Proof assistants such as Lean and Coq | A theorem about an algorithm or program is true, with each proof step checked by machine |
| SMT solvers such as Z3 | A set of constraints has a solution, or has none |
| Design by contract | Each function states its preconditions, postconditions, and invariants |

Two limits apply:

- A TLA+ model describes the design. It does not prove that the code matches the design.
- A contract is a proof only when a verifier checks it statically. Otherwise, it is a runtime assertion.

## 4. Runtime verification

| Technique | What it does |
| --- | --- |
| Runtime verification | Checks a live execution, or its trace, against a specification |
| Assertions and invariants | Stop or report when the program reaches a state that must never occur |
| Deterministic simulation testing | Runs the system with simulated time, network, and faults, so that a seed replays any failure |
| Observability and tracing | Record what happened to a request across the system |
| Feature flags | Turn a behavior on or off without a deploy |
| Canary releases | Send a small share of traffic to a new version before the full rollout |

Deterministic simulation testing runs before production. It belongs here because it exercises the whole running system under faults. FoundationDB and Antithesis both use this technique.

## 5. The feedback loop

An agent can act on a check only if the check is fast, repeatable, and safe to run.

| Part | What it gives an agent |
| --- | --- |
| CI gates | A failed check that blocks the merge |
| Hermetic and reproducible builds | The same result from the same commit on every machine |
| Sandboxed environments | A place to run code without access to production or secrets |
| Fast test loops | A result soon enough to guide the next edit |
| Evals | A score that shows whether a change to a prompt, skill, or model improved the agent's work |

## 6. Agent judgement

| Part | What it does |
| --- | --- |
| Rules | State the constraints that apply to every task |
| Skills | Give the steps for a specific kind of task |
| Prompts | State the goal, the scope, and the evidence that a task needs |
| Code review | Judges the intent, the design, and the risks of a change |

Judgement can miss the same problem twice. When a review finds a mistake that a machine can detect, add a check for it to layers 1 to 4.
