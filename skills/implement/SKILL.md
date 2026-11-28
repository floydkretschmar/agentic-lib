---
name: implement
description: Use it after an implementation plan exists and the user is ready to start implementation.
---

# Execute skill
Execute an implementation plan until all phases are complete. You orchestrate: a fresh implementation-agent implements each phase, and you verify its work, record decisions in the `Decision log` of the implementation plan, and commit. You do not write production code in this session. Follow these steps:

1. Gather context
2. Implement one phase at a time until ALL phases in the implementation plan are done
3. Final review
4. Completion output

### Quality gates

- Each implementation-agent gets ONE phase or one round of review fixes
- The implementation-agent follows TDD (test first) with the /tdd skill

You cannot mark a phase complete until:
- All tasks of the phase are checked off
- You ran the full test suite, lint and the build yourself after the implementation-agent reported, and they pass

### Step 1: Gather context

Start from the conversation context. Then:

1. Read the spec file and the implementation plan file
2. Read `docs/adr/*.md` for project conventions
3. Run `./run.sh lint`, `./run.sh test` and `./run.sh build` as a baseline. If the baseline fails, show the failures to the user and stop.
4. Continue with the first phase that `Task tracking` does not check off.

### Step 2: Implementation

Execute each incomplete phase in order with the steps below.

#### Step 2a: Dispatch
Spawn a fresh implementation-agent with the prompt in [implementation-prompt.md](implementation-prompt.md) word for word. Replace only the placeholders. Give it pointers to the plan, the spec and the decision log instead of pasting their content.

#### Step 2b: Handle the status
Record each decision, deviation and concern of the report in the `Decision log`. Decide an entry yourself only if the decision stays inside the spec and is cheap to undo. Collect every other entry as a user decision. Then act on the status:

- `DONE`: Continue with Step 2c.
- `DONE_WITH_CONCERNS`: If a concern is about correctness or scope, resolve it before Step 2c. Decide it, or dispatch a fresh implementation-agent with the fix. If it is a user decision, ask the user. Continue with Step 2c for a concern that is only an observation.
- `NEEDS_CONTEXT`: Find the answer in the repository, the spec or the ADRs and record it as a ruling. Ask the user if only the user can answer. Then dispatch a fresh implementation-agent with the answer in its prompt.
- `BLOCKED`: Change something before the next dispatch: give more context, record a correction to the plan as a ruling, or split the phase with the approval of the user. Never dispatch the same prompt again unchanged. If a block needs a user decision, or a second implementation-agent is blocked on the same phase, ask the user.

#### Step 2c: Verify and commit
Treat the report as claims. Read the diff and the untracked files, and make sure that they match the files, the acceptance criteria and the changed tests that the report names. Run `./run.sh lint`, `./run.sh test` and `./run.sh build` yourself. If a check fails or the diff does not match the report, record a blocking finding and dispatch a fresh implementation-agent to fix it.

Then check off the phase and its steps in `Task tracking` and commit your changes using the commit title "Phase [N]: [One line change description]" and the body of the commit naming the most important changes in bullet points.

### Step 3: Implementation review gate

Invoke /review for a final full review and manual quality control gate of the entire branch, not only of the changes since the last PR or another checkpoint. FOLLOW THE EXACT INSTRUCTIONS IN THE REVIEW SKILL.

- If the review returns `**Verdict:** PASSED`, proceed to Step 4.
- If the review returns `**Verdict:** NEEDS_CHANGES`, record each finding in the `Decision log` and decide whether it is a regression within the overall spec scope:
    - If it is a blocking finding, its decision is `fix`.
    - If it is a code quality finding, judge if it qualifies as a boy scout commit. If it does, its decision is `boy scout`.
    - If it requires a decision by the user, its decision is `user decision`. Collect these until the repeated review cycle is passing and present them in bulk as described below.
    - A finding that the review lists as declined is `declined`, with its disproof as evidence.
    - Everything else is `declined`, with the reason.

Then fix all open `fix` and `boy scout` entries with Step 2. The prompt names the entries to fix instead of a phase, and the commit title is "Review fixes: [One line change description]". Note `git diff --shortstat <fixed-point>...HEAD` before and after each fix round. If a round grew the diff, check whether its fixes can remove or reuse code instead, and dispatch a fresh implementation-agent for that before the next review.

Run at most 3 review rounds. If the third round returns `NEEDS_CHANGES`, stop fixing and record each remaining blocking finding as a `user decision`. Reaching the limit is not a pass.

After the review has passed or the third round has ended, walk the user through the collected open decisions step by step:
1. What is the exact issue that needs a decision?
2. Was it introduced in this change and what was the behavior previously?
3. What could be a mitigation?
4. What would that mitigation cost in code?

Record each answer as the outcome of its entry. If the open decisions have led to additional implementation work, the full step 3 review gate runs again.

### Step 4: Completion output

Remove spec and implementation plan. Report the finalization of all changes. List the rulings that you made without the user, with their reason and their cost if wrong. Give the diff size before the first review and after the last one. Output a fitting PR title and description for the changes of the branch for the user to review.
