# Contextual Test Skill Suite (MECE)

## Purpose
This suite is modular, mutually exclusive by phase, and collectively exhaustive for the workflow used in this project:
1. validate facts,
2. design architecture,
3. produce node-level implementation,
4. configure/release agent,
5. triage runtime,
6. harden delivery fallback,
7. reconcile project artifacts,
8. sync whiteboard diagram.

## Contextual-Specific Skills

1. `safe-contextual-docs-grounding`
- Scope: Contextual documentation validation only.
- Output: claim validation matrix + implementation impact.
- Excludes: architecture design, node build specs, runtime triage.

2. `safe-contextual-requirements-to-flow-architecture`
- Scope: solution architecture only.
- Output: boundaries, controls, state model, tradeoffs.
- Excludes: exact node field settings and function code.

3. `safe-contextual-node-config-author`
- Scope: node-by-node implementation authoring only.
- Output: node inventory, UI mappings, wiring, JS.
- Excludes: release operations and runtime incident diagnosis.

4. `safe-contextual-agent-release-config`
- Scope: agent creation/update settings and release checks only.
- Output: exact agent form inputs and release gates.
- Excludes: flow node logic and log forensics.

5. `safe-contextual-runtime-log-triage`
- Scope: incident diagnosis from logs + flow export only.
- Output: timeline, root-cause hypothesis, minimal fix.
- Excludes: greenfield architecture and release form drafting.

6. `safe-contextual-delivery-fallback-hardening`
- Scope: primary/fallback delivery parity and reliability only.
- Output: canonical payload contract and parity checks.
- Excludes: unrelated orchestration or object-schema design.

## General Skills

7. `safe-docs-first-fact-check-loop`
- Scope: docs-first validation for non-Contextual or mixed-stack tools.
- Output: confirmed/uncertain claim table with sources.
- Excludes: Contextual-specific flow/agent implementation detail.

8. `safe-project-artifact-reconciliation`
- Scope: plan/checklist/diary synchronization only.
- Output: reconciled project docs and open-risk list.
- Excludes: runtime architecture or node wiring changes.

9. `safe-excalidraw-implementation-sync`
- Scope: Excalidraw JSON alignment to implementation topology only.
- Output: updated diagram JSON + validation notes.
- Excludes: checklist/plan and code-level implementation.

## Collective Coverage Matrix

| Project Phase | Skill |
| --- | --- |
| Fact grounding | `safe-contextual-docs-grounding` or `safe-docs-first-fact-check-loop` |
| Architecture | `safe-contextual-requirements-to-flow-architecture` |
| Implementation authoring | `safe-contextual-node-config-author` |
| Agent release config | `safe-contextual-agent-release-config` |
| Runtime diagnosis | `safe-contextual-runtime-log-triage` |
| Delivery resilience | `safe-contextual-delivery-fallback-hardening` |
| Artifact reconciliation | `safe-project-artifact-reconciliation` |
| Whiteboard sync | `safe-excalidraw-implementation-sync` |

## Documentation Grounding Standard
Every Contextual-specific skill in this suite requires checking current docs before final guidance. Baseline references:
- AI Generate: https://docs.contextual.io/documentation-and-resources/components-and-data/flows/node-reference/ai-gateway/ai-generate
- AI Tool: https://docs.contextual.io/documentation-and-resources/components-and-data/flows/node-reference/ai-gateway/ai-tool
- AI Tool Response: https://docs.contextual.io/documentation-and-resources/components-and-data/flows/node-reference/ai-gateway/ai-tool-response
- Search Object: https://docs.contextual.io/documentation-and-resources/components-and-data/flows/node-reference/object/search-object-type
- Patch Object: https://docs.contextual.io/documentation-and-resources/components-and-data/flows/node-reference/object/patch-object
- HTTP POST: https://docs.contextual.io/documentation-and-resources/components-and-data/flows/node-reference/request/http-post
- Event to Flow: https://docs.contextual.io/documentation-and-resources/components-and-data/agents/types-of-agents/event-to-flow
- Creating an Agent: https://docs.contextual.io/documentation-and-resources/components-and-data/agents/creating-an-agent

If a doc page is stale, ambiguous, or contradictory, guidance must explicitly call that out and require tenant-UI verification.
