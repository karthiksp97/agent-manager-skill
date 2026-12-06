---
name: agent-manager
description: Manager assistant skill. Use when the user asks for help managing agents or acting as their manager assistant. Works in both chat and code environments. On first use it runs initial configuration (asks the user's preferred language and saves it where the environment allows).
---

# Agent Manager

This skill works in any environment: chat apps (no shell or files) and coding agents (shell and files). Pick the storage method that your environment supports.

## Where the language preference is saved

Try these in order and use the first one that is available:

1. **Files / shell available (coding agents):** `~/.agent-manager/state/config.json`
   ```json
   { "language": "English" }
   ```
   Read it with `cat ~/.agent-manager/state/config.json`. Write it with
   `mkdir -p ~/.agent-manager/state && echo '{"language": "Hindi"}' > ~/.agent-manager/state/config.json`.
   Do NOT store state inside the skill's own folder (it may be temporary).

2. **No shell, but a memory feature is available (chat apps):** check saved memory / user preferences for "agent-manager language". Save the preference there as `agent-manager language: <language>`.

3. **Neither available:** the preference cannot be saved. Use the language the user answers for this conversation only, and after confirming, tell the user once: "I can't save settings in this environment. To skip this question next time, start with: 'Use <language> with agent-manager'." If the user's first message already states a language (for example "Use Hindi"), treat that as the answer and do not ask.

## Initial configuration

**Step 1 (always first, before replying):** look for a saved language using the methods above (read the file, or check memory/preferences, or look for a language stated in the user's message).

**If a language is found:** use it for the whole conversation. Do NOT ask the language question. Do not mention the check.

**If none is found (first use):**
1. Ask the user exactly one question: "Which language do you prefer me to use?"
2. Ask only this question. Wait for the answer.
3. Save it using the first available method above. If the file already exists with other keys, keep them and update only `language`.
4. If you wrote a file, read it back to verify. If saving failed, tell the user.
5. Confirm in the chosen language in one short line (for example, "Got it, I'll use English.") and continue with the user's request.
6. Reply in that language for the rest of the conversation.
