# vLLM Structured Outputs

Rules for calling vLLM through its OpenAI-compatible API and structured-output
request parameters. Server deployment and runtime configuration are outside
this skill. Canonical upstream guide: [vLLM Structured
Outputs](https://docs.vllm.ai/en/latest/features/structured_outputs/).

## Applicability gate — confirm vLLM first

Before applying anything in this file, **explicitly ask the user to confirm that
the inference engine serving the endpoint is vLLM**. An OpenAI-compatible URL,
SDK, or request shape is not sufficient evidence that the engine is vLLM.

Do not apply this reference to hosted model-vendor APIs. OpenAI, Anthropic,
Google/Gemini, xAI, and other vendors use their own inference implementations
and structured-output contracts; use the matching vendor documentation and
provider reference instead. If the engine is unknown, stop and confirm it with
the user before selecting a transport profile.

## Documentation freshness gate

Before constructing a vLLM request, open the current official [Structured
Outputs guide](https://docs.vllm.ai/en/latest/features/structured_outputs/) and
[complete examples](https://docs.vllm.ai/en/latest/examples/features/structured_outputs/).
If the deployed vLLM version is pinned or differs from `latest`, use the
documentation for that deployed version. Treat the request shapes below as a
starting point: the official documentation for the actual version wins if any
field, constraint, or example differs.

## Send the constraint in the request

A prompt that describes JSON is not constrained decoding. For JSON Schema,
prefer the portable OpenAI-compatible request:

```python
response_format={
    "type": "json_schema",
    "json_schema": {
        "name": "ticket_decision",
        "schema": TicketDecision.model_json_schema(),
    },
}
```

Keep the same response contract and field semantics in the prompt; vLLM's guide
notes that this normally improves results.

The OpenAI Python client's `beta.chat.completions.parse` can accept a Pydantic
model directly as `response_format` and return `message.parsed`, but vLLM labels
this **Experimental Automatic Parsing** and documents it with a version-specific
OpenAI client example. Use it only after client/server compatibility testing;
keep the raw JSON Schema `response_format` above as the portable fallback.

Do not import OpenAI's provider-specific claim that `strict: true` is the switch
that enables enforcement. The current vLLM example uses `response_format`
without `strict`; constrained decoding is implemented by vLLM's selected
backend. If a client includes `strict` for compatibility, verify its effect on
the deployed vLLM version instead of treating the OpenAI enforcement table as a
vLLM guarantee.

## vLLM-specific constraint forms

The current vLLM pages demonstrate two request shapes: `choice`, `regex`, and
`grammar` through `extra_body.structured_outputs`; JSON Schema and the complete
`structural_tag` example through `response_format`. Use the documented shape
for the selected constraint rather than forcing every mode into one wrapper.
[Source: feature guide](https://docs.vllm.ai/en/latest/features/structured_outputs/#online-serving-openai-api),
[source: complete examples](https://docs.vllm.ai/en/latest/examples/features/structured_outputs/#example-materials).

- `json`: follow a JSON Schema;
- `choice`: emit exactly one allowed choice;
- `regex`: match a regular expression;
- `grammar`: follow a context-free EBNF grammar;
- `structural_tag`: follow schemas inside specified tags.

### Minimal request arguments

Assume the surrounding call is `client.chat.completions.create(model=model,
messages=messages, ...)`.

```python
# choice
extra_body={
    "structured_outputs": {"choice": ["positive", "negative"]}
}

# regex
extra_body={
    "structured_outputs": {"regex": r"\w+@\w+\.com\n"},
    "stop": ["\n"],
}
```

The vLLM guide warns that regex syntax depends on the selected structured-output
backend: its current examples identify Rust-style regex for `xgrammar`,
`guidance`, and `outlines`, and Python `re` syntax for `lm-format-enforcer`.
[Source](https://docs.vllm.ai/en/latest/features/structured_outputs/#online-serving-openai-api).

For `json`, use the Pydantic `response_format` example above. This matches the
current vLLM online example, which passes `model_json_schema()` as the JSON
Schema. [Source](https://docs.vllm.ai/en/latest/features/structured_outputs/#online-serving-openai-api).

### What `context-free grammar` means here

The vLLM guide describes `grammar` as a **context-free EBNF grammar** and says
it can define complete output languages such as SQL. Its example supplies the
grammar as a string whose entry rule is `root`; the demonstrated productions
use `::=`, references to other rules, quoted output literals, and `|` choices.
This is the documented vLLM request format—not a separate reasoning prompt.
[Source](https://docs.vllm.ai/en/latest/features/structured_outputs/#online-serving-openai-api).

```python
simplified_sql_grammar = """
root ::= select_statement
select_statement ::= "SELECT " column " from " table " where " condition
column ::= "col_1 " | "col_2 "
table ::= "table_1 " | "table_2 "
condition ::= column "= " number
number ::= "1 " | "2 "
"""

extra_body={
    "structured_outputs": {"grammar": simplified_sql_grammar}
}
```

The current complete vLLM example represents `structural_tag` through
`response_format`: it shows `structures` entries with `begin`, `schema`, and
`end`, plus a `triggers` list. The feature guide describes this mode as applying
a JSON Schema within specified tags in generated text.
[Source](https://docs.vllm.ai/en/latest/examples/features/structured_outputs/#example-materials).

```python
response_format={
    "type": "structural_tag",
    "structures": [{
        "begin": "<function=get_weather>",
        "schema": {
            "type": "object",
            "properties": {"city": {"type": "string"}},
            "required": ["city"],
        },
        "end": "</function>",
    }],
    "triggers": ["<function="],
}
```

Current `StructuredOutputsParams` validates that exactly one primary constraint
is selected. For offline inference, use it on sampling parameters. Constraint
support and combination rules can change by vLLM version, so preflight the
actual server/model combination.

## Verification checklist

- [ ] User explicitly confirmed that the inference engine is vLLM.
- [ ] Endpoint is not a hosted model-vendor API with its own inference contract.
- [ ] Current or deployed-version official vLLM documentation was checked.
- [ ] Prompt and schema describe the same fields and semantics.
- [ ] Request uses the transport and fields documented for that vLLM version.
- [ ] Pydantic validates successful content again in application code.
- [ ] Tests cover malformed semantics, repetition/truncation, and the actual backend/model—not only valid JSON.
