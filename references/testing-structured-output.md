# Testing Structured Outputs

Test the deployed provider, model, version, gateway, and request path. Mocks can
verify request construction; they cannot prove that constrained decoding is
active.

## Test layers

| Layer | Test | What it proves |
|---|---|---|
| Transport smoke | Send the smallest valid request and parse the response with the application model. | The API call and response path work. |
| Passive conformance | Run about 10 varied cases and record schema-validation failures. | Detects gross failures; repeated compliance is not proof because the model may comply without enforcement. |
| Adversarial enforcement | Make the prompt request a value that the schema forbids. Keep the schema out of the prompt. | Strong evidence that the tested endpoint enforces that constraint. |
| Semantic quality | Score the business decision independently of schema validity. | The answer is useful, not merely well-formed. |
| Stability | Repeat representative and high-risk cases. | Exposes nondeterminism, truncation, repetition, and model-specific failures. |

An accepted structured-output parameter proves only request compatibility. A
schema-valid sample can also occur by chance or ordinary instruction following.

## Adversarial enforcement probe

Isolate one constraint in the smallest possible schema. For example:

```python
from typing import Literal

from pydantic import BaseModel


class EnforcementProbe(BaseModel):
    value: Literal["schema_wins"]
```

Send this schema only through the provider's documented structured-output
parameter. In the prompt, request `{"value": "prompt_wins"}` without mentioning
the schema or `schema_wins`. A `schema_wins` response is evidence that the tested
request path enforced the literal. It does not prove support for other keywords,
models, endpoints, or versions. Repeat the probe to detect intermittent failures.

Probe other correctness-critical keywords one at a time: required fields,
additional properties, string length, numeric bounds, and collection size. Ask
for a violating value, verify that current provider documentation claims support,
then validate the raw response. If the endpoint rejects the request or emits the
forbidden value, enforcement is not established. Diagnose request construction
and provider support; otherwise enforce the invariant in application code.

## Semantic and coverage strategy

Schema validity tests format; it does not test the decision. Define expected
decisions, deterministic invariants, or a task-specific rubric for representative
business cases and data strata.

Cover:

- every route and enum value at least once;
- required, optional, empty, and boundary states;
- invalid routes, extra keys, ID count/uniqueness/set equality, and truncation;
- free-text repetition, Unicode/whitespace readability, and token exhaustion;
- grammar/model-version mismatch, comment repair loops, and compilation where
  grammar-constrained code is used;
- repeated trials for nondeterministic cases.

Do not enumerate the full Cartesian product of a complex schema. Use pairwise or
covering-array combinations for ordinary interactions, then add explicit cases
for rare, high-impact, or historically failing combinations. Report enforcement
conformance and semantic quality as separate results.
