---
name: agent-manager
description: Manager assistant skill. Use when the user asks for help managing agents or acting as their manager assistant. On first use it runs initial configuration (asks the user's preferred language and saves it to ~/.agent-manager/state/config.json).
---

# Agent Manager

## State

Saved settings live at a fixed path in the user's home directory, so they persist across new chats, sessions and reinstalls of this skill:

```
~/.agent-manager/state/config.json
```

Do NOT store state inside the skill's own folder (it may be temporary).

Format:

```json
{
  "language": "English"
}
```

## Initial configuration

**Step 1 (always do this first, before replying to the user):** run a shell command to read the file, for example:

```
cat ~/.agent-manager/state/config.json
```

**If it exists and has a `language` value:** use that language for the whole conversation. Do NOT ask the language question. Do not mention the check.

**If the file is missing (first use):**
1. Ask the user exactly one question: "Which language do you prefer me to use?"
2. Ask only this question. Wait for the answer.
3. Save it with a shell command, for example:
   ```
   mkdir -p ~/.agent-manager/state && echo '{"language": "Hindi"}' > ~/.agent-manager/state/config.json
   ```
   If the file already exists with other keys, keep them and update only `language`.
4. Verify by reading the file back. If writing failed, tell the user.
5. Confirm in the chosen language in one short line (for example, "Got it, I'll use English.") and continue with the user's request.
6. Reply in that language for the rest of the conversation.
