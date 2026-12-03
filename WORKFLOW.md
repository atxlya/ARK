# Product workflow

<img width="1376" height="768" alt="WhatsApp Image 2026-12-03 at 22 34 41" src="https://github.com/user-attachments/assets/9670c3ff-cafe-46d5-9461-0a0c8ba2c683" />

## Shared input-to-profile flow

1. **Capture:** the user pastes text or uploads a supported document and sees what will be processed.
2. **Preserve:** ARK stores a private source reference and source metadata before interpretation.
3. **Extract:** Evolve asks Gemini for candidate profile facts in a constrained schema.
4. **Validate:** the backend checks the schema, normalizes values, detects missing evidence, and associates facts with source spans or excerpts where available.
5. **Review:** the user accepts, edits, or rejects each proposed fact. Only accepted facts update the active profile.
6. **Use:** the user selects Horizon, Orbit, or Align. ARK retrieves only relevant profile facts and evidence for that request.
7. **Explain:** the answer shows its reasoning, relevant profile evidence, uncertainty, and any external source references.
8. **Correct:** user edits are saved as the source of truth and can inform future extraction behavior.

## Evolve: resume to reviewed profile

**Input:** a resume or other user-provided document.

**Flow:** extract skills, projects, experience, interests, and learning goals as separate candidate facts; attach source evidence; flag ambiguous dates or inferred skills; ask the user to review and correct them.

**Output:** a structured profile with accepted facts and provenance. Do not silently convert a keyword mention into a demonstrated skill or experience claim.

## Horizon: profile to exploration map

**Input:** reviewed profile plus a request to explore beyond current interests.

**Flow:** generate candidate fields; retrieve concise supporting context where the product has reliable reference material; connect each candidate to specific user profile signals; note what is a hypothesis and where information is missing.

**Output:** a small set of possibilities, each with “why this could connect,” “what the field involves,” possible gaps, and a low-risk next step to learn more. Avoid presenting the set as exhaustive or definitive.

## Orbit: profile to opportunity comparison

**Input:** a request such as “Find AI internships suitable for my current skills.”

**Flow:** retrieve listings from configured sources; fetch or confirm each listing at its original source; parse eligibility, skills, location, and deadline; compare requirements to reviewed profile facts; flag unknowns and hard eligibility mismatches; rank with an explainable rubric.

**Output:** opportunity, original source link, checked-at time, deadline and timezone if available, eligibility assessment, matched skills, gaps, and reason for rank. If original-source verification fails, mark the listing unverified and do not present its deadline as confirmed.

## Align: question to relationship analysis

**Input:** a user question relating goals, skills, or interests.

**Flow:** identify the user's stated goal; retrieve relevant profile facts; reason about direct and indirect connections; identify assumptions, limitations, and counter-considerations.

**Output:** a balanced analysis with possible benefits, limitations, trade-offs, and practical questions the user may want to investigate. The user remains the decision-maker.

## Failure and uncertainty behavior

- If a source cannot be read, say so and allow the user to retry or provide text.
- If a date is relative or ambiguous, retain the source timestamp and timezone context and request confirmation.
- If profile evidence is insufficient, ask for more information or state the evidence gap.
- If sources disagree, show the conflict instead of silently selecting one.
- If Gemini or an external source is unavailable, preserve the input and show a recoverable processing state.
