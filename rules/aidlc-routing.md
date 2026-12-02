---
description: "AI-DLC routing: /aidlc runs the full 33-stage workflow, an explicit aidlc-* agent name runs only that agent, otherwise infer intent and select exactly one agent."
trigger: model_decision
---

# AI-DLC Routing Rule

This plugin vendors the AI-DLC engine under `aidlc-source/` (source of truth:
`awslabs/aidlc-workflows`). The orchestrator is `skills/aidlc/SKILL.md`;
the 14 agent profiles live in `agents/` as unchanged copies of
`aidlc-source/core/agents/`.

Apply these rules in order:

1. **Prompt starts with `/aidlc`** — run the complete 33-stage AI-DLC
   workflow via the `aidlc` skill. Follow the canonical stage order and
   each stage file's frontmatter conditions under
   `aidlc-source/core/aidlc-common/stages/`. Do not substitute a single
   agent for the workflow.
2. **User explicitly names an `aidlc-*` agent** — run ONLY that agent from
   `agents/`. No additional agents, no full workflow.
3. **Otherwise** — infer intent and select exactly one best-matching agent
   (see the intent table in the plugin `AGENTS.md`). Run only that agent.

The `SKILL.md` orchestrator handles all inter-agent delegation; agents never
invoke each other directly. Treat `aidlc-source/` as read-only reference
material and never modify it.
