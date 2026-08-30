# xAI (Grok)

xAI's API is OpenAI-compatible. Use the OpenAI Python SDK with the xAI base URL.

Official source: [xAI Structured Outputs](https://docs.x.ai/developers/model-capabilities/text/structured-outputs).

**Python:** use the OpenAI-compatible request shape documented in the
[OpenAI provider reference](./openai-structured-outputs.md), but configure the
xAI base URL and model from current xAI documentation. Do not inherit OpenAI
enforcement assumptions without testing xAI separately.

---

## Current documented contract

- Use `response_format.type="json_schema"` for response schemas. Tool-call
  arguments also follow the documented JSON Schema subset; strictness is
  implicit for tools.
- Supported structural forms include scalar types, arrays, objects, `enum`,
  `const`, `anyOf`, `oneOf`, single-subschema `allOf`, and non-circular
  `$ref` / `$defs`.
- Supported string formats are enforced; unlisted formats are best-effort.
- Numeric bounds have no documented threshold. String-length constraints are
  guaranteed through 2,048, array-length constraints through 256, and property
  count constraints through 64. Above those thresholds, enforcement is
  best-effort.
- `not`, `if` / `then` / `else`, multi-subschema `allOf`, unsupported formats,
  and constraints above documented limits are accepted but not structurally
  enforced. Validate them when strict conformance matters.
- Some malformed or unsupported schemas are rejected with 400. Preflight the
  exact exported schema instead of assuming every Draft 2020-12 keyword works.

The documented contract is canonical. The observations below are point-in-time
evidence from one model and must not override current documentation or tests of
the deployed endpoint.

---

## Point-in-time adversarial observations (`grok-3-mini`)

### Enforced (adversarial, no `strict: true` needed)

| Constraint | Pydantic | Result |
|---|---|---|
| `enum` / Literal route lock | `Literal[...]` | ✅ |
| Required fields | BaseModel default | ✅ |
| `additionalProperties: false` | `ConfigDict(extra="forbid")` | ✅ |
| `maximum` / `minimum` | `Field(le=, ge=)` | ✅ |
| `exclusiveMaximum` / `exclusiveMinimum` | `Field(lt=, gt=)` | ✅ |
| `maxLength` / `minLength` (string) | `Field(max_length=, min_length=)` on str | ✅ |
| `multipleOf` | `Field(multiple_of=)` | ✅ |
| `maxItems` / `minItems` | `Field(max_length=, min_length=)` on list | ✅ |
| `pattern` | `Field(pattern=)` | ✅ |
| Nested object (2 levels) | nested BaseModel | ✅ |
| `$defs` / `$ref` reuse | shared sub-models | ✅ |
| `anyOf` (nullable `T \| None`) | `Optional[T]` | ✅ |
| `anyOf` (`Union[A, B]`) | `Union[A, B]` | ✅ |
| `oneOf` (discriminated union) | Literal-discriminated union | ✅ |

### Not enforced

| Constraint | Result | Note |
|---|---|---|
| `allOf` (schema inheritance) | ❌ returned `{}` in the tested case | Current docs classify multi-subschema `allOf` as best-effort; flatten when strict conformance matters |

Unlike OpenAI, xAI does not require `strict: true` for constraint enforcement to apply.

---

## SGR implication

Keep the same canonical semantic schema, but derive the request from current
xAI documentation. Do not copy OpenAI's `strict` assumptions into xAI merely
because both expose OpenAI-compatible request shapes. Still validate
server-side; empirical coverage here is one model and one model version.

---

## Model selection

Check `/v1/models` and current xAI documentation rather than maintaining a
dated model list in this skill.
