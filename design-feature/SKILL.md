---
name: design-feature
description: Turn a detailed feature requirement into an implementation-ready, technology-neutral design covering ownership, interfaces, modules, types, files, data flow, SOLID trade-offs, Mermaid diagrams, and a TDD implementation strategy. Use when designing a new feature or substantial change before implementation, especially when responsibility placement, public contracts, dependency direction, or architectural fit must be decided with the user.
---

# Design Feature

Produce a decision-complete feature design grounded in the repository. Adapt the design to the project's paradigm; do not force classes, patterns, or framework conventions where modules, functions, data types, or other constructs fit better.

## Workflow

### 1. Ground the requirement

- Restate the feature goal, observable outcomes, audience, scope, constraints, and compatibility needs.
- Explore the repository before asking questions. Read relevant source, tests, configuration, `CONTEXT.md` or `CONTEXT-MAP.md`, and ADRs.
- Separate discoverable facts from product or design choices. Resolve discoverable facts from the repository.
- Track assumptions and unresolved decisions; do not disguise either as facts.

### 2. Analyze the existing architecture

Analyze the affected area to identify current modules, interfaces, seams, adapters, coupling, locality, leverage, and likely responsibility candidates.

- Focus the analysis on changes needed to support the requested feature; do not survey unrelated refactors.
- Apply the deletion test to proposed modules and abstractions.
- Introduce a seam only for actual variation, an external system edge, or a demonstrated testing need. One adapter alone is normally a hypothetical seam.
- Record affected files and contracts, but do not design the final interface until meaningful ownership choices have been resolved.

### 3. Draft responsibility candidates with SOLID

Evaluate each candidate against all applicable principles:

- **Single responsibility**: give a module one coherent reason to change and place policy with its owner.
- **Open/closed**: add extension points only for evidenced variation; prefer direct change for a single known case.
- **Liskov substitution**: specify invariants, results, errors, ordering, and side effects that every adapter must preserve.
- **Interface segregation**: expose the smallest caller-relevant interface instead of a universal interface.
- **Dependency inversion**: point policy toward stable abstractions and place infrastructure behind a seam when variation or isolation is real.

Also assess cohesion, coupling, change locality, interface depth, and testability. Reject pass-through wrappers, speculative abstractions, and interfaces that merely mirror an implementation.

Use paradigm-appropriate constructs:

- Object-oriented code: classes, protocols/interfaces, value objects, and collaborators.
- Functional or data-oriented code: modules, functions, algebraic/data types, and explicit effects.
- UI code: view modules, state owners, actions, resources, and platform adapters.
- Mixed systems: choose the smallest useful combination and preserve dependency direction across seams.

### 4. Resolve meaningful choices with the user

A choice is meaningful when it changes a public contract, domain ownership, dependency direction, state ownership, failure semantics, compatibility, or the cost of future change. File naming, private helper placement, and other local reversible choices are not meaningful unless they affect one of those concerns.

When two or more credible responsibility candidates remain, use this questioning and repository cross-checking discipline:

- Ask one question at a time and wait for the answer.
- Present only credible alternatives, their consequences, and a clear recommended answer.
- Explain the recommendation using cohesion, coupling, locality, leverage, SOLID, and testability.
- Probe concrete success, failure, concurrency, lifecycle, and compatibility scenarios when relevant.
- Continue until ownership, interface direction, and important invariants are agreed.
- Trigger this loop because the design choice matters, not because documentation happens to exist.
- Do not create or update `CONTEXT.md`, ADRs, or any other repository file unless the user explicitly asks for those changes. When not authorized, include a proposed documentation update in the final design instead.

If no meaningful ambiguity remains, state the ownership choice and rationale without manufacturing a question.

### 5. Produce the detailed design

Turn agreed responsibilities into concrete interfaces, modules, types, and file placement. Specify:

- Design in enough detail that a developer can implement directly from the design document alone, without needing to invent function signatures, interface shapes, ownership, data flow, failure semantics, or test boundaries. When in doubt, make the design more explicit.
- Each module's responsibility, owner, callers, dependencies, and reason to change.
- Public operations and data types, including invariants, errors, ordering, idempotency, and side effects where applicable.
- Always include signatures for interfaces connected to end users or common-feature users such as developers, and for every important function or interface named in the design. Use language-appropriate signatures or pseudocode that include the function, method, interface, event, callback, or command name; input parameters and types; return type or result shape; asynchronous, concurrent, or paradigm-specific execution behavior; caller-visible error/result contract; and important side effects or idempotency constraints.
- State ownership and the data/control flow across seams.
- Adapters for real external or runtime variation.
- Files to add, modify, or retire, grouped by responsibility rather than arbitrary layer.
- Migration, compatibility, rollout, and observability only when the feature requires them.

Always include a Mermaid structural or dependency diagram. Use `classDiagram` only when classes and their relationships are the clearest representation; otherwise use `flowchart`. Add a Mermaid `sequenceDiagram` when behavior crosses multiple modules or seams and ordering materially matters. When diagrams would reduce implementation ambiguity, include as many as are useful, such as dependency/structure, sequence, state, data flow, lifecycle, or module boundary diagrams. Diagrams must clarify implementation decisions rather than decorate the document, and every diagram must agree with the written responsibilities, call direction, state transitions, and data flow.

Mark what changes with the same colors in the structural diagram and the file table: green for added, yellow for modified, red for removed, and no color for unchanged. Do not use color for any other meaning.

- Draw the structural diagram that shows changes as a `flowchart`, overlaying the changes on the current structure. Do not leave out what is being removed; draw it in red. If class relationships need to be shown in more detail, add a separate `classDiagram`.
- Prefix the labels of changed nodes and edges with `Added:`, `Modified:`, or `Removed:` so they are clear even when color is not visible.
- If the design is entirely new and does not connect to any existing structure, do not use color in the structural diagram.

Mermaid syntax guardrail: Always quote Mermaid node, edge, and subgraph labels with double quotes, for example `A["loadConfig(env)"]`. Never include `;` in `sequenceDiagram` messages. Never use `end` as a node id.

### 6. Add the TDD implementation strategy

After the public interface and behavior are stable, produce a test-first implementation strategy rather than implementation code.

- Name the seams under test before listing slices. When the choice of seams is meaningful, resolve it with the user as in step 4.
- Map each accepted requirement to observable behavior through a public interface.
- Order work as vertical tracer bullets: one failing behavior test, minimal implementation to green, then the next behavior.
- A slice that only moves code while behavior must stay unchanged has no genuine failing test. Say so, and name the safety net that guards it (existing tests at the seam, a characterization or baseline comparison) instead of manufacturing a failing test.
- Identify unit, integration, contract, end-to-end, or other test levels only where they add distinct confidence.
- Prefer real internal collaborators. Put test doubles at external systems, time, randomness, filesystem, or other genuine seams.
- Include critical success, failure, edge, corner, and regression scenarios, prioritized by risk.
- Reserve refactoring and SOLID cleanup for green states.
- Do not prescribe tests for private methods, internal call counts, or speculative implementation shape.

### 7. Deliver and self-review

Read [design-output-template.md](design-output-template.md) and use its output contract. Before delivering, verify that:

- Every requirement maps to an owner, interface behavior, and test scenario.
- Each dependency arrow agrees with the stated ownership and dependency direction.
- Each abstraction passes the deletion test and has a justified seam.
- The structural diagram matches the file and responsibility tables, including which items are marked added, modified, or removed.
- The TDD slices exercise public behavior and can be implemented one at a time.
- No unresolved meaningful decision is hidden in an assumption.

Return the complete design as Markdown in chat. Save it to a file only when the user explicitly requests a file.
