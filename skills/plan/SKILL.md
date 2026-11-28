---
name: plan
description: Use when the user wants to do any work in this project or when the user wants to build anything.
---

# Building workflow

### Step 1: Gain surface level understanding

Start from the question "What is the user trying to do?". Are they trying to fix a bug? Do they want to extend an existing feature? Are they trying to refactor existing code to make it more maintainable? Ask the most important questions that you need to understand their intent.

### Step 2: Explore the codebase

Explore the repository using codebase-researcher-agents to make sure that the assertions in the conversation are correct, and to understand the current state of the codebase. Check existing documentation such as ADRs or other project documentation.

### Step 3: Interview the user for a deeper understanding

If the user wants to do anything bigger than a small bugfix or layout adjustment use the `interview` skill to get a deeper understanding.

### Step 4: Explore the web

If the user refers to external information that you do not know, such as products, web pages, or design patterns, use web-researcher-agents to verify relevant information. Never guess from your internal memory when concrete APIs, contracts and verifiable information are concerned.

### Step 5: Create a spec
Have at least one architect-agent design the change. For a big change, run two to four architect-agents in parallel, and scale their number with the complexity of the feature. Each one must sketch the modules it wants to create or modify and the public interfaces where the feature will be tested. They should prefer existing public interfaces to new ones, and use as few public interfaces as possible, ideally one.

Give every architect the same facts. When you run more than one, give each a different angle from the list below, and pick the angles that fit the change. With two architects, use smallest change and restructure first, because they differ the most. Do not show an architect another design or the design that you prefer.

<architect-angles>

- **Smallest change.** Reuse the existing modules and public interfaces, and add as little as possible.
- **Restructure first.** Design what you would build if the requirement had existed from the start. Reach it with a restructuring that changes no behavior, followed by a small change.
- **One deep module.** Put the new behavior behind one small interface that hides as much as possible.
- **Caller first.** Start from the code that the most common caller would write, and design the modules behind it.

</architect-angles>

Read every design in full. Then compare the designs on each of these points:

- How many parts and new public interfaces the design adds, and what it lets the codebase delete.
- Whether each piece of data has one owner and each task has one way to do it.
- How hard its decisions are to undo.
- Where the tests attach.

Pick one design as the base. Take over a part of another design only where it is clearly better, and check that the result still has one owner for each piece of data and dependencies that point in one direction. Do not merge the designs into an average, because a merged design loses the coherence of each one.

If the designs agree, that is strong evidence for them. If they differ widely, the brief left an important question open. Find that question, settle it with the user through the `interview` skill, and run the architects again.

Ask the user if the modules and the approach match their expectations.

When you fully understand the problem and the solution, write the spec file `docs/specs/YYYY-MM-DD-<feature-name>.md` with the template [spec-template.md](spec-template.md).

### Step 6: Identify durable architectural decisions

Identify the high-level decisions that are unlikely to change during implementation according to the architectural approach you have decided on:

- Route structures / URL patterns
- Database schema shape
- Key data models
- Authentication / authorization approach
- Third-party service boundaries

Record these decisions in the `Implementation Decisions` section of the spec, so that every phase can reference them.

### Step 7: Draft the implementation plan

Break down the spec into a set of tasks. Each task has to be a vertical slice.

**Important:** If the user wants a small change, having a SINGLE task is not just accepted, but desired. Do not break work down just for the sake of breaking it down.

<vertical-slice-rules>

- Each slice cuts a narrow but COMPLETE path through every layer (schema, API, UI, tests), NOT a horizontal slice of one layer
- A reviewer can demo or test a completed slice on its own
- Any prefactoring must come first

</vertical-slice-rules>

Consider the following breakdown approaches when creating the vertical slices:

- Workflow steps: Break a long process into individual steps (for example, instead of "Checkout," use "Enter Shipping," "Enter Payment," "Confirm").
- Business rules: Separate stories by constraint, such as payment methods (credit card vs. PayPal) or user types (guest vs. registered).
- Happy vs. unhappy path: Create one story for the ideal scenario and separate stories for error handling or alternative paths.
- Data types/variations: Start with a simple version of data input, then add complex data types in later stories.
- Extract a spike: Build the riskiest, most uncertain part first.

### Step 8: Quiz the user

Present the proposed breakdown as a numbered list. For each phase, show:

- **Title**: short descriptive name
- **Blocked by**: which other phase (if any) must complete first
- **What it delivers**: the end-to-end behavior that this phase makes work

Ask the user:

- Does the granularity feel right? (too coarse / too fine)
- Do you want to merge or split any phases?

Iterate until the user approves the breakdown.

### Step 9: Write the implementation plan file

Write the implementation plan file `docs/implementation-plans/YYYY-MM-DD-<feature-name>.md` with the EXACT template from [implementation-plan-template.md](implementation-plan-template.md), and replace only its placeholders.

### Step 10: Implementation plan review

Spawn a fresh plan-reviewer-agent to review both the spec and the implementation plan with the exact prompt in [review-prompt.md](review-prompt.md), and replace only its placeholders.

### Step 11: Incorporate feedback

If the reviewer returns `NEEDS_CHANGES`:
1. Use the `interview` skill to clarify strategic questions that the reviewer might have brought up
2. Update the spec and the implementation plan, and record each finding in the `Decision log` of the implementation plan. Strongly prefer edits that shorten or modify existing specifications over adding new ones
3. Run a fresh plan-reviewer-agent with the prompt from Step 10
4. Repeat until the verdict is `PASSED`, for at most 3 reviews. After the third review, present each remaining blocking finding to the user as a decision. Reaching the limit is not a pass

### Step 12: Update docs

Consider if any of the decisions made justify writing an ADR. ADRs are never amended, only (partially) replaced. Only offer to create an ADR when a decision...

1. ... is hard to reverse and the cost of changing your mind later is meaningful
2. ... is surprising without context and a future reader will wonder "why did they do it this way?"
3. ... is the result of a real trade-off and there were genuine alternatives which were discarded for specific reasons
4. ... (partially) reverses a previous decision with the explicit approval of the user.

### Step 13: Present final results

After the review passes, give the user a summary of the planning session:

1. The feature to be built
2. All open questions that were answered in the session and how
3. The phases in which the feature will be built
4. The decisions captured as ADRs