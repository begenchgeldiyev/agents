---
name: full-send
description: Use when the user explicitly requests full send or issue-solver invokes it for one issue. Coordinate spec review, implementation, QA and code review through PR merge.
---

# Full Send

Coordinate one change in the current thread. When `issue-solver` invokes
`$full-send`, use its assigned worktree, scope, base and stopping point.
Leave queue management and post-merge cleanup to `issue-solver`. Only an
explicit full-send request or authorized handoff enables this workflow.
The user's limits on publishing and merging always apply.

Within that scope, you may take these actions.

- Merge the PR once the merge gate passes.
- Force-push the PR's own branch with `--force-with-lease` after a rebase.
- Use the test methods that Proof needs, without asking first.

## Testing permission

A "full send" request is the permission. If a project file or other
instruction says to ask before a test method, or to leave testing to the
user, this request replaces that rule for this task.

That includes ask-first rules for computer use, browser automation,
simulators and devices, running the app or a dev server, screenshots, and
visual checks. Use the method that gives direct proof. List it in the
report.

Rules about how to test still apply. Follow rules that name the correct
command, fixture, or check. This permission only removes the ask-first or
leave-it-to-the-user step. If a preferred method cannot prove the change,
use a gated method under this permission.

It covers only the tests needed for this task. It does not add permission
for the steps under "Asking the user", such as production changes or data
deletion. It also does not bypass a harness or system approval prompt if
one appears.

## Agent roles

The issue thread writes the spec, coordinates the work and owns Git and PR
operations. Use subagents within this thread for implementation, independent
QA and reviews. Only implementers edit product files. Reviewers and QA report
findings in chat. No child publishes changes or delegates further.

In T3, use `delegate_task` with `target.model` set to `gpt-6.3-astra` and
`target.options.reasoningEffort` set to `high`. Use a fresh agent for each
review and QA pass. Give each agent the original request, current spec,
assigned scope, exact version to inspect and relevant prior findings.
Freeze the candidate during QA and review. A missing agent, timeout or
inconclusive response leaves the stage pending.

## Steps

1. **Write the spec.** Inspect the issue, relevant code and repository rules.
   Record a short, versioned spec in the thread with scope, exclusions,
   observable acceptance criteria, test cases and implementation tasks.
   Identify dependencies and which tasks can proceed independently.

2. **Review the spec.** Have an independent reviewer compare the spec with
   the request and codebase for gaps, feasibility and testability. On
   CHANGES, revise it and resubmit with the findings and resolutions.
   Start implementation only after APPROVE on the current spec. If the
   requirements change later, return here with a revised spec.

3. **Implement.** Use the assigned branch or create one off the requested
   base if on the default branch. Give each ready task to an implementer.
   Run independent tasks in parallel in the issue worktree only when their
   files and other writes are disjoint. Serialize overlapping or dependent
   changes. Wait for all workers, integrate their changes and tests, update
   against the target base and verify the combined result (see Proof).

4. **Run QA.** A separate test agent uses `$qa` on the integrated change
   against the request and approved spec. If needed, load the skill from
   `~/.agents/skills/qa/SKILL.md`. On FAIL, send defects to implementation
   for fixes and checks. On INCOMPLETE, resolve the evidence gaps. In both
   cases run a fresh QA pass with prior findings, reproductions and affected
   scenarios. Only PASS on the current version opens code review.

5. **Review code.** Run two independent reviewers in parallel on the same
   complete diff, including untracked files. One checks acceptance criteria,
   scope and test coverage. The other checks correctness, regressions and
   repository standards. Use `sol-loop` for finding triage and round limits
   only. The two Astra reviewers together count as one round. Fixes during
   review consume the same budget. A later PR or CI fix starts a new review
   cycle. If the budget runs out without agreement, report the blocker.
   Collect both verdicts before editing. Resolve findings with fixes or
   evidence and resubmit disputed findings for review. Require APPROVE
   from both reviewers on the version that passed QA.

6. **Publish and merge.** After QA and both approvals, stop and report
   results for local-only work. Otherwise, use `file-pr` to open or
   update the PR with a short verification summary. Use `babysit-pr` for
   checks and feedback. Merge only when authorized and the merge gate passes.
   Report the PR link, merge commit if merged, verdicts, proof and decisions.

After any fix or rebase that changes the candidate, repeat verification
in order — integrated checks, independent QA, then both code reviews.
This also applies to CI and PR feedback before pushing updates. Reuse the
existing PR. Keep the latest spec, tested revision and verdicts in the
thread so a resumed run can identify stale results. If progress is blocked,
follow “Asking the user”.

In T3 Code, watch a pending PR with `watch_pull_request` and resume when
notified. Call `unwatch_pull_request` before handing back an unmerged PR.

## Proof

Proof is evidence you observed yourself in this session: command output, a
reproduction, a screenshot. Use the most direct proof the change allows:

- Reproduce the original failure, apply the fix, then watch the same
  reproduction pass.
- Run the checks that the repo's CI runs (typecheck, lint, tests).
- Add one focused test that fails without the fix, when the behavior has none
  and the repo has a test setup.
- For UI and runtime behavior, run the app and look at the change. Green mocked
  tests do not prove that the user experience works. Attach screenshots to the
  PR when they help and you have a way to upload them.

When you cannot find a way to prove a change, you do not have full confidence.
Ask the user.

## Merge gate

Full confidence means all of these are true on the latest commit:

- Your proof covers every change in the diff.
- The approved spec, QA PASS and both code approvals cover the final diff.
- Required checks are green.
- Review bots have finished, and each finding is fixed or dismissed with a
  written reason.
- No human review still requests changes.
- The branch is up to date with its target base, and GitHub reports it as
  mergeable.

Merge with the method the repo uses. Check the allowed methods and recent merged
PRs. If the repo uses a merge queue or auto-merge, stay until GitHub reports the
PR as merged. Merge through branch protection as configured. Never use `--admin`
or other bypasses. You can ignore automated reviews that request "needs human
review" if you have high confidence in your changes.

## Asking the user

A question in a normal message goes unseen, and the thread looks done. To ask
the user something, use the harness's question tool so the thread shows that
it is waiting: `AskUserQuestion` in Claude Code, `request_user_input` in Codex,
or the question tool your harness has. Put all the context in the question:
the PR link, what blocks you, and the options with your recommendation first.

Ask only when you cannot continue alone:

- You cannot prove the change.
- The merge gate cannot pass, and you cannot fix that yourself.
- The next step is outside the grant above: deleting data, touching production,
  changing things outside the repo, closing a PR, or force-pushing any other
  branch.
- The goal is ambiguous in a way that changes the result.
- Another PR makes this one obsolete.

Decide everything else yourself with sensible defaults, and list those decisions
in the report.

If no question tool is available, or the tool returns no answer, take the safe
path: leave the PR open and unmerged, and start your final message with the
question.
