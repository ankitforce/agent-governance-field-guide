# Agent Tasks

## Task 1: Review A Workflow

Input:

- workflow name
- task boundary
- tools used
- data touched
- approval steps
- expected output

Output:

- readiness verdict: `ready`, `needs_controls`, or `not_ready`
- top 5 missing controls
- evidence required before launch
- rollback plan gaps

## Task 2: Draft A Risk Register

Input:

- workflow description
- tool list
- data classes
- owner

Output:

- JSON matching `schemas/agent-risk-register.schema.json`
- short explanation of the highest-risk action

## Task 3: Evidence Gap Analysis

Input:

- proposed agent task list
- current logs or artifacts

Output:

- actions without proof
- artifacts that should be retained
- recommended audit fields

## Task 4: Launch Readiness Summary

Input:

- completed risk register
- checklist answers

Output:

- launch recommendation
- blockers
- acceptable residual risks
- smallest next action
