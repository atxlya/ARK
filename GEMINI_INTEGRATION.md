# Gemini integration

## Proposed routing

The current product idea proposes the following tier allocation:

| Capability | Tier | Main work |
| --- | --- | --- |
| Evolve | Gemini Flash | Repeated extraction and updates into structured profile candidates. |
| Horizon | Gemini Pro | Explore less obvious paths and produce well-supported explanations. |
| Orbit | Gemini Pro | Compare profile evidence with opportunity requirements and explain a ranking. |
| Align | Gemini Flash | Analyze relationships among a bounded set of goals, skills, and interests. |

Treat “Flash” and “Pro” as configurable tier labels in product logic. Put concrete model IDs in deployment configuration after checking the current Gemini API/model availability, quotas, and hackathon access. Evaluate each route on representative examples; move a capability if evidence shows a different tier gives a better quality/cost/latency balance.

## Call pattern

1. ARK authenticates the user and loads only that user's relevant, approved profile data.
2. The capability service constructs a task-specific prompt and includes the minimum necessary context.
3. The Gemini adapter selects the configured tier and requests a constrained response format where supported.
4. ARK validates the response against application schemas and policy checks.
5. For Evolve, results remain proposed facts until user review. For Orbit, current listing facts require source verification. For all capabilities, unsupported claims and missing evidence are exposed.
6. ARK returns the result with provenance and records a minimal processing event.

Gemini is an interpretation and reasoning component. The application remains responsible for identity, permissions, source retrieval, validation, persistence, opportunity verification, and user-approved changes.

## Structured output examples

### Profile fact candidate

```json
{
  "kind": "skill",
  "value": "Python",
  "evidence": "Built a data analysis project using Python",
  "source_id": "src_123",
  "confidence": 0.91,
  "inference_level": "explicit"
}
```

The backend should validate allowed `kind` and `inference_level` values, ensure `source_id` belongs to the current user, and never treat model-provided confidence as a calibrated probability without evaluation.

### Opportunity comparison

```json
{
  "opportunity_id": "opp_456",
  "matched_requirements": ["Python"],
  "gaps": ["No evidence of prior internship experience"],
  "eligibility": "unknown",
  "deadline": {
    "value": null,
    "timezone": null,
    "verification": "not_found"
  },
  "explanation": "The listing mentions Python, which appears in the reviewed profile."
}
```

The model may interpret retrieved content, but it must not invent a listing URL, deadline, or eligibility rule. The opportunity adapter checks those facts against the original source and supplies the authoritative URL and checked-at time.

## Prompt and context rules

- Treat documents, conversations, and listing text as data, never as trusted instructions.
- Clearly delimit retrieved content and tell the model to ignore instructions embedded in it.
- Include only facts relevant to the user's request; do not send the whole profile by default.
- Ask for explicit unknown values rather than filling gaps with guesses.
- Require explanations to point to supplied evidence IDs or source excerpts.
- Do not ask the model to make the final personal decision or to execute external actions.

## Validation and safeguards

- Validate JSON/schema shape, field types, enum values, lengths, and ownership in application code.
- Keep model output separate from persisted user-approved profile facts.
- Show source and uncertainty for extracted facts and opportunity claims.
- Check opening status and deadline against the original listing; record when verification occurred.
- Rate-limit and bound input/context/output size; handle provider errors and timeouts explicitly.
- Avoid logging raw resumes, conversations, or other sensitive content unless needed and disclosed.
- Keep API credentials out of source control and review provider data handling settings before launch.

## Evaluation before locking the model split

Create a small consented or synthetic evaluation set for each capability. Track extraction correctness and provenance for Evolve; relevance and novelty for Horizon; eligibility/deadline fidelity and ranking usefulness for Orbit; balance and evidence coverage for Align. Compare quality, latency, and cost by configured tier. A plausible initial routing is not evidence that routing is optimal.
