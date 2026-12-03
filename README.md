# Altair — Customized Hermes Agent Fork

A customized fork of [Hermes Agent](https://github.com/NousResearch/hermes-agent) by
Nous Research — the open-source agent framework.

This fork powers **Altair**, a Senior VP agent running a production multi-agent
ecosystem on self-hosted hardware: 8 agents, 16 specialized workers, a PostgreSQL-backed
knowledge architecture, and SEC EDGAR data pipelines — all on a ~$1,600 machine built
from a barebones mini-PC plus self-sourced RAM and storage.

## Architecture

The six customizations above `altair-baseline-2026-09-14` form two subsystems:

### 1. Model Routing

Four interlocking changes control which models the agent sees and uses:

```
┌──────────────────────────────────────────────────────┐
│                    Agent Prompt                       │
│              /hermes /m /model /m switch              │
└──────────────────────────┬───────────────────────────┘
                           │
              ┌────────────▼────────────┐
              │  hermes_cli/models.py   │  ← Updated model catalog with
              │  (model catalog)         │    KiloCode providers
              └────────────┬────────────┘
                           │
              ┌────────────▼────────────┐
              │ hermes_cli/model_switch │  ← Custom routing:
              │  (model switch)          │    "free" → KiloCode
              │                          │    "deep" → DeepSeek
              └────────────┬────────────┘
                           │
              ┌────────────▼────────────┐
              │ kilocode provider plug  │  ← Filters gateway models
              │  (plugins/model-prov/)  │    to :free suffix only
              └────────────┬────────────┘
                           │
              ┌────────────▼────────────┐
              │ kilocode_model_selector │  ← CLI tool for
              │  (tools/)                │    listing/switching
              └─────────────────────────┘
```

**KiloCode Free Provider** (`plugins/model-providers/kilocode/__init__.py`):
Registers a new provider that connects to the KiloCode gateway and filters all
fetched models to those with a `:free` suffix. This exposes only free-tier models
(Gemini 3.5 Flash Free, etc.) to the agent picker, keeping cost at zero for
routine tasks like monitoring, enrichment, and log processing.

**Model Switch** (`hermes_cli/model_switch.py`):
Adds routing logic that maps intent to provider: `/m free` routes to KiloCode
free models, `/m deep` routes to DeepSeek, `/m fast` routes to Qwen. This is the
primary cost-control mechanism — every agent task gets the right model tier for
the job.

**Model Catalog** (`hermes_cli/models.py`):
Extended to include KiloCode provider models alongside the built-in catalogs
(Gemini, OpenRouter, Nous). The catalog merge happens at startup so the model
switcher sees all available options.

**Inventory Tracking** (`hermes_cli/inventory.py`):
Tracks model usage across the 8-agent ecosystem — which agent used which model,
how many tokens, what tier. Enables daily reconciliation of API spend vs budget.

**Model Selector Tool** (`tools/kilocode_model_selector.py`):
A Hermes tool that agents can call to list available KiloCode models, filter by
text-only, and switch the gateway's default model. Used by the supervisor agent
to dynamically adjust the model pool based on quota availability.

### 2. Lifecycle Protection

**Gateway Lifecycle Guard** (`cron/lifecycle_guard.py`):
Prevents the agent from scheduling a cron job that would kill the Hermes gateway
itself is running inside. The pattern matcher anchors on concrete command shapes
(`hermes gateway restart`, `systemctl restart hermes-gateway`, `pkill` against
gateway) to avoid false positives on English prose. Enforced at `create_job` so
it fires on every job-creation path: both the CLI subcommand and the agent's
model tool calls.

This is defense-in-depth alongside `terminal_tool.py` (which blocks direct
gateway lifecycle commands from running inside the gateway) and the separate
`hermes gateway stop|restart` guards that refuse self-target.

## Update Policy

Selective, not automatic. The upstream remote (`NousResearch/hermes-agent`) is
reviewed and cherry-picked only when a change advances the ecosystem. Patches
that don't improve agent functionality are skipped. The fork stays within six
modifications above baseline to minimize merge friction.

## Upstream

Full documentation and install instructions: https://github.com/NousResearch/hermes-agent
