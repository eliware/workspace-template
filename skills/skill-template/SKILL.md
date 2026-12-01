---
name: skill-template
description: Create a focused task skill for a role-specific workspace.
---

# Create a workspace skill

Use this skill to create or update one task skill in a workspace derived from this template.

## Define the task

Read the workspace instructions, task issue, and requirements owned by the task's role.

Name one task, its accountable owner, its scope, required inputs, expected result, approval needs, and stop conditions.

Ask the owner about missing decisions. Do not invent commands, targets, permissions, or recovery steps.

Link to requirements and procedures in their owning repositories. Do not copy shared rules into the skill.

## Write the skill

Use a lowercase, hyphenated name that describes one task. Create `skills/<skill-name>/SKILL.md` and match its frontmatter `name` to the folder name.

Write a short `description` that states the task and when the skill applies. Include only guidance that changes the agent's decisions or actions.

Use direct instructions. Name the task owner, scope, prerequisites, procedure, stop conditions, and required result.

Create `skills/<skill-name>/agents/openai.yaml`. Set `interface.display_name` and `interface.short_description`. Set `policy.allow_implicit_invocation` to `false`.

Add supporting files only when the skill needs a maintained template, reference, or helper. Link each supporting file from the skill.

## Validate the skill

Update the workspace documentation index when the skill changes its task list. Remove sample content that does not apply to the derived workspace.

Run `npm run format` and `npm test` from the workspace root. Fix reported skill or index errors, then run `npm test` again.

Report the skill path, owner decisions, validation results, and unresolved questions.
