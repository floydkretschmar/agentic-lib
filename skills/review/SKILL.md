---
name: review
description: Use it after implementation to make sure that the new state of the codebase meets the expected quality standards.
---

## Review skill
Run an independent code review and manual quality control gate.

### Step 1: Pin the fixed point

The fixed point is the ref that the user gave, for example a commit SHA, a branch name, a tag, `main`, or `HEAD~5`. If the user gave none, ask for it.

Capture the diff command once: `git diff <fixed-point>...HEAD`. The three dots compare against the merge-base. Also note the list of commits with `git log <fixed-point>..HEAD --oneline`.

Before you continue, make sure that the fixed point resolves (`git rev-parse <fixed-point>`) and that the diff is not empty.

### Step 2: Identify the spec source

Look for the originating spec, in this order:

1. Issue references in the commit messages (for example `#123`, `Closes #45`, or GitLab `!67`). Fetch them with the workflow in `docs/ISSUE-TRACKER.md`.
2. A path the user passed as an argument.
3. A spec file under `docs/` or `specs/` that matches the branch name or the feature.
4. If you find nothing, ask the user where the spec is. If the user says that no spec exists, the implementation-reviewer-agent skips its spec review and reports "no spec available".

### Step 3: Spawn parallel subagents
Spawn two subagents in parallel, one for the code review and one for manual QA and regression testing.

#### Step 3a: Full code review
Have implementation-reviewer-agent review the code with the prompt in [review-prompt.md](review-prompt.md) word for word. Replace only the placeholders.

#### Step 3b: Manual verification and regression test
Have a new qa-agent test the change in the running application. Each step in the `Manual verification` section of the implementation plan and each acceptance criterion in scope is the minimum. Beyond them, the qa-agent explores edge cases in the areas that the change touches, and tests for regressions in the features that share code or data with the change, in order of risk. It lists each area that it did not reach as not verified. The result covers what the qa-agent tested and makes no claim about the rest of the application.

### Step 4: Consolidate results
Wait until both agents have finished, and do not edit the checkout while they run. If an agent returns no result that follows the template, spawn it again once. If the second run fails too, the final verdict is `NEEDS_CHANGES`, and the result names the missing review.

Verify each blocking finding yourself before you accept it: read its evidence again or run its command. Drop a finding only with a concrete disproof, such as the guard at file:line or a command and its output. A rationale of the author is not a disproof.

Consolidate the remaining findings of both agents into one review result that follows [review-result-template.md](review-result-template.md). If a blocking finding remains, the final verdict is `NEEDS_CHANGES`. Return the consolidated review result.