# Proposed architecture

This architecture combines two reference flows: a personal assistant that onboards a user and continuously updates a personal intelligence graph, and an application stack with FastAPI, Gemini, hybrid retrieval, PostgreSQL/pgvector, and a task/reminder path. The diagrams are design references supplied by the team, not independent requirements. This remains a proposal; build it first as a modular monolith and split components only when there is a measured need.

## Compact architecture overview

```mermaid
flowchart TB
  USER[User] --> WEB[ARK web app and PA]
  WEB --> API[FastAPI: auth, consent, capability routing]
  API --> CAP[ Evolve · Horizon · Orbit · Align ]
  WEB --> ING[Onboarding and input capture]
  ING --> GEM[Gemini: extraction and reasoning]
  CAP --> RET[Hybrid retrieval]
  RET --> GEM
  GEM --> REVIEW[Validate, show evidence, request user review]
  REVIEW --> MEM[Shared personal intelligence graph]
  MEM --> DB[(PostgreSQL + pgvector)]
  GEM --> TOOLS[Scoped function calls]
  TOOLS --> APPROVE[User approves proposed actions]
  APPROVE --> DB
  DB --> HOME[Personalized ARK home and refreshed insights]
  HOME --> WEB
```

On first use, the web app explains ARK, obtains sign-in and consent, then the PA collects background, ambitions, interests, skills, and current activities. Evolve proposes an initial profile and life map; the user reviews it before it enters shared memory. Later conversations and authorized inputs follow the same capture, extraction, review, and graph-update loop, refreshing relevant Evolve, Horizon, Orbit, and Align context.

The user's idea proposes Gemini Flash for Evolve and Align, and Gemini Pro for Horizon and Orbit. Implement that as configurable routing in the Gemini adapter. The attached architecture image's Gemini engine is a shared capability behind each module, not a separate independent model per feature.

## Logical components

| Component | Responsibility |
| --- | --- |
| ARK web application | Welcome and onboarding, conversational PA, profile review, life map, capability views, and personalized home. |
| FastAPI backend | Authenticated API, user isolation, orchestration, validation, persistence, and business rules. |
| Ingestion and extraction | Preserve text, PDFs, images, links, and metadata; extract usable text and track processing status. |
| Gemini intelligence engine | Configurable Flash/Pro calls for structured extraction, capability reasoning, summaries, and narrowly scoped tool requests. |
| Capability router | Direct requests to Evolve, Horizon, Orbit, Align, or PA assistance with task-specific context and output schemas. |
| Personal context and graph service | Maintain profile facts and relationships among background, ambitions, interests, skills, activities, and goals. |
| Hybrid retrieval | Apply user and profile filters; combine keyword search, vector similarity, and graph relationships to return bounded evidence. |
| Function tools | Offer narrowly scoped read/search operations and create task/reminder proposals. Require explicit approval before writes or external actions. |
| PostgreSQL + pgvector | Store approved structured records, provenance, relationships, and embeddings where semantic retrieval is useful. |
| Audit events | Record processing and approved action lifecycle events without unnecessarily logging sensitive content. |

## Suggested data entities

- **UserProfile:** identity reference, locale/timezone, consent settings, and profile version.
- **SourceItem:** source ownership, media type, source timestamp, private storage reference, extracted text reference, and processing state.
- **ProfileFact:** typed fact such as background, skill, project, experience, interest, activity, responsibility, or learning goal; review status; provenance; confidence; timestamps.
- **Goal:** user-authored ambition or objective and links to relevant profile facts.
- **Relationship:** typed edge between profile facts, goals, interests, skills, experiences, and opportunities, with provenance and review status.
- **Opportunity:** listing identity, original URL, source, fetched-at time, eligibility fields, deadline, and verification status.
- **Analysis:** capability, request, profile version, evidence references, model tier/configuration, result, and creation time.
- **ActionProposal:** proposed task/reminder, origin evidence, approval status, and execution history.
- **UserCorrection:** prior value, accepted value, source, and correction time.

Use relational storage for identity, exact fields, and relationships. Add vector search for semantic retrieval. Similarity is a retrieval hint, not proof that two facts or entities are identical.

## Trust boundaries

- The browser is untrusted; authorize every read and write server-side for the current user.
- Uploaded text, documents, and external listings are untrusted data, including instructions embedded in their contents.
- Gemini output is untrusted until it passes schema, ownership, and business-rule validation. Profile changes require user review.
- External opportunity pages are authoritative for their listing details; cached or model-generated summaries can become stale.
- Function calls do not bypass application authorization. Read tools are scoped to the signed-in user; writes and reminders remain proposals until approved.
- Secrets stay in environment-specific secret storage; only placeholder variable names belong in `.env.example`.

## Suggested implementation shape

The proposal PDF suggests Next.js, FastAPI, PostgreSQL/pgvector, and Google Cloud for an academic-focused build. Those remain candidate technologies for this wider personal-intelligence concept; the diagrams do not establish a mandatory stack. Confirm team capacity, hackathon constraints, current Gemini model availability, quotas, and hosting access before implementation.
