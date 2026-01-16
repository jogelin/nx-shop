---
name: nx-conventions
description: Enforces Nx workspace conventions for running tasks, generating code, and managing project dependencies. Use when working with builds, tests, linting, or project structure.
---

# Nx Workspace Conventions

When working in this Nx monorepo, follow these conventions:

## Running Tasks

Always use Nx to run tasks instead of underlying tooling directly:

```bash
# Preferred
nx run <project>:<target>
nx run-many -t build test
nx affected -t lint

# Avoid
npm run build
jest
eslint .
```

## Generating Code

Use Nx generators for creating new code:

```bash
nx g @nx/react:component my-component --project=my-app
nx g @nx/js:lib my-lib
```

## Project Dependencies

- Check project dependencies using `nx graph`
- Respect module boundaries defined in `.eslintrc.json`
- Use `nx affected` to identify impacted projects

## Common Commands

| Task | Command |
|------|---------|
| Build all | `nx run-many -t build` |
| Test affected | `nx affected -t test` |
| Lint project | `nx run <project>:lint` |
| View graph | `nx graph` |
