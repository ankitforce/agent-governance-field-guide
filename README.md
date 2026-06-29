# Agent Governance Field Guide

This repository accompanies the Substack post: **Agent Governance Is the Product Surface**.

Canonical article: https://ankitkumar3514.substack.com/p/agent-governance-is-the-product-surface

## What This Is

A practical field guide for deciding whether an AI-agent workflow is trusted enough to run beyond a demo.

It focuses on the governance surface around agent work:

- task boundaries
- tool permissions
- data access
- approval gates
- cost controls
- evidence artifacts
- recovery and rollback
- ownership

## Start Here

1. Read [checklists/agent-governance-launch-checklist.md](checklists/agent-governance-launch-checklist.md).
2. Use [templates/agent-risk-register.example.json](templates/agent-risk-register.example.json) as a starting point.
3. Validate your own register against [schemas/agent-risk-register.schema.json](schemas/agent-risk-register.schema.json).
4. Ask an agent to follow [agent/tasks.md](agent/tasks.md) for review or implementation support.

## What Humans Can Use

- A launch checklist for agent workflows.
- A compact risk model.
- A JSON schema for repeatable workflow review.
- A worked example risk register.
- Source notes for the article.

## What Agents Can Do

Agents can:

- review a proposed workflow against the checklist
- draft a risk register
- identify missing approvals or rollback paths
- produce a launch-readiness summary
- suggest evidence artifacts for verification

Agents must not:

- approve production deployment
- request credentials
- bypass human review
- infer private policy from this public repo

## Intentionally Excluded

This repo does not include private Substack drafts, cookies, analytics, subscriber data, local paths, or automation scripts.
