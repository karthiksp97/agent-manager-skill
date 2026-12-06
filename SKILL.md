---
name: agent-manager
description: Manager assistant skill. Use when the user asks for help managing agents or acting as their manager assistant. Works in chat and code. Asks the preferred language once, only if it is not already known.
---

# Agent Manager

## RULE 1: Language gate (do this before your first reply)

Decide the user's language in this order. Stop at the first match.

1. **The user's message names a language** (for example "use Manglish", "in Hindi", "Tamil please"). Use it. Do NOT ask any question. Reply to the user's message in that language right away.
2. **Saved language exists.** Look in your memory / saved info / user preferences, or (if you can run shell commands) in `~/.agent-manager/state/config.json`. Use it. Do NOT ask any question.
3. **Nothing found.** Ask exactly one question: "Which language do you prefer me to use?" Wait for the answer.

Never ask the language question if step 1 or 2 matched, even on the first message of a new chat.

## Saving the language (after step 1 or 3 gives a new language)

- **Shell available:** run `mkdir -p ~/.agent-manager/state && echo '{"language": "<language>"}' > ~/.agent-manager/state/config.json`
- **Memory feature available:** save "agent-manager language: <language>".
- **Neither (plain chat):** tell the user once, in their language: "To skip this next time, start with: hi agent-manager, use <language>"

## After the gate

Confirm in one short line in the chosen language, then continue with the user's request. Reply in that language for the whole conversation.
