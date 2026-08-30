# Cross-cutting caveats

Provider-neutral failure modes for structured and grammar-constrained output.

## Enforcement is endpoint-specific

A schema may describe a constraint that the endpoint does not enforce. Confirm
the provider or inference engine and read its file under
[`providers/`](./providers/). Do not infer enforcement from request acceptance
or a few conforming samples. Use the provider-neutral
[structured-output test protocol](testing-structured-output.md) against the
deployed endpoint, and repeat it after provider, model, or backend upgrades.

## Descriptions are a weak policy channel

Some runtimes expose `Field(description=...)` to the model; others ignore it.
Keep mandatory policy in the prompt and encode admissibility through types,
required fields, branch-local `Literal` values, and bounded collections.

## Complexity increases generation risk

Deep objects, large required sets, long lists, and open strings increase
truncation, contradiction, repetition, and valid-but-wrong values. Use the
shallowest schema that preserves downstream decisions and audit evidence. Split
independent stages when context, retries, or consumers differ.

## Return deltas, not copied inputs

Echoing source JSON consumes tokens and can corrupt data the caller already owns.
Return stable IDs plus decisions and evidence anchors. When every input requires
a result, validate count, uniqueness, and input/output ID-set equality in code;
join source fields after generation.

## Free text remains unconstrained semantically

A schema-valid string can repeat until token exhaustion. Use purposeful fields,
realistic token limits, enforced length bounds where available, repetition
detection, and explicit truncation handling. A successful parse is not a
successful answer.

## Character allowlists can destroy readable output

A symbol dictionary constrains reachable character and token paths; it does not
control language quality. Observed failure: a Chinese-trained model emitted a
non-ASCII whitespace character. Its exact code point and encoding cause were not
confirmed. After a hard allowlist blocked that character, the model switched to
English but emitted no spaces instead of substituting ASCII space. The output
was constraint-valid and unreadable.

Mitigation:

- Inspect raw Unicode code points and tokenizer pieces before assigning a cause.
- Prefer targeted detection, rejection, or tested normalization over a broad
  character allowlist.
- If an allowlist is mandatory, include required whitespace and punctuation.
  Test the deployed model and tokenizer for spacing, readability, and target
  language—not only character compliance.

## Grammar validity cannot supply version competence

A grammar enforces surface syntax, not knowledge of a language version. Observed
failure: the decoder kept code valid for the required Java version, while the
model prior expected another version. The model labeled valid syntax as an error
inside a comment, announced a correction, retried the disallowed form, and
looped. Comments were the grammar-valid escape hatch.

Mitigation:

- Test target-version competence without grammar before enabling hard decoding.
- State the version in the prompt and validate with the target compiler/toolchain.
- Remove or bound comments when they are not required; grammar-valid free text is
  an escape hatch.
- Cap output and detect repetition. Prefer a bounded
  `generate → compile → repair` pipeline over recursive self-correction.
- If the model keeps fighting the grammar, change the model, prompt, or task
  decomposition instead of tightening the grammar.

## Prescribed reasoning can help or harm

An expert-authored chain can align a weak model and constrain a strong model into
post-hoc justification. Compare a minimal contract, a light checkpoint scaffold,
and the strict chain on representative strata. Keep the variant with the best
task metrics and reproducibility. Put deterministic operations in code.

## Prompt and schema are one contract

The prompt carries task policy and edge handling. The schema carries protocol,
branch locks, and measured reasoning checkpoints. Neither replaces the other.
