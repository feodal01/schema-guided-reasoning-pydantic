---
name: schema-guided-reasoning-pydantic
description: Use when designing or refactoring Pydantic schemas for LLM structured output, response_format, provider-constrained decoding, route locks, SGR, or schema-valid generation failures.
---

# Schema-Guided Reasoning for Pydantic

Design Pydantic models as output protocols. Constrained decoding enforces shape,
not semantic correctness or model competence. Add Schema-Guided Reasoning (SGR)
only when explicit checkpoints improve measured task performance.

Design against **prompt + semantic schema + API transport**, provider
capabilities, and measured model behavior.

## Invariants

- Send the exported schema through the provider's structured-output field.
  Prompt-only JSON instructions are not constrained decoding.
- Keep one canonical semantic schema; derive variants only for provider transport
  or subset differences.
- Encode route choice with single-value `Literal[...]` fields and branch-local
  required fields. Use application validators only for invariants that cannot be
  structural.
- Validate every successful response with `model_validate` or
  `model_validate_json`.
- Treat provider tables as dated evidence. Current docs and the deployed
  endpoint take precedence; re-test after provider, model, or backend upgrades.

## Workflow

1. Define the business contract: downstream decisions, required fields and
   types, allowed values, stable IDs, and validation impact. Remove fields no
   consumer uses.
2. Identify the provider or inference engine before schema design. Read its
   current transport and constraint subset: [OpenAI](references/providers/openai-structured-outputs.md),
   [Gemini](references/providers/gemini.md),
   [Anthropic](references/providers/anthropic.md),
   [xAI](references/providers/xai.md), [vLLM](references/providers/vllm.md), or
   [SGLang](references/providers/sglang.md). Verify the deployed version.
3. Choose the narrowest constraint that expresses the contract. On confirmed
   vLLM or SGLang, first consider a documented `choice`, `regex`, or
   EBNF/grammar constraint. Engine docs do not apply to vendor-hosted inference.
   If none fits, or for other providers, export a Pydantic model's JSON Schema
   through the provider's structured-output transport.
4. For Pydantic, choose the minimal effective
   [SGR pattern](references/patterns.md): no scaffold, Cascade, Routing, Cycle,
   or a composition. Add reasoning checkpoints only when they improve target
   metrics.
5. Review [tradeoffs and failure modes](references/cross-cutting-caveats.md),
   especially schema complexity versus generation reliability and the cases
   summarized below.
6. Draft a shallow, decision-relevant schema; encode branch locks, bounded
   collections, and `extra="forbid"` where supported. Align prompt and schema.
   Use the [templates](references/templates.md) when useful.
7. Exercise the draft through a real model request. Follow
   [structured-output testing](references/testing-structured-output.md) to verify
   transport, constraint enforcement, semantic quality, and known failure modes.

## Known failure modes

- Schema-valid free text can repeat until token exhaustion.
- Character allowlists can remove a model's preferred whitespace or token path,
  producing unreadable but constraint-valid text.
- Grammars constrain surface syntax, not target-version competence; comments can
  become a grammar-valid channel for recursive self-correction.
- Prescribed reasoning can force post-hoc justification or reduce accuracy when
  it conflicts with the model's effective reasoning path.

## Release checklist

- [ ] Route literals and branch-local code sets are mutually consistent.
- [ ] Schema depth, copied data, reasoning fields, and free text are justified by
  downstream decisions.
- [ ] Provider preflight passed and the request sends the schema through the
  documented transport.
- [ ] Prompt and schema define the same contract.
- [ ] Real-endpoint tests report transport, enforcement, and semantic quality
  separately, with applicable stability failures.

## Background

- SGR [overview](https://abdullin.com/schema-guided-reasoning/),
  [patterns](https://abdullin.com/schema-guided-reasoning/patterns),
  [structured-output caveats](https://abdullin.com/structured-output/).
