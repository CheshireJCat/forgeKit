# Product Plan

This document describes the early product direction for ForgeKit.

## Target Users

ForgeKit is for teams building internal tools, admin systems, B2B SaaS consoles, operations platforms, and workflow-heavy web applications.

The initial user is a frontend or full-stack developer who wants low-code speed without giving up ownership of the codebase.

Secondary users include:

- Backend developers who want to generate usable admin surfaces from APIs.
- Platform teams that maintain internal design systems and application templates.
- Product engineers who need to ship business tools quickly.
- AI-assisted development teams that need reliable structure around generated code.

## Core Problems

ForgeKit should address these problems first:

- Rebuilding the same enterprise pages across products.
- Component libraries stopping at visual widgets instead of business capabilities.
- AI-generated code being hard to maintain after the first prompt.
- Low-code systems making customization and code ownership difficult.
- Admin frameworks imposing too much runtime structure.
- Design systems lacking a reliable path from token to application pattern.

## Initial Capabilities

### Resource Generation

Generate a resource module from an API contract or hand-authored model.

Example resource capabilities:

- List view.
- Detail view.
- Create and edit forms.
- Filters.
- Row actions.
- Bulk actions.
- Permission gates.
- Empty, loading, and error states.

### Application Primitives

Define reusable primitives above the component level:

- `Resource`
- `DataTable`
- `EntityForm`
- `DetailView`
- `SearchFilter`
- `BulkOperation`
- `PermissionGate`
- `WorkflowAction`
- `AuditTimeline`
- `DashboardMetric`
- `SettingsRegistry`

### Source Registry

Provide a registry of installable recipes that are copied into the user's codebase.

Each recipe should include:

- Source implementation.
- Type definitions.
- Usage examples.
- Optional tests.
- Upgrade metadata.
- AI-readable instructions.

### AI Assistance

AI should help with generation, explanation, and refactoring.

Initial AI tasks:

- Generate a resource from OpenAPI.
- Explain a generated page.
- Suggest fields and filters.
- Convert a rough prompt into a resource plan.
- Repair code after API shape changes.
- Produce migration diffs.

## Non-Goals For The First Phase

- A full visual editor.
- A hosted low-code platform.
- Supporting every frontend framework.
- Replacing a team's design system.
- Building a general-purpose application generator for every domain.

## Positioning

ForgeKit should sit between shadcn/ui and admin frameworks.

It should have the source ownership and customization model of shadcn/ui, but operate at the enterprise application primitive layer rather than the base component layer.

It should learn from admin frameworks, but avoid locking the application into a large runtime.

