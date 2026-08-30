# Google Gemini (structured output transports)

Gemini exposes **two** ways to get typed JSON. Behavior differs between **native** Gemini structured output and **OpenAI-compatible** HTTP surfaces—plan SGR transports accordingly.

Official sources:

- [Gemini API structured output](https://ai.google.dev/gemini-api/docs/structured-output)
- [Gemini OpenAI compatibility](https://ai.google.dev/gemini-api/docs/openai)
- [`googleapis/python-genai` JSON response schemas](https://github.com/googleapis/python-genai#json-response-schema)

## Minimal Python example

Install `google-genai`. With the Models API, set the JSON response MIME type and
pass the Pydantic JSON Schema through `response_json_schema`. Validate the
returned text before use. The native Interactions API instead accepts a
`response_format` object; use the request shape documented for the selected API.

```python
from google import genai
from google.genai import types
from pydantic import BaseModel

class CountryInfo(BaseModel):
    name: str
    population: int
    capital: str
    continent: str
    gdp: int
    official_language: str
    total_area_sq_mi: int

client = genai.Client(api_key="GEMINI_API_KEY")
response = client.models.generate_content(
    model="gemini-3.5-flash",
    contents="Give me information for the United States.",
    config=types.GenerateContentConfig(
        response_mime_type="application/json",
        response_json_schema=CountryInfo.model_json_schema(),
    ),
)

text = response.text
assert text is not None
parsed = CountryInfo.model_validate_json(text)
print(parsed.name)
```

Replace `CountryInfo` with the SGR root model. The SDK also accepts a raw JSON
Schema dictionary in `response_json_schema`.

---

## Native Gemini structured output (`google-genai` SDK)

More permissive around optional/nullable fields and nested schemas than strict OpenAI mode. Still validate exported schema for your SDK/version. Apply SGR in-schema (route literals, branch containers, reasoning order); do not rely on descriptions alone.

Gemini documents a JSON Schema subset, not the entire specification. Request
acceptance does not prove that every keyword is enforced: unsupported fields can
be ignored rather than rejected on some Gemini or Vertex surfaces. Verify the
actual API surface and validate semantics in application code.

---

## OpenAI-compatible route (`/v1beta/openai/`)

The following tables are point-in-time adversarial observations from
`gemini-2.0-flash`, not the current API contract. Re-test the deployed model and
surface; current official documentation takes precedence.

In those tests, Gemini enforced constraints **without** needing `strict: true`
in the request (the prompt explicitly instructed the model to violate the
schema):

### Enforced (adversarial)

| Constraint | Pydantic | Result |
|---|---|---|
| `maximum` / `minimum` | `Field(le=, ge=)` | ✅ |
| `maxItems` on arrays | `Field(max_length=)` on list | ✅ |
| Single-value `enum` / Literal route lock | `Literal[...]` | ✅ |
| Required fields | BaseModel default | ✅ |
| `additionalProperties: false` | `ConfigDict(extra="forbid")` | ✅ |
| Nested object (2 levels) | nested BaseModel | ✅ |
| `anyOf` (nullable `T \| None`) | `Optional[T]` / `T \| None` | ✅ |
| `anyOf` (`Union[A, B]`) | `Union[A, B]` | ✅ |
| `oneOf` (discriminated union) | Literal-discriminated union | ✅ |

### Not enforced

| Constraint | Pydantic | Result | Note |
|---|---|---|---|
| `exclusiveMaximum` / `exclusiveMinimum` | `Field(lt=, gt=)` | ❌ | Model ignores exclusive bounds |
| `maxLength` / `minLength` (string) | `Field(max_length=, min_length=)` on str | ❌ | Model ignores length bounds |
| `multipleOf` | `Field(multiple_of=)` | ❌ | Model ignores |
| `pattern` | `Field(pattern=)` | ❌ | Model follows prompt, ignores pattern |
| `minItems` on arrays | `Field(min_length=)` on list | ⚠️ partial | Intermittent enforcement |
| `allOf` (inheritance) | subclassing BaseModel | ❌ | Returns `{}` — schema not resolved |
| `const` inside `$defs` | `Literal[...]` in sub-model via `$ref` | ⚠️ | May not be enforced; use direct `enum` |

**`pattern`, string/number bounds, and `allOf` are not enforced on Gemini OpenAI-compatible.** Validate these server-side.

### Critical: `max_tokens` must be generous

Gemini 2.5 Flash is verbose. When the schema contains open-ended `string` fields (e.g. `reasoning: str`), the model generates more text than a small token budget allows. With `max_tokens=200` and a reasoning field, responses were truncated mid-JSON in 4/5 runs. With `max_tokens=800`, all 5/5 passed.

Treat 800 as a historical starting point from that test, not a universal rule.
Calibrate the token budget on the selected model, schema, and output-length
distribution; use more for multi-finding Cycle schemas when evaluation shows
truncation.

### SGR implication

- Keep a **canonical** semantic schema.
- For this transport: set generous `max_tokens`; back `pattern`, string/number bounds, and `allOf` with server-side validation.
- Treat `minItems` as probabilistic; prefer branch containers over complex union arrays.
- Avoid schema inheritance (`allOf`) — flatten parent fields into the child model instead.
