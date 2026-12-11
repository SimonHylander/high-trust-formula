# High trust software engineering

Guidelines for an environment where people and agents can change code and trust the result. Trust comes from evidence that the code works, and each section below covers one source of that evidence.

## Static analysis

Static analysis costs the least per mistake caught. A rule that a tool can enforce belongs here.

- **Type checking** is strict, and invalid states do not compile.
- **Custom lint rules** replace review comments that keep coming back.
- **Formatters** decide style, so reviews do not.
- **Architecture and import-boundary checks** fail the build when a module imports another module's internals.
- **Dependency rules** state which packages are allowed and where.
- **Dead code and unused exports** are detected and deleted. Agents copy old patterns, even from code that nothing uses.

## Testing

Integration and end-to-end tests matter more than unit tests. A unit test that mocks its neighbors still passes after the real modules stop working together.

- **Integration tests** cover most behavior with real modules.
- **End-to-end tests** cover the few flows that must never break.
- **Snapshot, expect, and golden tests** suit large outputs. Every changed snapshot is read before it is accepted.
- **Property-based testing** suits code with a rule that holds for every input, such as decoding what was encoded.
- **Fuzzing** suits code that accepts untrusted input.
- **Model-based testing** suits stateful code. It compares the system with a simple model over random sequences of operations.
- **Differential testing** suits rewrites. It compares two implementations on the same input.
- **Mutation testing** measures the tests. A deliberate bug that no test catches is a gap.

## Formal methods

A test covers the inputs it runs. A proof covers every input its assumptions allow. Proofs take more effort, so they suit code where one missed case is expensive, such as concurrency, permissions, and money.

- **Model checking with TLA+** explores every state of a bounded model. It verifies the design, not the code.
- **Proof assistants such as Lean and Coq** suit critical algorithms. They cost the most effort of any technique here.
- **SMT solvers such as Z3** search for an input that breaks a rule, or show that none exists.
- **Design by contract** keeps preconditions, postconditions, and invariants next to the code. Contracts are proofs when a static verifier checks them, and runtime assertions otherwise.

## Runtime

Production contains inputs, timing, and failures that nobody planned for.

- **Runtime verification** checks live behavior against rules that span several events, such as no refund without a payment.
- **Assertions and invariants** report an impossible state where it occurs.
- **Deterministic simulation testing** replays any failure from a seed, with simulated time, network, and faults. FoundationDB and Antithesis use it to find bugs before production.
- **Observability and tracing** show what happened to a request without a new deploy.
- **Feature flags** turn a risky change off without a rollback. They are removed after the rollout.
- **Canary releases** limit a bad version to a small share of traffic.

## Feedback loop

Agents can correct their own work when checks are fast, repeatable, and safe to run.

- **CI gates** block the merge. Warnings get ignored.
- **Hermetic and reproducible builds** give the same result on a laptop, in CI, and in a sandbox.
- **Sandboxed environments** hold no secrets and have no production access.
- **Fast test loops** run only the checks that a change affects. CI runs the full set.
- **Evals** show whether a change to a prompt, skill, or model improved the results.

## Agent judgement

Judgement covers what no check can decide, such as whether a feature is worth its complexity.

- **Rules** are short and apply to every task.
- **Skills** hold the steps and the proof of completion for repeated tasks.
- **Prompts** state the goal, the scope, and the required evidence.
- **Code review** covers intent, design, and risk. The reviewer, human or agent, did not write the change.

A mistake that review finds and a machine can detect becomes a check.
