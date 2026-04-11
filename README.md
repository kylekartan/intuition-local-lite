# Intuition-Lite-Local

A personal fork of [Intuition](https://github.com/tgoodington/intuition) by [@tgoodington](https://github.com/tgoodington), optimized for running on local LLMs via Claude Code with an OpenAI-compatible endpoint (LM Studio, Ollama, etc.).

## What this is

Intuition is a Claude Code skill framework that orchestrates a full software development workflow — from prompt refinement through planning, specialist blueprints, code generation, testing, and integration. This fork makes two changes to the original:

1. **Compressed skills, specialists, and producers** — all framework files have been rewritten to reduce token count by ~40-55% while preserving all logic, routing, decision trees, and domain expertise exactly. This directly reduces context window pressure when running on hardware-constrained local models.

2. **Local model configuration** — a project-level `.claude/settings.json` points Claude Code at a local OpenAI-compatible endpoint instead of the Anthropic API.

No functionality has been changed. The workflow behaves identically to the original — it just fits better in a smaller context window.

## Why

The original framework is optimized for Claude Haiku/Sonnet/Opus with effectively unlimited context. Running it on a local model (e.g. Qwen 2.5 14B on an RTX 4070) hits context limits quickly due to Claude Code's own planning overhead on top of the skill files. Compressing the skills buys meaningful headroom without changing what the framework does.

## Hardware context

Developed and tested on:
- GPU: RTX 4070 (12GB VRAM)
- Model: Qwen 2.5 14B Q4_K_M via LM Studio
- Context: 8192 tokens (KV cache Q4 enabled)
- OS: Ubuntu 25

## Compression results

| Category | Original | Compressed | Reduction |
|----------|----------|------------|-----------|
| Core skills (test, outline, detail, build, etc.) | ~41,000 words | ~20,000 words | ~51% |
| Specialists (14 domain experts) | ~33,000 words | ~20,000 words | ~40% |
| Producers (7 output formats) | ~8,500 words | ~5,500 words | ~35% |
| Reference files | ~7,500 words | ~3,500 words | ~53% |
| **Total** | **~90,000 words** | **~49,000 words** | **~46%** |

## Setup

### Prerequisites

- [Claude Code](https://code.claude.com) installed
- [LM Studio](https://lmstudio.ai) (or Ollama) running locally with a model loaded
- A model that fits in your VRAM — Qwen 2.5 14B Q4_K_M recommended for RTX 4070

### Installation

Clone this repo into your project:

```bash
git clone https://github.com/kylekartan/intuition.git
cd your-project
cp -r path/to/intuition/.claude .claude
```

Or add the framework files directly to an existing project's `.claude/` directory.

### LM Studio configuration

The `.claude/settings.json` in this repo points to LM Studio's default local endpoint:

```json
{
  "model": "qwen2.5-14b",
  "env": {
    "ANTHROPIC_BASE_URL": "http://localhost:1234/v1",
    "ANTHROPIC_API_KEY": "lm-studio"
  }
}
```

Adjust `model` to match whatever model string LM Studio shows for your loaded model.

### LM Studio recommended settings

| Setting | Value | Notes |
|---------|-------|-------|
| Context length | 8192 | Safe default for 14B Q4 on 12GB VRAM |
| KV Cache type | Q4 | Enables larger context without OOM |
| Flash Attention | On | Reduces KV cache memory ~30-40% |
| GPU layers | All | Keep inference fully on GPU |
| Thinking mode | Off | Qwen 3 series only — eliminates hidden token overhead |

### Initialize a project

From within your project directory in Claude Code:

```
/intuition-initialize
/intuition-start
```

## Key differences from original

| | Original | This fork |
|--|----------|-----------|
| Model target | Claude Haiku / Sonnet / Opus | Local model via LM Studio |
| Installation | `npm install -g @tgoodington/intuition` | Copy `.claude/` into project |
| Skill files | Full verbosity | ~46% compressed |
| Context requirement | ~27k+ tokens | ~15k tokens |
| Model tiering | Haiku/Sonnet/Opus per skill | Single local model for all |

## Notes

- The `.claude/settings.json` here is project-scoped, so it only activates when Claude Code is opened inside this project directory. It will not affect other projects.
- If you have the original Intuition npm package installed globally, Claude Code will show both `(user)` and `(project)` versions of each skill. Uninstall the global package to avoid the ambiguity: `npm uninstall -g @tgoodington/intuition`
- Specialist files (the domain expert profiles loaded during the detail phase) are also compressed and live in `.claude/specialists/`. These are loaded on demand during the detail phase, not at session start.

## Attribution

This is a fork of [Intuition](https://github.com/tgoodington/intuition) created by [@tgoodington](https://github.com/tgoodington). All workflow logic, skill architecture, specialist designs, and the framework concept are his work. This fork only compresses the text of those files and adds local model configuration.
