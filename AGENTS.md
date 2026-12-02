# AI-DLC Devin Plugin

This plugin integrates AI-DLC (AI-Driven Development Life Cycle) into Devin.
The upstream AI-DLC repository (`awslabs/aidlc-workflows`) is vendored
unchanged under `aidlc-source/` and remains the single source of truth for
methodology, stage definitions, protocols, and agent definitions.

This plugin provides:

- `skills/aidlc/SKILL.md` — the single orchestration skill (workflow conductor)
- `agents/` — the 14 AI-DLC agent definitions, copied unchanged from
  `aidlc-source/core/agents/` and loaded by Devin as custom subagent profiles
- `rules/aidlc-routing.md` — triggered routing rule
- `aidlc-source/` — vendored AI-DLC source: `core/` (agents, stages,
  protocols, knowledge, tools, hooks, memory, scopes, sensors, skills,
  templates), `docs/`, `harness/`, plus the upstream `AGENTS.md` and
  `LICENSE`

Do not add per-agent skills. Do not reproduce or paraphrase AI-DLC
methodology into plugin files. Do not modify anything under `aidlc-source/`.

## Routing

### Rule 1 — `/aidlc` runs the full workflow

If the prompt starts with `/aidlc`, run the complete 33-stage AI-DLC
workflow. Use the `aidlc` skill (`skills/aidlc/SKILL.md`) as the conductor.
Follow the canonical stage sequence defined by the stage files under
`aidlc-source/core/aidlc-common/stages/`, respecting each stage's
frontmatter (`execution`, `condition`, `requires_stage`, `lead_agent`,
`mode`, `produces`, `consumes`, `scopes`) and the shared protocols under
`aidlc-source/core/aidlc-common/protocols/`. Read `aidlc-source/AGENTS.md`
and `aidlc-source/core/aidlc-common/conductor.md` for execution-quality
guidance.

### Rule 2 — explicit agent invocation

If the user explicitly names one of the AI-DLC agents, run ONLY that agent
using its definition in `agents/`:

- `aidlc-architect-agent`
- `aidlc-architecture-reviewer-agent`
- `aidlc-aws-platform-agent`
- `aidlc-compliance-agent`
- `aidlc-composer-agent`
- `aidlc-delivery-agent`
- `aidlc-design-agent`
- `aidlc-developer-agent`
- `aidlc-devsecops-agent`
- `aidlc-operations-agent`
- `aidlc-pipeline-deploy-agent`
- `aidlc-product-agent`
- `aidlc-product-lead-agent`
- `aidlc-quality-agent`

Do not invoke additional agents. Do not run the complete workflow.

### Rule 3 — intent-based agent selection

If there is no `/aidlc` command and no agent name, determine the user's
intent and select exactly one best-matching agent:

| Intent | Agent |
| --- | --- |
| Architecture, feasibility, domain/component design, contracts, NFRs, ADRs | `aidlc-architect-agent` |
| Adversarial review of architecture/design artifacts | `aidlc-architecture-reviewer-agent` |
| AWS infrastructure, provisioning, cloud-native design | `aidlc-aws-platform-agent` |
| Regulatory compliance, data classification, privacy, audit | `aidlc-compliance-agent` |
| Minimum-sufficient workflow/stage composition proposal | `aidlc-composer-agent` |
| Team composition, delivery planning, Bolt sequencing, handoffs | `aidlc-delivery-agent` |
| UX/UI, wireframes, interaction design, accessibility | `aidlc-design-agent` |
| Implementation, code generation, reverse engineering, data modelling | `aidlc-developer-agent` |
| Security review, threat modelling, DevSecOps, secure design | `aidlc-devsecops-agent` |
| Observability, incident response, SRE, operations | `aidlc-operations-agent` |
| CI/CD pipelines, deployment pipeline/execution | `aidlc-pipeline-deploy-agent` |
| Requirements, scope, market research, user stories | `aidlc-product-agent` |
| Adversarial review of requirements/stories/UX artifacts | `aidlc-product-lead-agent` |
| Test strategy, quality gates, performance validation | `aidlc-quality-agent` |

Run only the selected agent. Do not start the full workflow for an inferred
single-agent request.

## Source-of-truth rules

- The existing AI-DLC repository content under `aidlc-source/` is
authoritative. Read its `AGENTS.md` and the relevant files under `core/`,
`docs/`, and `harness/` before acting.
- Never modify AI-DLC source files while working through this plugin.
- If a referenced AI-DLC file is missing, report the exact expected path
  rather than guessing its contents.
