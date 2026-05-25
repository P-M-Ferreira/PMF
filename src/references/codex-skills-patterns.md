# Codex Skill Patterns

Use this reference when building or maintaining a Codex-compatible skill.

## Naming Pattern

- Use lowercase letters, numbers, and single hyphens.
- Keep names short and task-oriented.
- Avoid host-prefixed names.

## Description Pattern

- Describe what the skill does.
- Include natural trigger context such as when asked, whenever needed, or when the task requires.
- Include scope boundaries and key exclusions.

## Boundary Pattern

- Define when to activate the skill.
- Define nearby tasks that should not activate it.
- Keep boundaries tied to user intent and deliverables.

## Workflow Pattern

- Start with task confirmation and input checks.
- Use ordered steps for execution-critical procedures.
- Separate reusable detail into references.
- Define observable outputs and completion criteria.

## Validation Pattern

- Run `npm run validate` after changing skill, docs, packaging, or release-boundary files.
- Resolve validation failures before packaging or release work.

## Packaging Pattern

- Keep plugin manifests aligned with skill name, version, and description.
- Exclude intake and bootstrap artifacts from release assets.
