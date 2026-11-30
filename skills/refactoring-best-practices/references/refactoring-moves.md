# Refactoring Moves

## Extract Method

Use when:
- a method mixes several levels of abstraction
- a block has a clear name
- a decision or calculation is hidden in noise

## Move Method

Use when:
- a method uses more data from another object than from its own class
- callers need to pull data out before a decision can happen
- feature envy is visible

## Reshape Module / Boundary

Use when:
- the current modules, layers, packages, or Bounded Contexts do not match observed responsibilities or change patterns
- dependency direction is inverted across a boundary, so business rules depend on delivery, persistence, framework, or vendor details
- a single business change routinely crosses unrelated folders because the boundary cuts through one concept
- a catch-all module, shared layer, or technical layer has become the real owner of domain decisions
- moving one file would only hide the problem because the target module or layer is also poorly designed

Do not use when:
- the current structure is merely unfamiliar but keeps change local and dependencies inward
- there is no evidence from behavior, imports, co-change, domain language, or release pressure
- the intended architecture is a full rewrite plan instead of an incremental migration path

Safe sequence:
1. State the architectural problem as a change-cost or dependency problem, not as a folder preference.
2. Map the current dependencies and ownership boundaries around the change you are making.
3. Check whether the existing boundary is valid; if not, use `ddd-best-practices` for domain and Bounded Context boundaries or `design-patterns-best-practices` for Clean Architecture layer choices.
4. Choose the smallest boundary change that improves dependency direction or ownership.
5. Protect behavior, then migrate one vertical slice, caller group, or adapter seam at a time.
6. Keep compatibility paths until all callers, imports, DI wiring, and public entry points have moved.

## Move Module / File

Use when:
- a type's package, folder, or module no longer matches its responsibility or dependency direction
- domain or application code lives beside controllers, ORM entities, or framework wiring and that placement creates coupling
- a Bounded Context, layer, or port boundary is sound and the file sits on the wrong side of it
- co-change or import direction shows the current home forces the wrong collaborators to know each other

Do not use when:
- the only motive is a prettier tree or a wholesale Clean Architecture rename with no ownership reason
- the target layout is still speculative and no seam or feedback protects the move
- the problem is the design of the module, layer, or boundary itself; use Reshape Module / Boundary first
- readability-only work that should stay inside the current file (see `readability-refactoring.md`)

Safe sequence:
1. Name the ownership or dependency problem the current location causes.
2. Verify the destination boundary is appropriate; if it is not, reshape the boundary before relocating files into it.
3. Choose the target package or layer with `ddd-best-practices` (Bounded Context / hexagonal folders) or `design-patterns-best-practices` (Clean Architecture layers) — this skill owns the safe move, not the target taxonomy.
4. Protect behavior (characterization or existing tests) before relocating.
5. Move one cohesive unit; update imports, exports, DI wiring, and public paths.
6. Re-run feedback; delete the empty former path only when nothing still depends on it.

## Extract Class

Use when:
- the class has several reasons to change
- methods form cohesive clusters
- the object is carrying too much state

## Introduce Value Object

Use when:
- validation is repeated
- a primitive carries domain meaning
- formatting, parsing, comparison, or invariants belong to the value
- same-typed primitives can be accidentally swapped

Do not use when:
- the fields are unrelated transport data
- the rule depends on current time, tenant, repository state, or workflow
- a type alias, brand, enum, or Parameter Object already provides enough clarity
- the concept has no stable domain meaning yet

Safe sequence:
1. Characterize current behavior, errors, and serialized output.
2. Name one cohesive concept and separate intrinsic rules from contextual policy.
3. Add the Value Object beside the primitive API.
4. Convert primitives at one boundary and migrate callers incrementally.
5. Move duplicated validation, normalization, comparison, and behavior.
6. Add semantic equality, matching hashing, and defensive copies.
7. Verify persistence and transport round trips.
8. Remove obsolete primitive validation only after all feedback is green.

Use `oop-best-practices` for the target Value Object design contract.

## Introduce First-Class Collection

Use when:
- collection rules are duplicated
- filtering, ordering, uniqueness, or summary logic belongs to the collection
- the collection has domain language of its own

## Replace Conditional with Polymorphism

Use when:
- branching depends on role, type, or policy
- variation is stable enough to deserve explicit collaboration
- adding a new branch would keep spreading decision logic

Do not use when:
- the branching is tiny and local
- the variation is not stable
- the introduced abstraction would obscure the behavior more than clarify it

## Rename

Use when:
- a name no longer matches the concept it represents
- reading the code requires mental translation between the name and what it actually does
- the current name is an abbreviation or a generic word that carries no domain meaning
- the domain has evolved and the old name reflects an outdated understanding

Note: rename usually preserves runtime behavior, but can break reflection, serialization, DI conventions, database mappings, and public consumers. Search those boundaries before treating it as mechanical.

## Inline Method

Use when:
- a method body is as clear as its name and the name adds no abstraction
- the method is called only once and the indirection adds no value
- a method was extracted for a reason that no longer exists

Do not use when:
- the method name adds meaningful abstraction that the body alone does not convey
- the method has multiple callers that benefit from the shared name

## Extract Interface / Protocol

Use when:
- a class is used as a collaborator but callers depend on more than they actually need
- you want to substitute the collaborator in tests or extend behavior without changing existing code
- two unrelated classes could play the same role for a caller

Note: define the interface by what clients need, not by what the class exposes.

Do not extract a mirror interface merely because a class exists. Keep a single-implementation interface when it establishes a real port, dependency direction, public contract, or substitution boundary; implementation count alone is not decisive. Remove interfaces that only repeat a record, factory, or use-case surface without isolating change.

## Remove Speculative Elements

Use when:
- an enum contains states unsupported by current behavior
- a field has no rule, output, or current use case
- a repository predicts many query/count/delete variants
- an abstraction exists only for a hypothetical future

Safe sequence:
1. Search production, tests, serialization, reflection, DI, persistence mappings, and external consumers.
2. Protect any current observable contract.
3. Delete one element and run feedback.
4. Restore it only if a concrete consumer or boundary proves its job.

YAGNI does not authorize breaking public compatibility or removing deliberate architecture boundaries.

## Consolidate Duplicated Knowledge

Use when the same business decision must remain synchronized across multiple expressions. Extract a named policy or move the rule to its canonical owner.

Do not consolidate merely because code has the same shape. Invoice and order calculations may share one pricing policy, while email, SMS, and push workflows can evolve independently despite structural similarity. Prefer composition around a shared decision over a generic base class that couples unrelated concepts.

## Replace Temp with Query

Use when:
- a temporary variable stores the result of an expression that is computed once
- the expression can be given a meaningful name as a method
- callers would benefit from the named query instead of reading the raw expression

Do not use when:
- the computation is expensive and caching the result in a variable matters for performance

## Separate Query from Modifier

Use when:
- a method both returns a value and changes state, mixing a side effect with a return value
- callers cannot ask a question without causing a change in the system
- testing becomes hard because observing a result also mutates state

Note: prefer separation when it clarifies behavior, but treat this as a heuristic. Atomic operations such as `pop`, iterators, and fluent immutable APIs may legitimately return a result while changing or replacing state.

## Split Phase

Use when:
- a method or class mixes two sequential concerns, such as parsing input and then processing it
- the second phase depends only on the output of the first phase, not on the raw input
- each phase has its own vocabulary and its own reasons to change
