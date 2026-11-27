# Workspace Guide

Use this guide to create and maintain a private workspace repository from this template.

> Replace this guide with end-user documentation for each derived workspace.

## Purpose and ownership

A workspace repository stores role guidance, decisions, and task skills. It does not own application code or company-wide policy.

Keep each requirement and procedure with its owner. Refer to shared guidance from its source.
Keep application commands and checks in application-owned skills. Keep database migration steps in DBA-owned skills.
Use the approved communication channel for cross-role release decisions and company-wide procedures.

## Create a workspace repository

1. Create a private repository from this template.
2. Set the repository name, description, URLs, and keywords in `package.json`.
3. Keep `private` set to `true`. This value prevents npm publication.
4. Update the root README with the workspace purpose, role, owner, and decision boundaries.
5. Replace this guide with documentation for the derived repository.
6. Replace or remove each sample skill before you use it.
7. Keep secrets, private data, decrypted data, and runtime state out of Git.

The repository contains these maintained areas:

| Path           | Purpose                                                               |
| -------------- | --------------------------------------------------------------------- |
| `README.md`    | Introduces the workspace and its ownership boundaries.                |
| `AGENTS.md`    | Gives repository-level instructions to maintainers and coding agents. |
| `docs/`        | Contains end-user documentation for the workspace.                    |
| `specs/`       | Contains structured requirements and its index.                       |
| `skills/`      | Contains standard skills for workspace tasks.                         |
| `package.json` | Defines the private package metadata and validation commands.         |

## Define roles and boundaries

Name the owner for each local task. State which decisions each role can make.
Name the owner for every other decision.
Name required inputs, expected results, and escalation contacts for each skill.

Keep shared policy in its owning repository. Link to the source document and identify the owning team or role.
Record durable workspace decisions in indexed specifications.
Use GitHub Issues to name work owners and record status, blockers, and required actions.

## Create and maintain skills

Store each workspace task in `skills/<skill-name>/SKILL.md`.
Use lowercase letters, digits, and single hyphens in each skill name.
Make each skill directory name match the `name` value in its YAML frontmatter.
Write a short `description` that states the task and when the skill applies.
Use `agents/openai.yaml` for interface metadata and set `policy.allow_implicit_invocation` to `false` for explicit-only invocation.

Write skill instructions in Markdown.
Name the owner, scope, prerequisites, and required checks.
Keep essential limits and decision boundaries in `SKILL.md`.
Link to procedures in their owning repositories. Do not copy them.
Add supporting files only for task guidance that the skill needs.

The template includes these example skills:

| Skill                          | Purpose                                                              |
| ------------------------------ | -------------------------------------------------------------------- |
| `deploy-component`             | Shows a component deployment with owner-provided values and checks.  |
| `application-schema-migration` | Shows an application deployment that waits for DBA migration checks. |

These examples are incomplete. Replace them with approved guidance before use.
Confirm task ownership, approval requirements, commands, targets, checks, and recovery options with their owners.

## Task failures

Use the approved communication channel for cross-role communication and company-wide procedures.
Use GitHub Issues to name work owners and record status, blockers, and required actions.
Follow the approved recovery procedure for the affected role.
Do not select a recovery or forward-fix option unless the responsible owner directs you to a documented procedure.

## Validate changes

Use Node.js 26 or later and npm 12 or later.

Run `npm ci` from the repository root to install locked dependencies.

Run `npm test` to validate all selected repository checks.

Run `npm run lint` for lint checks.

Run `npm run format:check` to check formatting.

Run `npm run format` to format files.

Run `npm run audit` for dependency checks.

The CI workflow runs `npm ci` and `npm test` on pushes and pull requests to `main`.
If installation fails, install the required Node.js and npm versions.
If validation fails, read the reported file and rule. Correct the source document and run `npm test` again.

## Workspace information

Keep the repository private. Keep credentials, secrets, decrypted data, private information, and machine-specific state out of Git.
Use an approved secret store for secret values. Do not put secret values in skills, examples, issues, or logs.
