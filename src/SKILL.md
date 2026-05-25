---
name: codex-skills
description: Use this skill when asked to create, refine, or maintain Codex-compatible agent skills, including SKILL.md authoring, activation boundaries, references, fixtures, and packaging metadata.
---

# Codex Skills

This skill helps agents create and maintain high-quality Codex-compatible skill packages.

## When To Use

- The user asks for a new Codex skill from a goal or rough intake.
- The user asks to improve trigger boundaries, workflow quality, or output criteria for an existing skill.
- The user asks to update references, fixtures, or plugin manifests for a Codex skill package.

## When Not To Use

- The request is only for ordinary application feature coding unrelated to skill authoring.
- The request needs host-specific behavior that is not Codex-compatible.
- The user asks for policy or legal review outside skill maintenance scope.

## Required Inputs

- A clear task goal for the skill capability.
- Any constraints on scope, tools, or allowed outputs.
- Existing skill files when modifying an established skill.

## Core Workflow

1. Confirm the task is skill-authoring or skill-maintenance work.
2. Define activation and non-activation boundaries in concrete prompt terms.
3. Draft or update `SKILL.md` with portable frontmatter and a runnable workflow.
4. Move durable detail into focused files under `src/references/`.
5. Add or update skill verification fixtures under `src/test-fixtures/` when behavior expectations change.
6. Keep plugin manifests aligned with the skill name and purpose.
7. Run validation and resolve failures before finalizing.

## Reference Loading Guidance

- Load `src/references/codex-skills-patterns.md` for naming, trigger, boundary, and packaging patterns.
- Load fixture prompts only when testing activation behavior.

## Output Expectations

- Updated `src/SKILL.md` with clear scope boundaries.
- Any required reference, fixture, or manifest updates for the same change.
- Successful validation output with unresolved risks explicitly stated.

## Completion Criteria

- The skill description clearly states when to use and when not to use it.
- Workflow steps are executable without hidden context.
- References and fixtures match the current skill behavior.
- `npm run validate` passes.
