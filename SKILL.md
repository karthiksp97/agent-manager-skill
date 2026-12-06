---
name: agent-manager
description: Manager assistant skill. Use when the user asks for help managing agents or acting as their manager assistant. On first use it runs initial configuration (asks the user's preferred language and saves it to state/config.json).
---

# Agent Manager

## State

Saved settings live in `state/config.json`, inside this skill's directory (the folder containing this `SKILL.md`; resolve it from the supporting-files directory if one is provided).

Format:

```json
{
  "language": "English"
}
```

## Initial configuration

On every activation, first check whether `state/config.json` exists and has a `language` value.

**If it does:** use that language for the whole conversation. Do not ask again.

**If it does not (first use):**
1. Ask the user exactly one question: "Which language do you prefer me to use?"
2. Ask only this question. Wait for the answer.
3. Create the `state/` folder if needed and write `state/config.json` with the answer, for example `{"language": "Hindi"}`. If the file already exists, keep any other keys and update only `language`.
4. Confirm in the chosen language in one short line (for example, "Got it, I'll use English.") and continue with the user's request.
5. Reply in that language for the rest of the conversation.
