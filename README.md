# ForgeKit

ForgeKit is an early-stage exploration of an AI-native application toolkit for source-owned enterprise frontends.

[简体中文](README.zh-CN.md)

It is not trying to be another component library, admin framework, or JSON-driven low-code runtime. The goal is to help teams generate, own, evolve, and govern real application source code from business models, APIs, design systems, and product intent.

## Why

Modern frontend teams already have excellent building blocks:

- UI primitives such as Radix UI and Ark UI.
- Source-owned component recipes such as shadcn/ui.
- Full-stack React frameworks with server functions and streaming.
- Admin frameworks with CRUD and resource abstractions.
- AI tools that can generate useful first drafts.

The gap is what happens after the first draft.

Enterprise applications need permissions, data contracts, audit trails, workflows, bulk actions, validation, migrations, design consistency, and long-term maintainability. ForgeKit starts from that problem space.

## Core Idea

ForgeKit should generate and maintain application primitives as project-owned source code.

Instead of hiding the product inside a runtime, ForgeKit should produce code that teams can read, review, customize, test, and upgrade.

```bash
forge add resource orders --from openapi.yaml
forge add audit-log
forge add approval-flow
forge explain app/orders
forge upgrade data-table --merge
```

## Principles

- Source-owned by default.
- AI-assisted, not AI-magic.
- Business primitives over visual widgets.
- Server-aware from the beginning.
- Headless behavior before styling.
- Design-system friendly, not design-system captive.
- Easy to start, explicit when scaling.
- Governable for large teams.

## Initial Product Shape

ForgeKit will likely contain four layers:

- **Primitives**: Headless behavior and interaction contracts.
- **Recipes**: Source-distributed UI implementations.
- **Resources**: Enterprise application patterns such as list, form, detail, action, permission, audit, and workflow.
- **Compiler**: AI and schema-assisted generation from OpenAPI, database models, natural language, and existing code.

## Status

This repository is currently in the product-definition stage. The first milestone is to define the architecture, core primitives, and developer experience before committing to a runtime implementation.

## Documents

- [Vision](docs/vision.md)
- [Product Plan](docs/product-plan.md)
- [Architecture Notes](docs/architecture.md)
- [Roadmap](docs/roadmap.md)
