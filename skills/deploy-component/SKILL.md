---
name: deploy-component
description: Deploy one released component version to one environment.
---

# Deploy an application component

## Purpose

Deploy one released component version to one environment.

## Owner and scope

**Owner:** [SET COMPONENT OWNER]. Escalation owner: Eli.

The component owner supplies each target, version, artifact, command, and check. Operations owns the release sequence and release decision. Eli handles escalation and selects each recovery or forward-fix option. Record each result in the release issue. Verify each result before you continue. This procedure does not authorize deployment.

## Prerequisites

- Operations approved the release and recorded the change window in the release issue.
- The release issue names the component owner and on-call contact.
- The release issue names the component, target, environment, and approved version.
- The release issue records the exact artifact and its SHA-256 digest.
- The component owner recorded and tested the deployment command.
- The component owner recorded health checks and expected results.
- The component owner recorded supported recovery options and verification steps.
- The operator can contact the component owner, Operations, and Eli during the change window.
- The component owner supplied the target health check and its expected result.
- The release issue links to the component owner's approved deployment skill in its repository.
- Read the [Operations release guidance](https://github.com/eliware/operations/blob/main/docs/README.md#release-and-production-authorization).

## Procedure

- If any bracketed template value remains, stop and update this skill before deployment.
- Read the approved release issue and linked operating procedures.
- Confirm that the release issue records approval and the change window.
- If approval or the change window is missing, stop and contact Operations and Eli.
- Confirm that the release issue names the component, target, version, artifact, and digest.
- If required values are missing, stop and ask the component owner to update the release issue.
- Confirm that the deployment tool can access the target environment.
- If the tool cannot access the target, stop and contact the component owner and Eli.
- Select the approved version and target environment in the deployment tool.
- Confirm that the plan shows the approved version and target environment.
- Examine the deployment plan.
- Confirm that the component, target, version, and artifact match the release issue.
- Record the plan result in the release issue.
- If any plan value does not match, stop and contact the component owner and Operations.
- Run the component owner's recorded deployment command.
- Confirm that the deployment tool reports success for the approved target and version.
- Run each health check that the component owner recorded.
- Confirm that each health check returns its expected result.
- Check the component logs for startup errors.
- Confirm that the logs contain no startup errors.
- Record the target, version, artifact digest, checks, and time in the release issue.
- If deployment or a check fails, stop and record the last confirmed state.
- If a check fails, ask Eli which documented recovery or forward-fix option to use.
- Do not select or run a recovery or forward fix before Eli directs it.
- If Eli directs an option, follow its documented procedure and checks.
- If the change window is at risk or has ended, stop and contact Eli and Operations.
