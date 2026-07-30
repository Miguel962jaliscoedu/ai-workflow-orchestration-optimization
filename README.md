# AI Workflow Orchestration Optimization

[![skills.sh](https://skills.sh/b/Miguel962jaliscoedu/ai-workflow-orchestration-optimization)](https://www.skills.sh/Miguel962jaliscoedu/ai-workflow-orchestration-optimization)

Portable skill to discover, coordinate, and dynamically optimize AI capabilities in complex agentic workflows.

> **Universal**: Works with Claude Code, Cursor, GitHub Copilot, Windsurf, Gemini CLI, Codex, Cline, AMP, and 70+ more agents.

This repository is the **canonical versioned source**. The skill maintains a host-neutral core with optional adapters for IDEs, providers, MCP, A2A, and multi-provider gateways.

## Installation

### With `npx skills` (recommended)

```bash
npx skills add https://github.com/Miguel962jaliscoedu/ai-workflow-orchestration-optimization --skill ai-workflow-orchestration-optimization
```

This installs the skill to all detected agents. To install to a specific agent:

```bash
npx skills add https://github.com/Miguel962jaliscoedu/ai-workflow-orchestration-optimization --skill ai-workflow-orchestration-optimization --agent claude-code
npx skills add https://github.com/Miguel962jaliscoedu/ai-workflow-orchestration-optimization --skill ai-workflow-orchestration-optimization --agent github-copilot
npx skills add https://github.com/Miguel962jaliscoedu/ai-workflow-orchestration-optimization --skill ai-workflow-orchestration-optimization --agent cursor
```

To install globally (available across all projects):

```bash
npx skills add https://github.com/Miguel962jaliscoedu/ai-workflow-orchestration-optimization --skill ai-workflow-orchestration-optimization -g
```

### Manual installation

Clone or download the repository and copy its contents to the skill catalog supported by your agent, preserving the relative structure. Common global location:

```text
~/.agents/skills/ai-workflow-orchestration-optimization/
```

Example in PowerShell:

```powershell
$source = "."
$target = Join-Path $HOME ".agents\skills\ai-workflow-orchestration-optimization"
New-Item -ItemType Directory -Path $target -Force | Out-Null
Copy-Item -Path "$source\*" -Destination $target -Recurse -Force
```

The skill has no dependencies on specific projects, paths, IDEs, model providers, gateways, or protocols.

## Features

- Explicit planning via DAG and verifiable contracts per node.
- Minimal skill/tool/subagent discovery and composition.
- Topology selection, concurrency, and model routing by dependency, risk, and cost.
- Context control with budgets, pruning, and checkpoints.
- Resilience with idempotency, bounded retries, fallbacks, and compensations.
- Graduated autonomy by risk level, human gates, observability, and auditable closure.
- Anti-over-orchestration: direct execution for simple, low-risk tasks.

## Contents

- `SKILL.md` — Core logic and activation criteria.
- `references/dynamic-skill-integration.md` — Discovery, ranking, contracts, and composition.
- `references/context-performance.md` — Budgets, pruning, checkpoints, and model routing.
- `references/resilience-routing.md` — Fault classification, retries, idempotency, compensation, and fallback.
- `references/safety-quality-observability.md` — Autonomy by risk, gates, review, and metrics.
- `assets/orchestration-plan-template.md` — Portable plan/DAG template.
- `evals/evals.json` — Functional evaluation cases and anti-over-orchestration tests.

## Usage

The agent host loads the `SKILL.md` frontmatter to decide when to activate the skill. Once activated, the agent reads the body and opens references or assets on demand, following progressive disclosure.

For flows with 3+ nodes, use `assets/orchestration-plan-template.md` as the execution contract. The cases in `evals/evals.json` validate complex coordination, degraded session recovery, and over-orchestration rejection.

## How it works

```mermaid
flowchart LR
  A[Frame] --> B[Discover Skills]
  B --> C[Design DAG]
  C --> D[Choose Topology]
  D --> E[Execute & Control]
  E --> F{Recover?}
  F -->|Yes| D
  F -->|No| G[Verify & Close]
```

The agent follows a 7-step operational flow:

1. **Frame** — Extract goals, deliverables, constraints, and acceptance criteria.
2. **Discover capabilities** — Query the host catalog; select minimal composition.
3. **Design DAG** — Define nodes with purpose, inputs, outputs, dependencies, and contracts.
4. **Choose topology** — Direct, coordinator+specialist, fan-out/fan-in, pipeline, or critical/adversary.
5. **Execute & control** — Send minimal context per executor, preserve literals, checkpoint after milestones.
6. **Recover & replan** — Classify faults, retry with backoff, compensate in LIFO order.
7. **Verify & close** — Validate against contracts, run deterministic tests, request human approval.

## Development

1. Edit this canonical repository first.
2. Keep `SKILL.md` under 200 lines.
3. Validate frontmatter, JSON, relative links, portability, and evals.
4. Sync the complete directory to the global host catalog.
5. Ensure no reference contains absolute paths or local dependencies.

## Conceptual origin

Synthesizes principles from IDE AI architecture, context engineering, and agentic workflow optimization. Adapts general durable workflow principles — orchestration/activity separation, determinism, idempotency, saga, fan-out/fan-in, timeouts, and recovery — without duplicating or replacing specialized skills for Temporal or other engines.

Compatible with: Claude Code, Cursor, GitHub Copilot, Windsurf, Codex, Cline, Gemini CLI, AMP, OpenCode, Roo Code, and 70+ more agents via the [Agent Skills specification](https://agentskills.io/).

## License

Distributed under the [MIT License](LICENSE).
