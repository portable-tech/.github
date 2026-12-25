<!--
Title: a conventional commit, e.g. "feat: serve admin API at /api/admin".
First line below: what this changes and why, in one sentence.
-->


<!--
Link the issue this PR finishes. A task from an implementation plan closes its own sub-issue:
  Closes portable-tech/project-tracking#123
Only mention a larger parent ticket ("Part of portable-tech/project-tracking#100"); its owner closes it after review.
No ticket (typo, dependency bump)? Replace the line with: No issue: <reason>
-->
Closes portable-tech/project-tracking#

## What
- 

## Tested
- 
- **Not tested:** 

## Rollout
<!-- Migrations, new env vars or secrets, deploy order, manual steps, rollback. Delete if none. -->

<!-- Keep the section for your repo, delete the others. -->

### Database and config (portable-backend)
<!-- Migration name and whether it is additive (expand/contract); new env vars and secrets; queue or worker changes. -->

### Terraform plan (portable-iac)
<!-- Environment; the "Plan: x to add, y to change, z to destroy" line; anything destroyed or replaced and why; who applies it and when. -->

### Release (frontend-sdk)
<!-- Version bump (patch / minor / major), CHANGELOG entry, breaking changes and how to upgrade. -->

### Screens (portable-frontend)
<!-- Screenshots or a short clip for UI changes; new CSP hosts. -->
