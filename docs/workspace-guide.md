# Workspace Guide

Use this guide to create and maintain a workspace repository from this template.

> Replace this guide with end-user documentation for each derived workspace.

## Purpose and ownership

A workspace stores role guidance, decisions, and task skills. It does not own application code or company-wide policy.

Keep each requirement and procedure with its owner. Link to its source. Do not copy shared guidance.
Keep application commands and checks in application-owned skills. Keep database migration steps in DBA-owned skills.
Use the approved communication channel for cross-role release decisions and company-wide procedures.

## Create a workspace

1. Create a repository from this template with the visibility that the organization approves.
2. Set the repository name, description, URLs, and keywords in `package.json`.
3. Keep `private` set to `true` to prevent npm publication.
4. Update the root README with the workspace purpose, role, owner, and decision boundaries.
5. Replace this guide with documentation for the derived workspace.
6. Adapt `skill-template` for the derived workspace or remove it when it does not apply.
7. Keep credentials, private data, decrypted data, and runtime state out of Git.

The `private` package value controls npm publication. It does not control GitHub repository visibility.

## Repository layout

| Path                | Purpose                                                         |
| ------------------- | --------------------------------------------------------------- |
| `README.md`         | Introduces the workspace and its ownership boundaries.          |
| `AGENTS.md`         | Gives repository instructions to maintainers and coding agents. |
| `docs/`             | Contains end-user documentation and its index.                  |
| `specs/`            | Contains structured requirements and its index.                 |
| `skills/`           | Contains standard skills for workspace tasks.                   |
| `package.json`      | Defines package metadata and validation commands.               |
| `.knit/deploy.yaml` | Defines commands that Knit runs for branch pushes.              |

Read [the documentation index](README.md) for maintained documents. Read [the specifications index](../specs/README.md) for authoritative workspace requirements.

## Define roles and boundaries

Name the owner for each workspace task. State which decisions each role can make.
Name the owner for every other decision.
Name each skill's required inputs, expected results, and escalation contact.

Keep shared policy in its owning repository. Link to its source and name the owning team or role.
Record durable workspace decisions in indexed specifications.
Use GitHub Issues to name work owners and record status, blockers, and required actions.

## Create and maintain skills

Store each workspace task in `skills/<skill-name>/SKILL.md`.
Use lowercase letters, digits, and single hyphens in each skill name.
Match each skill folder name to its frontmatter `name` value.
Write a short `description` that states the task and when the skill applies.
Add `agents/openai.yaml` and set `policy.allow_implicit_invocation` to `false` for explicit invocation.

Write skill instructions in Markdown. Name the task owner, scope, prerequisites, procedure, stop conditions, and expected result.
Describe how to verify each required result.
Link to procedures in their owning repositories. Do not copy shared rules into a skill.
Add supporting files only when the task needs a maintained template, reference, or helper.

The template includes [skill-template](../skills/skill-template/SKILL.md). Use it to create one skill for an approved workspace task.
Confirm ownership, approvals, commands, targets, checks, and recovery steps with the task owner.

## Record decisions and task failures

Before you record a decision, check its owning repository and the existing workspace specifications.
Record only decisions that the workspace owns.
Add each new specification to `specs/README.md`.

Use the approved communication channel for cross-role communication and company-wide procedures.
Use GitHub Issues to name work owners and record blockers.
Follow the approved recovery procedure for the affected role.
Do not select a recovery or forward-fix option unless the responsible owner directs you to a documented procedure.

## Validate changes

Use Node.js 26 or later and npm 12 or later.
Run `npm ci` from the repository root to install locked dependencies.
Run `npm test` to validate the selected repository checks.

Run `npm run lint` for lint checks.
Run `npm run format:check` to check formatting.
Run `npm run format` to format files.
Run `npm run audit` for dependency checks.

The CI workflow runs `npm ci` and `npm test` on pushes and pull requests to `main`.
If installation fails, use the required Node.js and npm versions.
If validation fails, read the reported file and rule. Correct the source document and run `npm test` again.

## Deploy the workspace

Knit reads `.knit/deploy.yaml` at the pushed commit for branch pushes. It runs configured deployments and commands in order.

This repository uses the `dev` target and `/eliware/workspace-template` working directory. Knit runs `git pull`, `npm ci`, and `npm test` there.

The configured timeout is 300,000 milliseconds for each remote command. Confirm the target and working directory with the owner before adapting this configuration.

Read the [Knit configuration guide](https://github.com/eliware/knit/blob/main/docs/knit-config-guide.md) before you change `.knit/deploy.yaml`.

## Workspace data safety

Keep the repository's visibility at the level that the organization approves.
Keep credentials, secrets, private data, decrypted data, and runtime state out of Git.
Use an approved secret store for each secret value.
Do not put secret values in skills, examples, issues, or logs.
