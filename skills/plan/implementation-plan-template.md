# Implementation plan template

<implementation-plan-template>

# Implementation plan: <Feature Name>

Source spec: <brief identifier or link>

---

## Phase 1: <Title>

**User stories**: <list from spec>

### What to build
[The end-to-end behavior this phase makes work, from the user's perspective, not a layer-by-layer implementation. Reference architectural decisions from the spec where applicable]

#### Step 1.1: Write failing test
List ALL test scenarios and edge cases of the phase in this format:

- [Test case 1]
    - [Flow 1]
        - [Happy path]:
            - [input] -> [expected output]
            - [input2] -> [expected output2]
        - [Edge case 1]: [input1, input2] -> [expected output]
        - [Edge case 2]: [input1, input2] -> [expected output]
        - [Unhappy path]: [input1, input2, input3] -> [expected error]
    - [Flow 2]
        - ...
    - [Flow 3]
- [Test case 2]
    - ...
      ...

**Run:** The narrowest relevant test command (a class or method, if possible).

#### Step 1.2: Implement minimal code
[ A short description of the end-to-end behavior of this vertical slice, not a layer-by-layer implementation. ]

Make as few of the test paths from the previous step pass at a time as possible. Ideally, make one test pass at a time.

#### Step 1.3: Verify test passes
**Run:** The same test command as in Step 1.1.
**Expect:** PASS (green)

#### Step 1.4: Aggressive refactor
A complete list of ALL refactor candidates for this vertical slice, in both production code and test classes. The main goal of the refactor must be to REDUCE lines of code. Follow DRY and YAGNI.

### Acceptance criteria
- [ ] Given ... When ... Then ... And ...
- [ ] Given ... When ... Then ... And ...
- [ ] Given ... When ... Then ... And ...

## Phase 2: <Title>

**User stories**: <list from spec>

### What to build
...

#### Step 2.1: Write failing test
...

#### Step 2.2: Implement minimal code
...

#### Step 2.3: Verify test passes
...

#### Step 2.4: Aggressive refactor
...

### Acceptance criteria
- [ ] ...

## Phase 3: <Title>

**User stories**: <list from spec>

### What to build
...

#### Step 3.1: Write failing test
...

#### Step 3.2: Implement minimal code
...

#### Step 3.3: Verify test passes
...

#### Step 3.4: Aggressive refactor
...

### Acceptance criteria
- [ ] ...

[Repeat for each phase...]

---

# Manual verification
[ All manual steps that make sure that the implemented feature behaves correctly in a real environment, for all critical user-facing scenarios. A non-technical user must be able to execute them. ]

# Task tracking
- [ ] Phase 1
  - [ ] Step 1.1
  - [ ] Step 1.2 + 1.3
  - [ ] Step 1.4
- [ ] Phase 2
  - [ ] Step 2.1
  - [ ] Step 2.2 + 2.3
  - [ ] Step 2.4
- ...

# Review findings
- Spec and plan review
- Phase 1
  - [Finding 1] -> [Planned fix]
  - [Finding 2] -> [Planned fix]
  - [Open question] -> [Recorded decision]
  - ...
- Phase 2
- ...

</implementation-plan-template>