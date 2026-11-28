<review-result-template>

## Review result
**Verdict:** PASSED | NEEDS_CHANGES
**Coverage:** <N> of <M> in-scope stories and criteria delivered

[one line summary]

Coverage:
- [story, criterion, manual step or charter] - delivered | partial | missing | contradicted | not verified - the evidence that decided it

Earlier findings:
- [Decision log id] - addressed | not addressed - evidence

Findings:
- [blocking | suggestion] story or criterion - expected behavior, observed behavior, impact on the user (evidence: file:line)
- [blocking | suggestion] file:line - issue, the input or state that triggers it, its consequence, and the smallest fix (evidence: file:line or a command and its output)
- [blocking | suggestion] steps from a clean state - expected behavior and its reference, observed behavior, how often it occurred (evidence: screenshot path, console or network line)

Pre-existing:
- [blocking | suggestion] a finding in one of the shapes above, and how you established that it is older than the change

Declined:
- a finding that the orchestrator disproved, and the disproof (evidence: file:line or a command and its output)

Open questions:
- a severe concern that you could neither prove nor disprove, what you checked, and which evidence is missing

Open decisions:
- behavior that the implementation settled where the spec is silent, and what the implementation chose

Not verified:
- each criterion, measure, step or area that you did not check or could not reach, and why

The verdict is NEEDS_CHANGES when the findings or the earlier findings that are not addressed contain at least one blocking entry. Pre-existing and declined findings, open questions and open decisions do not decide the verdict. Leave out an empty section. Count only delivered items as delivered.

</review-result-template>
