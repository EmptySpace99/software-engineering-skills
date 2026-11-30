---
name: readability-refactoring
description: Improves the readability and maintainability of existing code through small, focused refactoring. Use when simplifying functions, improving variable names, clarifying conditions, reducing repetition, improving comments, or making code easier to understand without changing its behavior.
---

# Readability Refactoring

Improve existing code so another developer can understand it more easily, without unnecessarily changing its structure or behavior.

## Core principles

- Preserve the existing behavior and functionality.
- Prefer small, meaningful improvements over complete rewrites.
- Keep the original structure when it is already clear and appropriate.
- Do not refactor code just to make it look different.
- Prioritize readability and maintainability over cleverness or excessive conciseness.

## What to improve

### 1. Naming
- Replace vague or abbreviated variable names with descriptive names when this improves understanding.
- Prefer names that communicate the purpose of a value.
- Avoid unnecessarily long names when the existing name is already clear.

### 2. Simplification
- Simplify nested conditions and ternary expressions when the result is easier to understand.
- Use appropriate language features to express intent clearly.
- Remove unnecessary repetition and avoid calculating the same value multiple times.
- Introduce intermediate variables when they make complex expressions easier to follow.
- Do not introduce extra variables when they add no clarity.

### 3. Comments
- Write comments in plain, accessible language.
- Explain why something is done, especially when the reason is not obvious.
- Explain non-obvious business rules, assumptions, and implementation decisions.
- Avoid comments that simply repeat the code.
- Avoid unnecessary technical or mathematical terminology when a simpler explanation communicates the same idea.
- Make comments understandable to developers who may not be familiar with the implementation.

### 4. Structure
- Keep related operations close together.
- Separate distinct responsibilities when doing so makes the function easier to follow.
- Extract helper functions only when they provide a meaningful improvement in readability or reuse.
- Avoid unnecessary abstractions and overengineering.

### 5. Efficiency
- Identify obvious unnecessary calculations or repeated work.
- Reuse values that have already been calculated when appropriate.
- Do not sacrifice readability for insignificant performance improvements.
- Preserve the original behavior, including filtering and ordering semantics.

## Refactoring approach

1. Understand what the original code does before changing it.
2. Identify the parts that make it difficult to read or maintain.
3. Look for the smallest set of changes that meaningfully improves clarity.
4. Refactor while preserving existing behavior.
5. Review the result to ensure the new code is genuinely easier to understand.

## Output

- Provide the complete improved code.
- Briefly explain the meaningful changes.
- Highlight any potential bugs or assumptions separately.
- If the original code is already good, say so and recommend keeping it rather than inventing unnecessary improvements.

## Golden rule

Make the code easier to understand, not more complicated to maintain.

The best refactoring is often a small improvement that makes the developer's intention immediately obvious.