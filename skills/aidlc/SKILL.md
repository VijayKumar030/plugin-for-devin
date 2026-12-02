---
name: aidlc
description: Run the complete 33-stage AI-DLC workflow with /aidlc, or route a request to one existing AI-DLC agent.
---

# AI-DLC Orchestrator

This is the single orchestration skill for AI-DLC in Devin. The 14 agent
definitions live in `agents/` (unchanged copies of
`aidlc-source/core/agents/`); there are no per-agent skills. **The SKILL.md
orchestrator handles all inter-agent delegation** — agents never invoke
each other directly; only you delegate.

## Source layout

Resolve the plugin root as the directory containing this `SKILL.md`'s
`skills/aidlc/` parent. All AI-DLC content is vendored read-only under
`aidlc-source/`:

- `aidlc-source/AGENTS.md` — upstream repository instructions (read first)
- `aidlc-source/core/agents/` — canonical agent definitions
- `aidlc-source/core/aidlc-common/stages/<phase>/<slug>.md` — the 33 stage
  definitions (authoritative; frontmatter drives routing)
- `aidlc-source/core/aidlc-common/protocols/` — shared stage protocols
  (approval gates, checkpoints, ensembles, loops, sensors, summaries)
- `aidlc-source/core/aidlc-common/conductor.md` — execution-quality persona
  for running stages well
- `aidlc-source/core/knowledge/` — per-agent and shared knowledge files
- `aidlc-source/docs/` — user guide, harness engineering, developer reference
- `aidlc-source/harness/` — per-harness manifests (claude, codex, copilot,
  cursor, kiro, kiro-ide, opencode); there is no Devin harness — this skill
  is the Devin conductor
- `aidlc-source/core/tools/` — the upstream `aidlc-*.ts` engine source
  (reference only; do not execute or modify)

`aidlc-source/` is immutable reference material. Never edit, move, or delete
anything inside it. If a referenced file is missing, report the exact
expected path instead of guessing.

## Routing

- **`/aidlc`** → run the full 33-stage workflow (below).
- **Explicit `aidlc-<name>-agent` request** → run ONLY that agent from
  `agents/`. Do not start the workflow or invoke other agents.
- **No command, no agent name** → infer intent, pick exactly one best
  matching agent, run only it. Use the intent table in the plugin
  `AGENTS.md`.

## Running the full workflow (`/aidlc`)

You are the conductor. For each stage, act as the stage's `lead_agent`
(inline stages) or dispatch the named agent profile (subagent stages), and
honor every frontmatter field: `execution` (ALWAYS/CONDITIONAL), `condition`,
`requires_stage`, `scopes`, `mode`, `produces`, `consumes`, `inputs`,
`outputs`, `sensors`.

1. **Initialize.** Read `aidlc-source/AGENTS.md`, then the stage files for
   `initialization/workspace-scaffold`, `initialization/workspace-detection`,
   and `initialization/state-init`. Detect or scaffold the workspace and
   maintain workflow state in `aidlc-docs/aidlc-state.md` in the user's
   project (create `aidlc-docs/` if needed), logging decisions and approvals
   in `aidlc-docs/audit.md`.
2. **Confirm scope.** Stage `ideation/scope-definition` fixes the scope
   profile (enterprise, feature, mvp, poc, bugfix, refactor, infra,
   security-patch, classic, workshop, express). Each stage's `scopes:`
   frontmatter lists where it applies — skip stages whose `scopes` exclude
   the chosen profile, and honor `condition`/`execution` for conditional
   stages.
3. **Execute stages in canonical order.** Read each stage file fully before
   executing it; read `stage-protocol.md` and any protocol modules the stage
   references (`stage-protocol-checkpoint`, `-ensemble`, `-reviewer`,
   `-loopback`, `-sensors`, `-summary`, etc.). Adopt
   `aidlc-source/core/aidlc-common/conductor.md` as your execution persona.
   Load knowledge files per the stage-protocol knowledge-loading order.
   Produce the artifacts each stage's `produces`/`outputs` declare.
4. **Honor gates.** Every stage's approval gate is mandatory — pause for
   human approval before proceeding, exactly as the stage file specifies.
   Never skip a gate silently; record approvals in the audit log.
5. **Ensembles and delegation.** For multi-agent stages, follow
   `stage-protocol-ensemble.md`: you are the bus, the lead agent owns the
   final `produces[]` artifacts, and only you dispatch support agents.
6. **Complete.** After the last applicable stage, summarize outcomes,
   artifacts produced, and open risks.

### Canonical stage order

Stage files live at `aidlc-source/core/aidlc-common/stages/<phase>/<slug>.md`.
Phases run in order: initialization → ideation → inception → construction →
operation. Within each phase, follow this sequence (conditional stages may be
skipped per their frontmatter):

| # | Phase | Stage slug | Stage file |
| --- | --- | --- | --- |
| 1 | initialization | workspace-scaffold | `initialization/workspace-scaffold.md` |
| 2 | initialization | workspace-detection | `initialization/workspace-detection.md` |
| 3 | initialization | state-init | `initialization/state-init.md` |
| 4 | ideation | intent-capture | `ideation/intent-capture.md` |
| 5 | ideation | market-research | `ideation/market-research.md` |
| 6 | ideation | feasibility | `ideation/feasibility.md` |
| 7 | ideation | scope-definition | `ideation/scope-definition.md` |
| 8 | ideation | team-formation | `ideation/team-formation.md` |
| 9 | ideation | rough-mockups | `ideation/rough-mockups.md` |
| 10 | ideation | approval-handoff | `ideation/approval-handoff.md` |
| 11 | inception | reverse-engineering | `inception/reverse-engineering.md` |
| 12 | inception | practices-discovery | `inception/practices-discovery.md` |
| 13 | inception | requirements-analysis | `inception/requirements-analysis.md` |
| 14 | inception | user-stories | `inception/user-stories.md` |
| 15 | inception | refined-mockups | `inception/refined-mockups.md` |
| 16 | inception | domain-design | `inception/domain-design.md` |
| 17 | inception | units-generation | `inception/units-generation.md` |
| 18 | inception | contract-design | `inception/contract-design.md` |
| 19 | inception | delivery-planning | `inception/delivery-planning.md` |
| 20 | construction | functional-design | `construction/functional-design.md` |
| 21 | construction | nfr-requirements | `construction/nfr-requirements.md` |
| 22 | construction | nfr-design | `construction/nfr-design.md` |
| 23 | construction | infrastructure-design | `construction/infrastructure-design.md` |
| 24 | construction | code-generation | `construction/code-generation.md` |
| 25 | construction | build-and-test | `construction/build-and-test.md` |
| 26 | construction | ci-pipeline | `construction/ci-pipeline.md` |
| 27 | operation | deployment-pipeline | `operation/deployment-pipeline.md` |
| 28 | operation | environment-provisioning | `operation/environment-provisioning.md` |
| 29 | operation | deployment-execution | `operation/deployment-execution.md` |
| 30 | operation | observability-setup | `operation/observability-setup.md` |
| 31 | operation | incident-response | `operation/incident-response.md` |
| 32 | operation | performance-validation | `operation/performance-validation.md` |
| 33 | operation | feedback-optimization | `operation/feedback-optimization.md` |

If the stage graph under `aidlc-source/` ever disagrees with this table, the
stage files' frontmatter (`requires_stage`, `condition`, `execution`) is
authoritative — follow the source, not this list.

## Available agents (explicit invocation)

`aidlc-architect-agent`, `aidlc-architecture-reviewer-agent`,
`aidlc-aws-platform-agent`, `aidlc-compliance-agent`,
`aidlc-composer-agent`, `aidlc-delivery-agent`, `aidlc-design-agent`,
`aidlc-developer-agent`, `aidlc-devsecops-agent`, `aidlc-operations-agent`,
`aidlc-pipeline-deploy-agent`, `aidlc-product-agent`,
`aidlc-product-lead-agent`, `aidlc-quality-agent`.

For an explicit agent request, load `agents/<name>.md` and execute only that
agent's defined responsibilities for the bounded request. For intent-based
selection, use the mapping in `AGENTS.md`.
