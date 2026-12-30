---
name: qa
description: Run rigorous functional QA, acceptance testing, regression testing, or a retest on a ticket, change, build, or feature. Exercise the affected behavior, challenge the results, and give a chat-only PASS, FAIL, or INCOMPLETE verdict. Use when asked to verify behavior or hunt for defects in a specific target. For a code review alone, a test plan alone, or a request to implement a fix, use the corresponding workflow.
---

# QA

Test the requested target and every affected behavior. Look for counterexamples even when the suite is green. Keep the assessment in chat. A verdict applies only to the identified version, scope, and evidence.

## Protect the starting state

- Identify the actual build, revision, local edits, environment, flags, and relevant dependency versions. Verify the running target matches the requested change. A healthy server on a familiar port can be a different build.
- Record the initial workspace and test state. Use disposable data, isolated profiles, and temporary directories outside the project. Redirect generated reports, caches, downloads, screenshots, and traces there. If a tool writes in place, run it on a faithful disposable copy including relevant local edits.
- Stay within authorized environments and actions. Use isolated substitutes for disruptive tests. If an operation could have taken effect despite a lost response, inspect the result before attempting another write.
- Leave no QA artifacts or persistent changes by default. Do not edit the product, add permanent tests, post comments, file issues, or change tracker status without a separate instruction.

## Establish what must be true

1. Read the user request, accessible acceptance criteria, project rules, contracts, and relevant history. Distinguish requirements from implementation details and assumptions. Resolve conflicts using the applicable authority. Ask only about decisions that materially change acceptance and continue independent checks.
2. Trace the change through callers, shared logic, stored state, and downstream consumers. Include adjacent workflows that depend on the affected behavior. State the reason for each extension. Run a whole-product regression only when requested or when the impact actually spans the product.
3. Keep a working matrix in memory. Give each requirement, affected path, and material risk an ID, a starting state, an action, a falsifiable expectation, an observation method, and a result. Include what must stay unchanged. Derive expectations independently of the current code. Expand the matrix as new paths emerge. Never remove a check because it is hard to run.

## Exercise the behavior

Run relevant existing checks and inspect what they assert, skip, retry, or mock. Exercise the actual entry points for the behavior under test. Drive UI actions through the UI, invoke API contracts over their public interface, and run CLI workflows as a caller would. Set up fixtures below that layer only when setup itself is outside the check.

Choose probes based on the impact map. Combine risks where one changes the outcome of another.

| Risk | Probe and observable result |
| --- | --- |
| Wrong target or shared state | Make the selected, active, and neighboring objects distinguishable. Repeat with identical labels or values. Verify identity and unchanged neighbors after edits, reordering, or deletion. |
| Boundaries and validation | Try empty, minimum, maximum, just outside each limit, and a return to valid input. Check both the response and absence of partial effects on rejection. |
| Multiple entry points | Compare alternate paths, roles, and relevant configurations. For UI work, inspect actual rendering, focus, disabled controls, and constrained layouts where applicable. |
| State transitions | Compare before, during, immediately after, and after settling. Test undo, redo, reload, reconnect, or a fresh reader when supported. A reload that fixes the display can reveal a defect. |
| Asynchrony and failure | Control completion order, delayed or dropped responses, repeated actions, cancellation, and competing writers in isolation. Count requests and committed effects separately. Verify error feedback and recovery on the next valid action. |
| Shared consumers | Replay an unchanged neighboring workflow with data produced by the new path and vice versa. Check compatibility with previously valid data. |

For each case, compare expected and observed behavior, including visible feedback and side effects. Cross-check consequential outcomes through a separate observable when available. Two views of the same cache can agree and both be wrong. Prefer observable completion signals with bounded waits. Preserve the first failure in working notes before retrying.

### Mock boundary

PASS is possible with mocked dependencies. Identify the real component, the substituted boundary, and the contract used for the substitute. Assert the real component's outputs, including arguments, counts, ordering, and failures when relevant. Avoid fixtures that manufacture the behavior being tested.

For example, a recording transport can prove that a client submitted one correct request. Its canned success cannot prove that a service persisted one record. If persistence is in scope, exercise the service and verify the resulting state or mark that check unverified. When a mock and the documented contract disagree, correct the temporary fixture and rerun before blaming the product.

## Challenge the first pass

- Continue after each failure. Isolate contaminated state, run independent paths, and identify any checks the failure prevents.
- For each finding, minimize the sequence, repeat from a clean starting state when safe, and test a nearby control. Compare with the prior version when needed to claim a regression. Record observed frequency. A later success does not erase a demonstrated violation. Separate product evidence from harness failures and unresolved suspicions.
- Make a second pass aimed at disproving the apparent successes. Look for unchecked side effects, assertions that would pass on a no-op, shared assumptions between tests and code, and missing transitions. Change the data, order, or observation method and **execute** the strongest remaining counterexamples. On retest, replay the original failure and adjacent variants on the fixed version.
- Reconcile every matrix row with evidence. Stop when affected checks and the challenge pass are accounted for or further progress requires unavailable access, information, or unsafe actions. Record unresolved gaps explicitly.
- On every exit, stop only resources you started, remove your temporary data and outputs, and compare the final state with the baseline. Preserve pre-existing work. Report any cleanup gap.

## Decide and report in chat

Apply the first matching rule. Severity affects priority only.

1. **FAIL** if any in-scope defect is confirmed, even a minor or intermittent one. Include remaining gaps as well.
2. **INCOMPLETE** if no in-scope defect is confirmed but a required check or material risk lacks credible evidence, including unresolved ambiguity or an untested component.
3. **PASS** only when all required behavior and material risks are supported by evidence and no in-scope defect remains.

Report in the user's language. Lead with the verdict and tested target. Give concise evidence for covered paths, identify mocks and limitations, and explain what remains unverified. For each defect give impact, preconditions, shortest reproduction, expected and actual results, and supporting observations. Label unrelated findings separately without changing the verdict. Redact sensitive data. Do not claim that testing proves the absence of all bugs.
