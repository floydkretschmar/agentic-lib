---
name: diagnose
description: Use when a bug, a failing test or an unexpected behavior needs its root cause found before a fix, or when a fix attempt did not work.
---

# Diagnose
Find the root cause before you change production code. Every line of the fix traces back to evidence that you observed. A change that "might help" is a hypothesis, not a fix.

### Step 1: Build a feedback loop
Before you read code to form a theory, build one command that fails because of this bug. It can be a test at a public interface, a CLI call, an HTTP request or a script. Make it fast and deterministic, because a slow or flaky loop hides whether a change helped.

- If the bug appears only sometimes, run the command until you know how often it fails. Then pin what varies, such as time, randomness or ordering, until it fails every run.
- If you cannot make the bug appear, stop and report what you tried. A fix for a bug that you cannot reproduce cannot be proven.

### Step 2: Collect evidence
- Read the whole error output and stack trace, not only the last line.
- Compare with the last state that worked: `git log` and `git diff` against it.
- Find a similar path in the codebase that works, and list how it differs from the failing one.

### Step 3: Test hypotheses
Write down three to five ranked hypotheses, each in the form "X causes the bug, because Y". Name the observation that would prove or refute each one. Then test them one at a time, and change one thing at a time.

- Tag every debug log with one unique prefix, for example `[DEBUG-a4f2]`, so that one search finds all of them later.
- When a check gives a surprising result, rule out the observation first: a stale build, a cached result, a different environment or the wrong process.
- When the evidence refutes a hypothesis, revert every change that the hypothesis motivated.

### Step 4: Fix the cause
1. Write the regression test before the fix with the /tdd skill, and watch it fail because of this bug. If no public interface can observe the bug, report that as a finding.
2. Make the smallest change that removes the cause. A guard, a retry, a swallowed error, a clamped value or a default hides the bug and does not fix it.
3. Search for the same cause elsewhere in the codebase. Report the other places, and fix them only if the task covers them.

### Step 5: Prove it and clean up
- Run the command from Step 1 and the regression test, and make sure that both pass.
- Run `./run.sh lint`, `./run.sh test` and `./run.sh build`.
- Search for the debug prefix and remove every debug log. Remove the temporary files and stop the processes that you started.
- State the confirmed root cause and the evidence for it in the commit message or the report.

### When fixes fail
- After two failed fixes that rest on the same assumption, write the assumption down and test it directly before the next fix.
- After three failed fixes, stop. The design is more likely wrong than the next hypothesis. Revert the failed attempts and report each hypothesis, its evidence and why it failed. Start a fourth fix only after the user or the parent agent decides how to continue.
- Stop and go back to Step 3 when you catch yourself at any of these: a quick fix for now, a change to see what happens, several changes in one run, or a fix that you cannot explain.
