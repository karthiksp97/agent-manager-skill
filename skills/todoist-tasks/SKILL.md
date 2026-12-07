---
name: todoist-tasks
description: Turns anything the manager gives (typed tasks, meeting audio/transcript, chat messages) into prioritized, ordered tasks in Todoist. Prioritizes first, then saves and reorders in that order. Also lists, completes, and reschedules tasks. Use for "add task", "action items from this meeting", "remind me", "what's on my list", "reorder my tasks".
---

# Todoist Tasks

Requires the `todoist` MCP connector (see `.mcp.json` and README). If Todoist tools are unavailable, say so and give the prioritized list as plain text.

## Inputs (any of these)
| Source | How to handle |
|---|---|
| Typed task(s) | Split into individual tasks |
| Meeting audio | Needs a transcript. Use one if provided or attached; if only raw audio is given and it can't be transcribed, ask for the transcript or a recording summary |
| Chat messages / pasted conversation | Extract requests, commitments, and follow-ups; note who asked and who owns each |

## Pipeline: always in this order
1. **Extract** action items only (skip discussion, FYIs). For each: title (verb-first), owner, due date, source (meeting/chat/person), context.
   - Meetings/chats: tag the person involved, e.g. "Send revised quote to Ravi (from Mon sales sync)".
   - Only tasks owned by the manager go to Todoist. Tasks for others: list separately and offer to add as "Waiting on <name>".
2. **Prioritize** using `skills/task-prioritizer` (urgency × impact × effort, plus who is asking: leadership/client > peer > self). Assign a rank 1..N and Todoist priority:
   - p1 = do today / blocking, p2 = this week / high impact, p3 = important, not urgent, p4 = low / someday.
3. **Show the ranked list** and ask for a quick OK or edits when the list has more than ~3 tasks or any ranking is a close call. For 1–3 clear tasks, save directly.
4. **Dedupe**: search existing Todoist tasks for similar titles; update instead of duplicating.
5. **Save in rank order**: create tasks highest rank first, with priority, due date, project, labels, and a description holding source and context.
6. **Reorder**: fetch the day's/project's open tasks (new + existing) and reorder them so the order matches the combined priority ranking (p1 first, then by due date, then rank). Use Todoist's reorder/move capability; if the connector can't reorder, say so and rely on priority + due dates.
7. **Confirm** with the final ordered list.

## Manage
- List: today, overdue, upcoming, by project/label.
- Complete, reschedule, edit; delete only on explicit request and after confirming.
- "Reorder my tasks": fetch all open tasks, re-run prioritization, apply the new order.

## Defaults
- Project: Inbox unless specified. Dates in the manager's timezone.
- No due date mentioned: ask once for important items, otherwise leave undated and priority p3/p4.

## Output format
```
Prioritized & saved to Todoist
1. [p1] Call vendor about CRM renewal — Today 4pm (Ops) — from Mon sync, asked by CEO
2. [p2] Send revised quote to Ravi — Wed (Sales) — from chat
3. [p3] Update call script — Fri (Team)
Not yours (waiting on others): Priya: share lead report
```
