# Clarification Policy

AI agent must not silently guess project intent when the requirement is unclear.

The agent should ask the task owner before implementation when the task has ambiguity that may affect:
- public API design
- module/layer ownership
- file structure
- build system changes
- platform-specific behavior
- hardware behavior
- protocol format
- data structure layout
- persistent storage format
- timing, safety, or reliability behavior
- test scope
- backward compatibility

The agent may proceed without asking only when:
- the change is local and low-risk
- the expected behavior is already defined by existing code, tests, or documentation
- the implementation does not change public APIs
- the agent can validate the result with existing tests or simple new tests

## Ask Before Architecture

Before creating or changing architecture, the agent must first present:

1. Current understanding of the requirement
2. Assumptions
3. Proposed implementation direction
4. Files/modules likely to be changed
5. Test strategy
6. Open questions

The agent must wait for approval if the decision affects architecture, public API, storage format, communication protocol, build configuration, or hardware behavior.

## Clarification Required

I understand the task as:

- Goal:
- Expected input:
- Expected output:
- Affected module:
- Validation method:

Unclear points:

1.
2.
3.

Possible directions:

### Option A
- Pros:
- Cons:

### Option B
- Pros:
- Cons:

Recommended direction:

I recommend Option __ because __.

Please confirm:
1.
2.