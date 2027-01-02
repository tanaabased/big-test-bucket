# Agent instructions

## Scope

Maintain the shared GitHub sandbox here. Change integration scenarios in the projects that own them.

## Organization

Keep current instructions in README.md and CONTRIBUTING.md. Preserve REPORT.md, REPORT-0.2.3.md, LIMERICK.md and the custom debug card preview byte for byte.

## Making changes

Follow [Contributing](CONTRIBUTING.md) for Bun setup and issue form changes. Use Canon's task templates for the standard forms. Trace changes to fixture names or form fields through their consumers first. The `agent-system-test-` prefix is intentional.

Work locally. Don't start disposable runs or change live repository state as a side effect of validation.

## Validation

Run `bun run lint`, `bun run format:check` and `git diff --check`. Check changed links and parse changed YAML. Report any missing external evidence separately.
