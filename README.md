# How to create a high trust environment for software engineering

In a high trust environment, you merge a change because evidence shows that it works. Evidence matters even more when agents write code, because they can produce changes faster than people can review them.

This guide suggests ways to collect that evidence, grouped into six layers. You do not need all of them. Start with strict types, a few integration tests, and a CI gate. When a bug gets through, add the cheapest check that would have caught it.

1. [Catch mistakes before the code runs](#1-catch-mistakes-before-the-code-runs)
2. [Test behavior, then test the tests](#2-test-behavior-then-test-the-tests)
3. [Prove the parts that must not fail](#3-prove-the-parts-that-must-not-fail)
4. [Check what the running system does](#4-check-what-the-running-system-does)
5. [Give agents a fast feedback loop](#5-give-agents-a-fast-feedback-loop)
6. [Save judgement for what checks cannot decide](#6-save-judgement-for-what-checks-cannot-decide)

## 1. Catch mistakes before the code runs

Static analysis costs the least per mistake caught, so put as many of your rules here as you can.

- **Turn on strict type checking.** Model your data so that an invalid state does not compile.
- **Write custom lint rules.** If you leave the same review comment twice, turn it into a rule.
- **Let a formatter decide style.** Reviewers can then spend their time on behavior.
- **Check architecture and import boundaries.** A diagram cannot stop one module from importing another module's internals, but a failed build can.
- **Set dependency rules.** State which packages are allowed and which parts of the codebase can use them.
- **Detect dead code and unused exports.** Delete what the tool finds, because agents copy old patterns even from code that nothing uses.

## 2. Test behavior, then test the tests

Prefer integration and end-to-end tests to unit tests. A unit test that mocks its neighbors still passes after the real modules stop working together.

- **Write integration tests for most behavior.** Run the real modules together, and replace only the systems that you do not control.
- **Write end-to-end tests for the flows you cannot afford to break.** Keep the set small, because these tests are the slowest to run and to debug.
- **Use snapshot, expect, and golden tests for large outputs.** Read each snapshot diff before you accept it. An unread update approves the bug.
- **Use property-based testing when you can state a rule.** One example is that a decoded value always equals the value you encoded.
- **Fuzz the code that accepts untrusted input.** Parsers and public endpoints are good places to start.
- **Use model-based testing for stateful code.** Run random sequences of operations against both the system and a simple model, then compare the results.
- **Use differential testing for rewrites.** Send the same input to the old and new implementations, and investigate every difference.
- **Use mutation testing to check the tests.** It adds bugs to your code on purpose. If no test fails, you have found a gap.

## 3. Prove the parts that must not fail

A test covers the inputs that it runs, while a proof covers every input that its assumptions allow. Proofs take more effort, so keep them for code where one missed case is expensive, such as concurrency, permissions, and money.

- **Model concurrent and distributed designs in TLA+.** Do it before you write the code. The model checker explores every state of a bounded model, but it does not prove that your code matches the design.
- **Use a proof assistant such as Lean or Coq for critical algorithms.** This is the most expensive suggestion in the guide, so use it last.
- **Use an SMT solver such as Z3 for rules and constraints.** Ask it for an input that breaks your rule. It returns a counterexample, shows that none exists, or reports that it cannot decide.
- **Design by contract.** Write the preconditions, postconditions, and invariants next to the function. A static verifier can prove them. Without one, they still work as runtime assertions.

## 4. Check what the running system does

Production contains inputs, timing, and failures that you did not plan for. Detect them early, and limit how many users they reach.

- **Assert your invariants in the code.** Report a state that must never occur at the point where it occurs, before it corrupts other data.
- **Use runtime verification for rules that span several events.** For example, check traces for a refund that has no earlier payment.
- **Use deterministic simulation testing for distributed systems.** Simulate time, the network, and faults from a seed, so that you can replay any failure. FoundationDB and Antithesis use this technique to find bugs before production.
- **Add observability and tracing as you build a feature.** You want to answer "what happened to this request?" without a new deploy.
- **Put risky changes behind feature flags.** You can then turn a change off without a rollback. Remove the flag when the rollout ends.
- **Use canary releases.** Send a small share of traffic to the new version, and stop the rollout if its error rate rises.

## 5. Give agents a fast feedback loop

An agent can correct its own work only when a check is fast, gives the same answer each time, and is safe to run.

- **Block merges with CI gates.** People and agents both learn to ignore a check that only warns.
- **Make builds hermetic and reproducible.** The same commit then gives the same result on a laptop, in CI, and in an agent's sandbox.
- **Run agents in sandboxed environments.** Keep production access and secrets out, so that a mistake stays inside the sandbox.
- **Keep the test loop fast.** Give agents one command that runs only the checks a change affects, and run the full set in CI.
- **Write evals for agent work.** Run them when you change a prompt, a skill, or a model, so that you can see whether the results improved.

## 6. Save judgement for what checks cannot decide

No check can tell you whether a feature is worth its complexity. Use agent judgement for that kind of question, and give it good instructions.

- **Keep rules short.** Include only what applies to every task. If a lint rule can enforce it, move it there.
- **Write skills for repeated tasks.** Put the steps, the commands, and the proof of completion in one place.
- **State the goal, the scope, and the required evidence in each prompt.** An agent that knows how you will verify the work can verify it first.
- **Use code review for intent, design, and risk.** Ask a reviewer, human or agent, who did not write the change.

When a review finds a mistake that a machine can detect, add a check for it in layers 1 to 4. The next review can then skip that mistake.
