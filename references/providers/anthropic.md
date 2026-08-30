# Anthropic Claude Structured Outputs

Use this profile only after confirming that the request goes to the Anthropic
Messages API or a documented Anthropic platform surface. An
Anthropic-compatible gateway can implement different schema rules; test that
gateway and do not treat this file as its contract.

Official sources:

- [Anthropic Structured Outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)
- [Anthropic Strict Tool Use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use)
- [Anthropic Python SDK](https://github.com/anthropics/anthropic-sdk-python)

Re-check the current documentation and supported-model list before copying a
request. The contract and limits below can change with the API or SDK version.

---

## Choose the correct surface

- **Final JSON response:** send a JSON Schema through `output_config.format`
  with `type: "json_schema"`.
- **Tool input:** set `strict: true` on the tool definition when tool arguments
  must conform to its input schema.
- Both surfaces share Anthropic's documented JSON Schema limitations.
- In the Python SDK, `client.messages.parse(..., output_format=Model)` is a
  convenience helper. A raw schema dictionary belongs under
  `output_config.format`, not `output_format`.

## Minimal Pydantic examples

Raw transport: export the schema explicitly, send it through
`output_config.format`, handle non-schema stop paths, and validate the text.

```python
from typing import Literal

from anthropic import Anthropic
from pydantic import BaseModel, ConfigDict

class TicketDecision(BaseModel):
    model_config = ConfigDict(extra="forbid")
    route: Literal["billing", "technical", "unknown"]
    confidence: float

client = Anthropic()
response = client.messages.create(
    model="claude-opus-5",  # Re-check the supported-model list.
    max_tokens=1024,
    messages=[
        {"role": "user", "content": "Classify: I was charged twice."},
    ],
    output_config={
        "format": {
            "type": "json_schema",
            "schema": TicketDecision.model_json_schema(),
        }
    },
)

if response.stop_reason in {"refusal", "max_tokens"}:
    raise RuntimeError(f"non-schema completion: {response.stop_reason}")

text = next(block.text for block in response.content if block.type == "text")
decision = TicketDecision.model_validate_json(text)
```

The Python helper transforms the Pydantic schema and validates the response:

```python
response = client.messages.parse(
    model="claude-opus-5",
    max_tokens=1024,
    messages=[
        {"role": "user", "content": "Classify: I was charged twice."},
    ],
    output_format=TicketDecision,
)
decision = response.parsed_output
```

Strict tool use follows a separate request field:

```python
tools = [
    {
        "name": "route_ticket",
        "description": "Route one support ticket.",
        "strict": True,
        "input_schema": TicketDecision.model_json_schema(),
    }
]
```

## Documented JSON Schema contract

Supported forms include basic JSON types, scalar `enum` and `const`, `anyOf`,
limited `allOf`, local `$ref` / `$defs`, required properties, supported string
formats, and `minItems` values 0 or 1.

Design around these limitations:

- every object must set `additionalProperties: false`;
- recursive and external references are unsupported;
- `allOf` containing `$ref` is unsupported;
- raw `oneOf` is not in the documented supported subset; the Python helper can
  transform it to `anyOf`, so preflight the actual wire schema;
- numeric constraints such as `minimum`, `maximum`, and `multipleOf` are not
  part of the constrained grammar;
- `minLength` and `maxLength` are not supported by the API grammar;
- array bounds beyond `minItems` 0 or 1 are unsupported;
- regex supports a documented subset; backreferences, lookarounds, word
  boundaries, and complex large ranges can fail schema compilation.

Raw unsupported schemas can receive a 400 response. Do not assume a full
Pydantic JSON Schema is accepted without preflight.

## SDK transformation can hide enforcement gaps

Anthropic SDK helpers can remove unsupported constraints from the wire schema,
append them to field descriptions, add `additionalProperties: false`, and then
validate the parsed response locally against the original model. For example, a
Pydantic numeric bound can survive local validation without being enforced by
Claude's constrained decoder.

Therefore:

- inspect or explicitly transform the exported schema when decoder-level
  enforcement matters;
- do not put mandatory rules only in transformed descriptions;
- distinguish API-enforced constraints from SDK post-validation in tests and
  documentation.

## Ordering and invalid outputs

Anthropic preserves schema property order, but emits required properties before
optional ones. If SGR checkpoint order matters, make those fields required or
account for the reordering.

Structured outputs can still violate the schema when:

- `stop_reason` is `refusal`; the request succeeds with HTTP 200, but the
  refusal takes precedence over the schema;
- `stop_reason` is `max_tokens`; the JSON can be incomplete;
- string `enum` or `const` capitalization changes in the documented edge case.

Branch on these cases before parsing. Compare affected enum values
case-insensitively and avoid enums that differ only by capitalization.

## Complexity limits

Anthropic compiles all strict schemas in a request into a grammar. Current
documented explicit limits are:

- 20 strict tools per request;
- 24 optional parameters across strict tools and JSON output schemas;
- 16 parameters using `anyOf` or type arrays across all strict schemas.

Additional internal grammar-size limits still apply, with a documented
180-second compilation timeout. Reduce strict tools, optional parameters,
unions, and nesting; split the workflow into multiple requests when needed.

## Preflight checklist

- [ ] Confirm the actual provider and re-check the current supported surface.
- [ ] Use `output_config.format` for raw final JSON or `strict: true` for tool input.
- [ ] Every exported object sets `additionalProperties: false`.
- [ ] Unsupported Pydantic constraints are not mistaken for decoder enforcement.
- [ ] Required-field ordering matches the intended SGR path.
- [ ] Optional and union counts remain within documented limits.
- [ ] Caller handles `refusal`, `max_tokens`, and enum-case edge paths.
- [ ] Application validation runs even after a successful structured response.
