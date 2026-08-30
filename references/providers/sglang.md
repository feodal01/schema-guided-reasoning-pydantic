# SGLang Structured Outputs

Rules for request-level constrained generation through SGLang's
OpenAI-compatible or native API. Server deployment and runtime configuration
are outside this skill.

Official sources:

- [Structured Outputs](https://docs.sglang.io/advanced_features/structured_outputs.html)
- [Sampling Parameters](https://docs.sglang.io/basic_usage/sampling_params.html)

## Applicability gate — confirm SGLang first

Before using this file, **explicitly ask the user to confirm that SGLang is the
inference engine serving the endpoint**. An OpenAI-compatible SDK, URL, or
request shape does not identify the underlying engine.

Do not apply this reference to OpenAI, Anthropic, Gemini, xAI, or another hosted
vendor: those providers have their own inference implementations and contracts.
If a gateway fronts SGLang, confirm that it forwards `response_format` and the
SGLang request extensions instead of stripping or rewriting them.

## Documentation freshness gate

Check the current official pages before constructing a request. If SGLang is
version-pinned, use documentation or source for that deployed version. Request
fields, supported grammar backends, and structural-tag shapes can change; this
file is a starting point, not a version-independent specification.

## JSON Schema with Pydantic

For the OpenAI-compatible Chat Completions API, use the portable
`response_format` shape documented by SGLang, then validate returned content.

```python
from typing import Literal

from openai import OpenAI
from pydantic import BaseModel, ConfigDict

class TicketDecision(BaseModel):
    model_config = ConfigDict(extra="forbid")
    route: Literal["billing", "technical", "unknown"]
    confidence: float

client = OpenAI(base_url="http://localhost:30000/v1", api_key="None")
completion = client.chat.completions.create(
    model="<served-model-id>",
    messages=[
        {"role": "system", "content": "Classify using the response contract."},
        {"role": "user", "content": "I was charged twice."},
    ],
    response_format={
        "type": "json_schema",
        "json_schema": {
            "name": "ticket_decision",
            "schema": TicketDecision.model_json_schema(),
        },
    },
)

content = completion.choices[0].message.content
assert content is not None
decision = TicketDecision.model_validate_json(content)
```

Keep the response contract and field semantics in the prompt too; the SGLang
guide explicitly recommends format instructions for better output quality.

The documented SGLang example does not use OpenAI's provider-specific
`strict: true` switch. Do not import OpenAI enforcement assumptions merely
because the request is OpenAI-compatible; preflight the actual SGLang version,
model, and grammar backend.

## Constraint forms

SGLang currently documents these request-level modes:

| Constraint | OpenAI-compatible request | Native `/generate` sampling parameter |
|---|---|---|
| JSON Schema | `response_format.type="json_schema"` | `json_schema` JSON string |
| Regular expression | `extra_body={"regex": ...}` | `regex` string |
| EBNF grammar | `extra_body={"ebnf": ...}` | `ebnf` string |
| Structural tags | `response_format.type="structural_tag"` | `structural_tag` JSON string |

The current guide states that only one of `json_schema`, `regex`, or `ebnf` can
be selected per request. Treat structural tags as a separate documented mode;
do not combine constraints unless the deployed-version documentation explicitly
supports the combination. [Source](https://docs.sglang.io/advanced_features/structured_outputs.html).

SGLang's examples place `regex` and `ebnf` directly in `extra_body`; they do not
use vLLM's `structured_outputs` wrapper. The current SGLang guide also does not
document a separate `choice` request field. Represent a closed choice through a
JSON Schema enum or a suitable regex when that matches the response contract.

### Regex

```python
completion = client.chat.completions.create(
    model="<served-model-id>",
    messages=[{"role": "user", "content": "What is the capital of France?"}],
    extra_body={"regex": "(Paris|London)"},
)
```

The current SGLang guide documents regex support for XGrammar, Outlines, and
llguidance but does not specify one cross-backend regex-syntax guarantee. Test
the exact backend and pattern rather than copying syntax from vLLM or a
programming-language regex engine.

### EBNF

```python
capital_grammar = r'''
root ::= city | description
city ::= "London" | "Paris" | "Berlin" | "Rome"
description ::= city " is the capital of " country
country ::= "England" | "France" | "Germany" | "Italy"
'''

completion = client.chat.completions.create(
    model="<served-model-id>",
    messages=[{"role": "user", "content": "Describe the capital of France."}],
    extra_body={"ebnf": capital_grammar},
)
```

Here EBNF defines the complete allowed output language through a `root` rule,
productions using `::=`, references, quoted literals, and alternatives. The
current guide says XGrammar and llguidance support this mode, while Outlines
does not. It also notes that default XGrammar currently uses GGML BNF format;
verify the accepted grammar syntax for the deployed backend and version.
[Source](https://docs.sglang.io/advanced_features/structured_outputs.html).

### Structural tags

Structural tags constrain JSON content between selected begin/end markers. The
current OpenAI-compatible example uses `response_format`:

```python
response_format={
    "type": "structural_tag",
    "structures": [{
        "begin": "<function=route_ticket>",
        "schema": TicketDecision.model_json_schema(),
        "end": "</function>",
    }],
    "triggers": ["<function="],
}
```

The guide also shows a newer XGrammar `triggered_tags` representation. Choose
the shape documented for the deployed SGLang version and active backend rather
than assuming the vLLM structural-tag payload is interchangeable.
[Source](https://docs.sglang.io/advanced_features/structured_outputs.html).

## Native SGLang request

The native `/generate` endpoint expects constrained-decoding fields inside
`sampling_params`; JSON Schema is serialized as a string:

```python
import json

payload = {
    "text": "Classify the ticket in JSON.",
    "sampling_params": {
        "temperature": 0,
        "max_new_tokens": 128,
        "json_schema": json.dumps(TicketDecision.model_json_schema()),
    },
}
```

This is an alternative transport, not an additional schema layer. Use either
the OpenAI-compatible request or the native request that matches the caller.
[Source](https://docs.sglang.io/basic_usage/sampling_params.html).

## Verification checklist

- [ ] User explicitly confirmed that the inference engine is SGLang.
- [ ] Endpoint is not a hosted vendor API with its own structured-output contract.
- [ ] Current or deployed-version SGLang documentation was checked.
- [ ] Gateway, if present, forwards the selected SGLang fields.
- [ ] No undocumented constraint combination is used; only one of JSON Schema, regex, or EBNF is selected.
- [ ] Grammar or regex syntax matches the active backend.
- [ ] Prompt and schema describe the same response semantics.
- [ ] Pydantic validates successful JSON again in application code.
- [ ] Tests cover schema semantics, repetition/truncation, and the deployed model/backend.
