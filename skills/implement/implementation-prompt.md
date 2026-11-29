# Implementation prompt template

<implementation-prompt-template>

[For a phase: "Implement Phase [N]: [title]". For a review fix round: "Fix the findings [findings] under Review findings"] of the implementation plan at: [implementation_plan_file_path]

Read the spec at: [spec_file_path]

Where this work fits: [One sentence on what the earlier phases built and what the later phases need from this one]

Decisions that bind this work:
[The decisions made so far, the interfaces that earlier phases produced, and the answers to open questions. Write "none" if there are none]

Do not edit the spec or the implementation plan. Leave your changes uncommitted, because the parent agent verifies and commits them.

</implementation-prompt-template>
