# AI-DLC Devin Plugin

A [Devin CLI](https://devin.ai) plugin that integrates
[AI-DLC](https://github.com/awslabs/aidlc-workflows) (AI-Driven Development
Life Cycle). The upstream AI-DLC engine is vendored unchanged under
`aidlc-source/` and remains the source of truth; the plugin adds Devin
routing, one orchestration skill, and the 14 AI-DLC agents as custom
subagent profiles.

## Repository layout

```
aidlc-plugin/
├── .devin-plugin/
│   └── plugin.json          # Devin plugin manifest
├── AGENTS.md                # Always-on routing rules (Rules 1–3)
├── README.md
├── rules/
│   └── aidlc-routing.md     # Triggered routing rule
├── skills/
│   └── aidlc/
│       └── SKILL.md         # The single workflow conductor skill
├── agents/                  # 14 AI-DLC agent definitions (unchanged copies)
│   ├── aidlc-architect-agent.md
│   ├── aidlc-architecture-reviewer-agent.md
│   ├── aidlc-aws-platform-agent.md
│   ├── aidlc-compliance-agent.md
│   ├── aidlc-composer-agent.md
│   ├── aidlc-delivery-agent.md
│   ├── aidlc-design-agent.md
│   ├── aidlc-developer-agent.md
│   ├── aidlc-devsecops-agent.md
│   ├── aidlc-operations-agent.md
│   ├── aidlc-pipeline-deploy-agent.md
│   ├── aidlc-product-agent.md
│   ├── aidlc-product-lead-agent.md
│   └── aidlc-quality-agent.md
└── aidlc-source/            # Vendored awslabs/aidlc-workflows (read-only)
    ├── AGENTS.md
    ├── LICENSE
    ├── core/                # agents, aidlc-common/{stages,protocols},
    │                        # knowledge, tools, hooks, memory, scopes,
    │                        # sensors, skills, templates
    ├── docs/                # User guide, harness engineering, reference
    └── harness/             # Per-harness manifests (claude, codex, copilot,
                             # cursor, kiro, kiro-ide, opencode)
```

## Installation

### From a local folder (development)

```bash
devin plugins install --local ./aidlc-plugin
```

Local-folder plugins are linked to the folder, so edits apply on the next
session without an update step.

### From GitHub (team sharing)

Push this repository to GitHub, then each teammate installs it:

```bash
devin plugins install VijayKumar030/devin-plugin
```

If the plugin lives in a subfolder of a larger repo, append the subfolder
path:

```bash
devin plugins install VijayKumar030/devin-plugin#aidlc-plugin
```

Installing records the plugin in your personal manifest in Devin Cloud, so
it loads on every machine you sign in to and in cloud sessions. Pass
`--local` to keep an install on one machine only.

### Verifying the install

```bash
devin plugins list          # shows aidlc-plugin and its version
devin plugins info aidlc-plugin   # shows skills, rules, and agents
```

## Usage

### `/aidlc` — full workflow

```
/aidlc build a customer portal with SSO and audit logging
```

The `aidlc` skill acts as conductor and runs the complete 33-stage AI-DLC
workflow in canonical order — initialization, ideation, inception,
construction, operation — honoring each stage file's frontmatter
conditions, scope applicability, dependencies, and approval gates. Workflow
state is maintained in `aidlc-docs/aidlc-state.md` in the target project and
decisions are logged to `aidlc-docs/audit.md`.

### Explicit agent invocation

Name an agent directly to run only it:

```
aidlc-developer-agent design the data model for the orders service
aidlc-architect-agent review the domain boundaries for checkout
aidlc-quality-agent define the test strategy for the payment flow
```

Only the named agent runs — no other agents, no full workflow.

### Intent-based routing

With no `/aidlc` command and no agent name, Devin infers intent and selects
exactly one agent:

| You ask about… | Agent selected |
| --- | --- |
| Architecture, feasibility, contracts, NFRs, ADRs | `aidlc-architect-agent` |
| Reviewing architecture/design artifacts | `aidlc-architecture-reviewer-agent` |
| AWS infrastructure and provisioning | `aidlc-aws-platform-agent` |
| Compliance, privacy, data classification | `aidlc-compliance-agent` |
| Minimum-sufficient workflow proposal | `aidlc-composer-agent` |
| Delivery planning, team formation, Bolt sequencing | `aidlc-delivery-agent` |
| UX/UI, wireframes, accessibility | `aidlc-design-agent` |
| Implementation, code, reverse engineering | `aidlc-developer-agent` |
| Security review, threat modelling | `aidlc-devsecops-agent` |
| Observability, incidents, SRE | `aidlc-operations-agent` |
| CI/CD and deployment pipelines | `aidlc-pipeline-deploy-agent` |
| Requirements, scope, user stories | `aidlc-product-agent` |
| Reviewing requirements/stories/UX | `aidlc-product-lead-agent` |
| Test strategy, quality gates, performance | `aidlc-quality-agent` |

## Updating the plugin

- **GitHub install:** `devin plugins update aidlc-plugin` re-fetches the
  latest version. Team members pick up changes on their next
  `devin plugins update` (or session start).
- **Local install:** edits are live — no update needed.
- **Refreshing the vendored AI-DLC source:** re-copy `core/`, `docs/`, and
  `harness/` from a fresh clone of `awslabs/aidlc-workflows`, refresh
  `agents/` from `core/agents/`, bump `version` in
  `.devin-plugin/plugin.json`, and commit. Never hand-edit files under
  `aidlc-source/` — they must stay byte-identical to upstream.

## Notes

- `aidlc-source/` is read-only reference material for the plugin. The
  upstream `aidlc-*.ts` engine under `core/tools/` documents canonical
  behavior; the `aidlc` skill conducts the workflow in Devin using the
  stage definitions directly.
- Agent frontmatter is preserved verbatim from upstream (including fields
  such as `tier`, `examples`, and `disallowedTools` that are meaningful to
  other harnesses). Devin uses `name` and `description` for subagent
  selection.
