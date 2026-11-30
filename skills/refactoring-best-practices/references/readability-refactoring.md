# Readability Refactoring

Use this reference for improving existing code so it becomes easier to understand, reason about, debug, and maintain, without unnecessary structural redesign or behavioral changes.

Approach readability refactoring with the judgment of an experienced software engineer. Look beyond individual lines and consider the overall logic, execution flow, state, and responsibilities of the implementation.

The goal is not to produce shorter code, introduce more abstractions, or demonstrate cleverness. It is to make the developer's intentions immediately understandable.

## Core principles

- Preserve existing behavior and functionality.
- Prefer meaningful improvements over cosmetic changes.
- Keep the original structure when it is already clear and appropriate.
- Evaluate the implementation as a whole, not just individual expressions.
- Optimize for cognitive readability rather than minimum line count.
- Make responsibilities, execution flow, and state transitions easy to understand.
- Prefer straightforward solutions over clever syntax or unnecessary abstractions.
- Follow existing codebase conventions.
- Do not refactor code just to make it look different.
- Do not introduce complexity in the name of readability.

## What to improve

### 1. Naming

- Replace vague or abbreviated names with descriptive ones when this improves understanding.
- Prefer names that communicate the purpose and meaning of a value.
- Make state variables reflect what they actually represent.
- Ensure function names accurately describe their responsibilities.
- Avoid unnecessarily long names when existing names are already clear.

### 2. Logical Flow

- Make the execution flow easy to follow from beginning to end.
- Simplify nested conditions and ternary expressions when the result is easier to understand.
- Use early returns or continues when they make the main execution path clearer.
- Separate distinct logical decisions when combining them makes reasoning harder.
- Keep filtering, validation, transformation, and output construction understandable.
- Avoid clever expressions that require the reader to mentally reconstruct the logic.
- Keep related operations together when their relationship is important.
- Avoid unnecessary nesting, but do not flatten conditions when doing so makes the logic harder to understand or introduces additional complexity.

### 3. Cognitive Readability

Optimize for how easily another developer can understand the implementation without having to mentally unpack complex expressions or simulate unnecessary operations.

- Introduce intermediate variables when they represent meaningful concepts or steps.
- Keep distinct operations separate when each has a different purpose.
- Make important assumptions and invariants explicit.
- Avoid combining multiple meaningful operations into a single expression when doing so obscures intent.
- Avoid excessive chaining, deeply nested expressions, and unnecessary inline calculations.
- Do not introduce intermediate variables that add no meaningful context or simply repeat an obvious operation.
- Keep simple expressions inline when they are already easy to understand.
- Use named conditions when they give complex logic meaningful context or make its intention clearer.
- Avoid extracting simple conditions into variables when the names add no meaningful information.
- Choose between inline expressions and intermediate variables based on the complexity and context of the logic.
- Do not sacrifice readability for clever syntax or unnecessary conciseness.

The goal is not to maximize the number of intermediate variables or lines. It is to make the intention obvious.

### 4. Comments

- Write comments in plain, accessible language.
- Explain why something is done, especially when the reason is not obvious.
- Explain non-obvious business rules, assumptions, and implementation decisions.
- Avoid comments that simply repeat the code.
- Remove outdated or misleading comments.
- Prefer clear code over comments that compensate for unnecessarily complicated implementation.

### 5. Structure and Responsibilities

- Keep related operations close together.
- Separate distinct responsibilities when doing so makes the implementation easier to understand.
- Extract helper functions when they encapsulate meaningful logic, represent a distinct responsibility, improve reuse, or make the main execution flow clearer.
- Avoid extracting trivial expressions into separate functions without a meaningful readability benefit.
- Avoid excessive fragmentation that forces readers to jump between multiple functions to understand simple logic.
- Do not introduce additional architectural layers or abstractions unless they solve an actual problem.
- Do not reorganize packages or folders under a readability-only pass; when architecture, boundaries, or placement are the coupling problem, use Reshape Module / Boundary or Move Module / File in `refactoring-moves.md` with the structural workflow in `SKILL.md`.
- Remember that keeping related logic together can sometimes be clearer than extracting it.

**Important:** A function does not automatically become better by extracting more helper functions. Choose the structure that makes the overall implementation easiest to understand.

### 6. State and Data Flow

- Make the purpose and lifecycle of important state explicit.
- Use names that accurately communicate what state represents.
- Make it clear when state is updated and under which conditions.
- Keep state updates close to the operations that justify them.
- Preserve important invariants.
- Avoid maintaining redundant or unnecessary state.
- Make dependencies between operations easy to identify.
- Keep the order of operations intentional and understandable.

### 7. Efficiency and Repetition

- Identify obvious unnecessary calculations and repeated work.
- Reuse values that have already been calculated when appropriate.
- Avoid performing calculations when their results are not needed.
- Remove redundant conditions and unnecessary operations.
- Do not introduce caching or additional state for insignificant performance improvements.
- Do not sacrifice readability for premature optimization.
- Preserve existing filtering and ordering semantics.

### 8. Behavioral Preservation

A readability refactoring must preserve more than the final output in the happy path.

Pay particular attention to:

- Execution order and side effects.
- Filtering and ordering behavior.
- Boundary conditions and empty inputs.
- Null, undefined, and optional values.
- Default values and fallback behavior.
- State updates and their timing.
- Error handling and exceptional cases.
- Evaluation frequency and potentially expensive operations.
- Existing assumptions and implicit contracts.

Do not assume two expressions are equivalent merely because they appear logically similar. Check their actual semantics in the language being used.

If an existing bug is discovered, identify it separately rather than silently changing behavior during a readability refactoring.

## Refactoring approach

1. **Understand:** Read the relevant implementation and understand its purpose, behavior, dependencies, and constraints.
2. **Evaluate:** Identify what makes the code difficult to understand. Consider naming, logical flow, responsibilities, state, repetition, and unnecessary complexity.
3. **Prioritize:** Identify the smallest set of changes that provides a meaningful improvement in readability.
4. **Refactor:** Apply the improvements while preserving behavior and established conventions.
5. **Review:** Read the resulting implementation as if encountering it for the first time. Verify that the intent and execution flow are genuinely easier to understand.
6. **Validate:** Check that no unintended behavioral changes, edge-case regressions, or unnecessary abstractions were introduced.

## Decision-making guidelines

Before making a change, consider:

- Does this make the code easier to understand?
- Does this make the intention more explicit?
- Does this reduce the mental effort required to follow the logic?
- Does this abstraction provide meaningful value?
- Does this remove actual complexity or merely move it somewhere else?
- Would keeping the logic together be clearer?
- Does the change preserve the original behavior?
- Is the improvement worth the additional code or indirection?

If a change does not provide a meaningful improvement, do not make it.

If the original implementation is already clear and well-structured, recommend keeping it.

## Output

- Provide the complete improved code.
- Briefly explain the most meaningful changes and why they improve readability.
- Highlight potential bugs, behavioral concerns, or assumptions separately.
- Avoid explaining trivial formatting or cosmetic changes.
- Do not introduce improvements that are not justified by the code.
- If the original implementation is already good, say so and recommend keeping it.

## Golden rule

Make the code easier to understand, not more complicated to maintain.

**Optimize for cognitive simplicity, not code brevity.**

The best refactoring is the simplest implementation that makes the developer's intentions, responsibilities, and logic immediately obvious.