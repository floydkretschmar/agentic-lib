# Review prompt template

<review-prompt-template>

Review this implementation plan and spec.

Read the implementation plan at: [implementation_plan_file_path]
Read the spec at: [spec_file_path]

Earlier findings:
[ Each Decision log entry of earlier review rounds by its id, copied word for word with its decision and outcome. Write "none" for the first review ]

### Spec review

For the spec verify:

1. Are all stated goals and design decisions internally consistent?
2. Is the spec self-contained, and are all open questions answered?
3. Is the stated outcome verifiable?

### Implementation plan review

For the implementation plan verify:

1. **Spec alignment**
    - Does each task trace to a spec requirement?
    - Do the tasks fully cover the user stories?
    - Is anything missing?

2. **Task quality**
    - Do tasks build on each other logically?
    - Does any task add code that it does not wire into production?
    - Are the tasks vertically sliced and independently verifiable?
    - Is test coverage appropriate?

3. **Technical soundness**
    - Is the architecture appropriate?
    - Are there simpler approaches?
    - Does anything add complexity that no specified feature needs?

4. **TDD compliance**
    - Are tests defined before implementation steps?
    - Do tests cover all behavior?
    - Does the implementation plan include sensible integration tests and manual verification steps?
    - Does EVERY load-bearing class or module have a test?

- Suggest only the smallest changes that meet the criteria above and stay within the spec scope.
- Do not contradict previous feedback without a strong rationale.

</review-prompt-template>