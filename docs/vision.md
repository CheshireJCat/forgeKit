# Vision

ForgeKit exists because the next wave of frontend productivity will not come from more components alone.

The useful unit is moving from component to capability:

- A table is not enough. Teams need filtering, permissions, actions, selection, export, loading states, empty states, and traceable data contracts.
- A form is not enough. Teams need validation, defaults, server errors, optimistic updates, dirty-state protection, and schema evolution.
- A generated page is not enough. Teams need code that can be reviewed, modified, tested, upgraded, and explained later.

ForgeKit should become a toolkit for turning business intent into maintainable frontend application code.

## What ForgeKit Is

ForgeKit is a source-owned enterprise application toolkit.

It should help developers create business-facing applications faster while preserving the qualities that serious software teams care about:

- Clear source code.
- Type safety.
- Testability.
- Explicit data flow.
- Design consistency.
- Reviewable changes.
- Long-term maintainability.

## What ForgeKit Is Not

ForgeKit is not a traditional component package where users import opaque widgets forever.

ForgeKit is not a low-code runtime where the application only exists as configuration.

ForgeKit is not a one-shot AI app generator that creates a demo and leaves the team to clean up the mess.

ForgeKit should be closer to a compiler, registry, and maintenance assistant for application capabilities.

## The Bet

The winning developer experience may look like this:

1. Describe a business resource.
2. Generate project-owned source code.
3. Customize it like normal application code.
4. Let ForgeKit understand and upgrade it later.
5. Keep the result aligned with APIs, permissions, workflows, and design tokens.

The hard part is not generating code. The hard part is making generated code remain understandable and evolvable.

## Product Philosophy

ForgeKit should prefer boring, inspectable output over clever runtime magic.

When there is a choice between a hidden abstraction and generated source code, prefer generated source code.

When there is a choice between a visual shortcut and a durable mental model, prefer the durable mental model.

When there is a choice between supporting every framework poorly and supporting one stack deeply, start deep.

