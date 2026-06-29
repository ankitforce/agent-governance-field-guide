# Agent Governance Risk Model

The simplest useful model is:

Risk = action power x data sensitivity x autonomy x reversibility gap.

## Action Power

Low:

- summarize
- classify
- draft
- suggest

Medium:

- edit files
- create tickets
- run tests
- open pull requests

High:

- deploy
- send external messages
- spend money
- modify permissions
- execute code against production data

## Data Sensitivity

Low:

- public docs
- public repos
- generated examples

Medium:

- internal plans
- private drafts
- non-public business context

High:

- credentials
- customer data
- financial records
- regulated data
- subscriber or employee data

## Autonomy

Low:

- human starts every action
- human approves every write

Medium:

- agent can run multi-step workflows with approval gates

High:

- agent can trigger tools or external effects without real-time review

## Reversibility

Low risk:

- change can be undone quickly
- evidence is retained
- rollback is tested

High risk:

- action is external, public, financial, destructive, or hard to reverse

## Practical Rule

Any workflow with high action power, high data sensitivity, high autonomy, or poor reversibility needs human approval gates and strong evidence retention before launch.
