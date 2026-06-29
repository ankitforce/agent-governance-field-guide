# Agent Governance Launch Checklist

Use this before moving an agent workflow from demo to real use.

## Scope

- [ ] The task boundary is written in one sentence.
- [ ] The workflow has a named human owner.
- [ ] The agent has a clear stop condition.
- [ ] The workflow has an explicit “do not do” list.

## Tools

- [ ] Every tool is listed.
- [ ] Each tool is marked read-only, write-with-approval, or write-without-approval.
- [ ] Write tools have approval gates.
- [ ] Tool failures have retry limits.
- [ ] Long-running tools have timeouts.

## Data

- [ ] Data classes are listed.
- [ ] Sensitive data is identified.
- [ ] Export or sharing boundaries are stated.
- [ ] The workflow avoids unnecessary data access.

## Cost

- [ ] Token, time, retry, and dollar limits are set.
- [ ] A human owner receives cost alerts.
- [ ] Runaway loops have a kill switch.

## Evidence

- [ ] The workflow produces completion evidence.
- [ ] Logs identify action, time, tool, approval, and result.
- [ ] Screenshots or snapshots are retained for UI actions.
- [ ] Public or external outputs are verified after creation.

## Recovery

- [ ] There is a pause path.
- [ ] There is a resume path.
- [ ] There is a rollback path for every write action.
- [ ] Failed runs produce a readable handoff.

## Decision

- [ ] Ready for production.
- [ ] Ready for limited pilot.
- [ ] Not ready. Missing controls are listed.
