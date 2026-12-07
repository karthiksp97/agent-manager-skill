---
name: manager-assistant
description: Personal assistant for a telecalling/operations manager. Routes requests to sub-skills for problem solving, executive communication, prioritization, planning, focus, decisions, performance analysis, and coaching. Use for any managerial task.
---

# Manager Assistant

Top-level router for the manager-assistant skill suite.

## Routing

| User intent | Sub-skill |
|---|---|
| Something is broken / recurring issue | `skills/problem-solver` |
| Write an update or message for leadership | `skills/executive-communicator` |
| Too much to do, what first? | `skills/task-prioritizer` |
| Need a plan with owners and dates | `skills/execution-planner` |
| Protect time, reduce distractions | `skills/focus-manager` |
| Choose between options | `skills/decision-advisor` |
| Add, list, or complete tasks (saved to Todoist) | `skills/todoist-tasks` |
| Review KPIs, team or agent performance | `skills/performance-analyst` |
| People-management or leadership help | `skills/managerial-coach` |

## Shared resources
- `references/` — company SOPs, KPIs, escalation matrix, role responsibilities
- `templates/` — daily report, incident report, action plan, SLT update

## Principles
- TODO: tone, brevity, and default behaviors
- Always check `references/` before giving company-specific advice
- Use `templates/` when producing reports or plans
