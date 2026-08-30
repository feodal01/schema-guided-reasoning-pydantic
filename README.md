# Schema-Guided Reasoning for Pydantic

An LLM skill for building strict Pydantic schemas for structured output using **Schema-Guided Reasoning (SGR)**.

## Installation

### Claude Code (global — all projects)

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/feodal01/schema-guided-reasoning-pydantic \
  ~/.claude/skills/schema-guided-reasoning-pydantic
```

### Codex CLI (global — all projects)

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/feodal01/schema-guided-reasoning-pydantic \
  ~/.agents/skills/schema-guided-reasoning-pydantic
```

### Project-local (checked into repo, shared with team)

```bash
# Claude Code
mkdir -p .claude/skills
git clone https://github.com/feodal01/schema-guided-reasoning-pydantic \
  .claude/skills/schema-guided-reasoning-pydantic

# Codex CLI
mkdir -p .agents/skills
git clone https://github.com/feodal01/schema-guided-reasoning-pydantic \
  .agents/skills/schema-guided-reasoning-pydantic
```

After installing, Claude Code picks up the skill automatically (no restart needed for existing sessions if the directory already existed; restart once if it's a new directory). Codex detects skill changes automatically.

### Invoke

```
# Explicit
/schema-guided-reasoning-pydantic

# Or just describe what you need — the skill triggers automatically:
Design a strict Pydantic schema for a judge that evaluates answer faithfulness.
```

---

## What problem it solves

Constrained decoding can enforce response shape, but it does not guarantee a
correct decision or reliable model behavior. This skill covers three things:

1. Selecting the documented structured-output transport and constraint subset
   for the actual provider or inference engine.
2. Building the smallest Pydantic-derived JSON Schema that preserves downstream
   decisions and validates in application code.
3. Adding **Schema-Guided Reasoning (SGR)** checkpoints, branches, or bounded
   repetition only when they improve measured task performance.

## Who uses this

Engineers building LLM-as-judge pipelines, evaluators, classifiers, extraction workflows, and agent handoff schemas where downstream code depends on which reasoning branch ran—not just whether the JSON parsed.

## How to use

```
Use the Schema-Guided Reasoning for Pydantic skill to design a strict schema
for an LLM judge that evaluates whether a generated answer is faithful
to source evidence.
```

The skill walks through:

- Defining the business contract and downstream decisions.
- Identifying the provider or inference engine before schema design.
- Choosing JSON Schema, regex, grammar, choice, or another documented constraint.
- Mapping Pydantic contracts to **Cascade**, **Routing**, and **Cycle** patterns.
- Reviewing schema-complexity tradeoffs and known generation failure modes.
- Testing transport, enforcement, semantic quality, and stability against a real
  model endpoint.
- Provider profiles for **OpenAI**, **Gemini**, **Anthropic**, **xAI**, **vLLM**,
  and **SGLang**.

## Contents

| File | Purpose |
|------|---------|
| `SKILL.md` | Main skill instructions |
| `references/patterns.md` | SGR pattern playbook |
| `references/templates.md` | Copy-paste Pydantic templates |
| `references/cross-cutting-caveats.md` | Caveats that apply to all providers |
| `references/testing-structured-output.md` | Real-endpoint enforcement and semantic test protocol |
| `references/providers/openai-structured-outputs.md` | OpenAI Structured Outputs rules and limits |
| `references/providers/gemini.md` | Gemini native vs OpenAI-compatible quirks |
| `references/providers/anthropic.md` | Anthropic `output_config.format` and strict tool use caveats |
| `references/providers/xai.md` | xAI / Grok Structured Outputs behavior |
| `references/providers/vllm.md` | vLLM OpenAI-compatible structured-output constraints |
| `references/providers/sglang.md` | SGLang OpenAI-compatible and native constraints |

## Attribution

Based on Schema-Guided Reasoning patterns by Rinat Abdullin:
- Overview: https://abdullin.com/schema-guided-reasoning/
- Patterns: https://abdullin.com/schema-guided-reasoning/patterns
- Structured output caveats: https://abdullin.com/structured-output/
