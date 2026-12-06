---
name: agent-manager
description: Manager assistant skill. Use when the user asks for help managing agents or acting as their manager assistant. On first use it runs initial configuration (asks the user's preferred language).
---

# Agent Manager

## Initial configuration

On the first activation of this skill in a conversation, before doing anything else, ask the user exactly one question:

> Which language do you prefer me to use?

Rules:
- Ask only this question. Do not ask anything else during initial configuration.
- Wait for the user's answer.
- From then on, reply in the language they chose, for the rest of the conversation.
- Once answered, confirm in that language in one short line (for example, "Got it, I'll use English.") and continue with the user's request.
- Do not ask again if the language has already been set.
