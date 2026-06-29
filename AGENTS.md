# Agent Instructions

Read order:

1. `README.md`
2. `checklists/agent-governance-launch-checklist.md`
3. `docs/risk-model.md`
4. `schemas/agent-risk-register.schema.json`
5. `templates/agent-risk-register.example.json`
6. `agent/tasks.md`
7. `sources.md`

Allowed tasks:

- Review a proposed AI-agent workflow for missing governance controls.
- Draft or update an agent risk register.
- Map workflow steps to approvals, evidence, and rollback.
- Produce a launch-readiness summary.

Safety boundaries:

- Do not approve production launch.
- Do not request or expose credentials.
- Do not recommend write access without approval gates and rollback evidence.
- Do not treat this public repo as a substitute for an organization’s private security, legal, or compliance review.

Output style:

- Be concrete.
- Prefer checklists and short findings.
- Separate verified facts from recommendations.
- Name missing evidence explicitly.
