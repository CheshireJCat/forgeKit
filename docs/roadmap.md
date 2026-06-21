# Roadmap

This roadmap is intentionally early and should change as the product sharpens.

## Phase 0: Definition

Goal: Define the product clearly enough to build the first spike.

- Write the project vision.
- Define the initial user and use cases.
- Choose the first framework target.
- Define the resource manifest format.
- Pick three canonical examples.
- Decide what ForgeKit will not do in v0.

## Phase 1: CLI Spike

Goal: Prove that ForgeKit can generate useful source-owned application code.

- Implement `forge init`.
- Implement `forge add resource`.
- Accept a small hand-authored resource manifest.
- Generate a list page, detail page, and form page.
- Generate code into an existing React project.
- Add a basic recipe registry format.

## Phase 2: Real Data Contracts

Goal: Generate resources from real service contracts.

- Parse OpenAPI.
- Infer fields, filters, and operations.
- Generate typed API clients or adapters.
- Add error, loading, and empty states.
- Add permission annotations.

## Phase 3: Business Primitives

Goal: Move above raw components.

- Data table primitive.
- Entity form primitive.
- Workflow action primitive.
- Audit timeline primitive.
- Bulk operation primitive.
- Permission gate primitive.

## Phase 4: AI Planning

Goal: Use AI for planning and maintenance, not just code generation.

- Generate a resource plan from natural language.
- Explain generated code.
- Suggest resource fields and actions.
- Repair generated code after API changes.
- Emit reviewable diffs.

## Phase 5: Upgrade And Governance

Goal: Make source-owned code maintainable over time.

- Track installed recipes.
- Compare local recipes with registry versions.
- Support merge-aware upgrades.
- Add recipe compatibility metadata.
- Add policy checks for large teams.

## Phase 6: Studio Exploration

Goal: Explore whether a local visual interface is useful.

- Inspect resource models.
- Preview generated plans.
- Show action and data flow.
- Review diffs before writing files.
- Connect AI assistance to concrete project context.

