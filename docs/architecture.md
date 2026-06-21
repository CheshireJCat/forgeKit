# Architecture Notes

These notes capture the first architecture hypothesis for ForgeKit.

## Architecture Goals

- Generate project-owned source code.
- Keep runtime dependencies small and explicit.
- Preserve type information from data source to UI.
- Allow recipes to be upgraded through structured metadata.
- Make generated code understandable to humans and AI tools.
- Support server-aware UI patterns from the beginning.

## Proposed Layers

### 1. Model Layer

The model layer describes business resources and their contracts.

Possible inputs:

- OpenAPI.
- GraphQL schema.
- Database schema.
- TypeScript types.
- Hand-authored resource manifest.
- Natural language converted into a draft manifest.

Output:

- A normalized resource model.
- Field definitions.
- Relations.
- Operations.
- Permissions.
- Validation hints.

### 2. Plan Layer

The plan layer converts a resource model into an application plan.

The plan should describe:

- Pages.
- Components.
- Data queries.
- Mutations.
- Actions.
- Permissions.
- Error states.
- Loading states.
- Generated files.

This layer is important because AI can review and modify a plan more reliably than raw generated code.

### 3. Recipe Layer

The recipe layer turns plans into source files.

A recipe is an installable source unit. It may contain:

- React components.
- Hooks.
- Server functions.
- Tests.
- Styles.
- Documentation snippets.
- Upgrade metadata.

Recipes should be designed for ownership. After installation, the user can edit the generated files.

### 4. Upgrade Layer

The upgrade layer helps teams keep source-owned code current.

It should support:

- Detecting installed recipes.
- Comparing local edits with registry changes.
- Producing merge-aware upgrades.
- Explaining breaking changes.
- Running codemods where useful.

## First Stack Assumption

The first implementation should likely target:

- React.
- TypeScript.
- Next.js or TanStack Start.
- Tailwind-compatible styling.
- shadcn-compatible component structure.

This is not a permanent framework commitment. It is a practical starting point with strong ecosystem alignment.

## CLI Shape

Potential commands:

```bash
forge init
forge add resource orders --from openapi.yaml
forge add primitive data-table
forge plan resource orders
forge explain app/orders
forge upgrade
forge doctor
```

## Manifest Sketch

```json
{
  "name": "orders",
  "kind": "resource",
  "source": {
    "type": "openapi",
    "path": "./openapi.yaml",
    "operationPrefix": "orders"
  },
  "fields": [],
  "views": ["list", "detail", "create", "edit"],
  "actions": ["export", "approve", "archive"],
  "permissions": {
    "read": "orders:read",
    "write": "orders:write"
  }
}
```

## Open Questions

- Should ForgeKit own a tiny runtime, or generate framework-native code only?
- How much should be stored in manifests after generation?
- What is the right boundary between AI planning and deterministic code generation?
- Should the first product be a CLI, a registry, or a local studio?
- Should generated code optimize for minimal files or explicit structure?

