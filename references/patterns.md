# SGR Patterns Playbook

Use SGR only when the scaffold improves target-model metrics.

The examples are compact adaptations of Rinat Abdullin's
[SGR Patterns](https://abdullin.com/schema-guided-reasoning/patterns). They use
current Pydantic v2 [annotated fields](https://docs.pydantic.dev/latest/concepts/fields/#the-annotated-pattern)
and [discriminated unions](https://docs.pydantic.dev/latest/concepts/unions/#discriminated-unions-with-str-discriminators).
Provider transport is omitted; use the matching file under
[`providers/`](providers/) for the API call.

```python
from typing import Annotated, Literal

from pydantic import BaseModel, Field
```

## 1) Cascade

Use when a decision depends on ordered checkpoints. Define one object with fields
in execution order:

`reasoning summary → route locks → decision-impact fields → evidence/detail`

Adapted candidate-evaluation example:

```python
class CandidateDecision(BaseModel):
    evidence_summary: str
    skill_match: Annotated[int, Field(ge=1, le=10)]
    decision: Literal["hire", "hold", "reject"]
```

The model emits a summary, then a bounded assessment, then the decision. Field
order defines the requested output/checkpoint order; it does not prove faithful
internal reasoning.

## 2) Routing

Use for mutually exclusive branches with different required fields. Prefer
separate branch containers; use discriminated unions only when the provider
supports them. Lock each branch with a single-value `Literal` and branch-local
code set.

Adapted support-triage example:

```python
class HardwareCase(BaseModel):
    kind: Literal["hardware"]
    component: Literal["battery", "display", "keyboard"]


class SoftwareCase(BaseModel):
    kind: Literal["software"]
    application: str


class UnknownCase(BaseModel):
    kind: Literal["unknown"]
    summary: str


class SupportTriage(BaseModel):
    issue: HardwareCase | SoftwareCase | UnknownCase = Field(
        discriminator="kind"
    )
```

The `kind` literal selects one branch and makes only that branch's fields
required. Check the provider reference before using the generated `oneOf` and
discriminator schema.

## 3) Cycle

Use for bounded factors, findings, or tool calls. Define a list item model plus
explicit minimum and maximum lengths.

Adapted risk-assessment example:

```python
class RiskFactor(BaseModel):
    explanation: str
    severity: Literal["low", "medium", "high"]


class RiskAssessment(BaseModel):
    factors: Annotated[
        list[RiskFactor],
        Field(min_length=2, max_length=4),
    ]
```

This encodes two to four complete reasoning items. Verify that the deployed
endpoint enforces `minItems` and `maxItems`; Pydantic validation remains required.

## Composition

- Cascade: top-level sequence.
- Routing: branch selection within a step.
- Cycle: bounded repeated items.

The article composes Routing and Cycle to emit multiple typed tool actions:

```python
class SendEmail(BaseModel):
    kind: Literal["send_email"]
    recipient: str
    subject: str


class CreateTicket(BaseModel):
    kind: Literal["create_ticket"]
    customer_id: str
    priority: Literal["low", "medium", "high"]


Action = Annotated[
    SendEmail | CreateTicket,
    Field(discriminator="kind"),
]


class ActionPlan(BaseModel):
    actions: Annotated[list[Action], Field(min_length=1, max_length=4)]
    summary: str
```

Here Cycle bounds `actions`; Routing constrains every item. Execute actions only
after application validation and authorization.

## Provider adaptation

If an API rejects `oneOf` in array items, replace `list[A | B]` with
separate `list[A]` and `list[B]` fields. Preserve branch-local `Literal` locks.

## Anti-Patterns

1. Shared enum + `model_validator` for route admissibility.
2. Missing branch literal lock.
3. Deeply nested schemas whose fields do not change downstream decisions.
4. Echoing source objects instead of returning stable IDs plus result deltas.
5. Open-ended text fields without repetition, truncation, and token-budget tests.
6. Forcing one expert-authored reasoning chain across models without comparing a
   lighter scaffold.
7. Relying on field descriptions for mandatory behavior — see
   [`cross-cutting-caveats.md`](cross-cutting-caveats.md).
8. Using a character allowlist as language control without Unicode, whitespace,
   and tokenizer tests.
9. Using a grammar to compensate for missing target-version competence while
   leaving comments as an unbounded repair channel.
