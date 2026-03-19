# cursor-rules

A portable library of Cursor rule markdown files for Java projects.

## Installation
Copy the `.cursor/rules/*.md` files into your Cursor project.

## Using a rule
Reference a rule by its filename (without `.md`) prefixed with `@`.

Examples:
- `Generate an ADR ... with @030-architecture-adr-general`
- `Create a user story ... using @014-agile-create-user-story`

## Behaviours
Some files are "behaviours" (for example `@behaviour-consultative-interaction`). You can reference them the same way (`@...`) to customize how other rules behave.
