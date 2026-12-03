# ARK

## A Gemini-powered personal intelligence and life alignment system

ARK helps people understand how their ambitions, interests, skills, experiences, and opportunities connect. Its goal is to help individuals see the bigger picture, discover paths they may overlook, and make informed choices about where they want to go.

> **Understand your bigger picture. Discover possibilities. Shape your future.**

## The problem

Imagine a university student who wants to secure a high-paying placement by graduation, build expertise in technology and finance, pursue an MBA abroad, learn German, explore video editing, and grow a professional network.

The ambitions are clear, but the connections are not. Would German support international study? Could video editing become freelance work, a complementary skill, or simply a personal interest? Which career paths combine technology and finance?

Personal information, learning activities, opportunities, and ambitions are spread across different platforms. People are left to connect those pieces and weigh their choices on their own.

## The solution

ARK creates a shared personal context from information a person chooses to provide. Gemini helps interpret that information, explore possibilities, assess opportunities, and analyze relationships among goals and experiences. ARK brings the results together in a **Personal Intelligence Graph**, visualized as an interactive **Personal Life Map**.

The user remains in control: profile changes are reviewable, opportunity details link to original sources, and decision support explains trade-offs without dictating a choice.

## The four intelligence pillars

### Evolve — personal understanding

The student uploads a resume and shares ambitions through a conversation with ARK. Evolve uses Gemini to identify programming skills, projects, experiences, interests, and career goals, then turns them into structured profile data. As the student gains experience or changes direction, the profile can evolve with them.

### Horizon — possibility discovery

The student asks, “What other career fields could I explore based on my interests?” Horizon uses Gemini's reasoning to surface possibilities beyond their existing awareness, such as quantitative research, computational biology, AI cybersecurity, or fintech. It explains how each path connects to the student's capabilities and what additional skills may be useful.

### Orbit — opportunity intelligence

The student asks, “Find AI internships suitable for my current skills.” Orbit compares opportunities retrieved from external sources with the student's profile, including eligibility, required skills, deadlines, and relevance. It highlights strengths and gaps and provides original sources so the student can verify current details.

### Align — relationship and decision intelligence

The student asks, “Will learning German help with my MBA abroad ambitions?” Align explores potential connections, benefits, limitations, and time trade-offs. It can also help consider whether video editing may become freelance work, a complementary skill, or remain a personal interest. Align supports the student's decision without making it for them.

## Personal Intelligence Graph and Life Map

The four pillars share context through ARK's Personal Intelligence Graph. Ambitions, interests, skills, experiences, and opportunities are represented as connected nodes.

For example, an AI placement ambition can connect to programming skills, completed projects, and relevant internships. An international education ambition can connect to finance knowledge, language learning, and international exposure.

When a student adds a new interest, Align evaluates its relationships to the existing profile. The graph and interactive Life Map evolve after the user reviews and confirms the proposed connection.

## Proposed Gemini model routing

The current design assigns **Gemini Flash** to Evolve and Align, and **Gemini Pro** to Horizon and Orbit. These are proposed model tiers; concrete model IDs and routing should remain configurable and be evaluated for quality, latency, and cost before implementation.

## Why ARK matters

Conventional productivity tools tend to organize separate activities. ARK focuses on understanding the person behind them. Gemini supports personal understanding, possibility discovery, opportunity evaluation, and decision intelligence through one shared context.

> ARK is not just about managing what you do. It is about understanding why it matters to where you want to go.

## Repository guide

- [Product overview](docs/PRODUCT_OVERVIEW.md) — vision, user journey, principles, and capability details.
- [Architecture](docs/ARCHITECTURE.md) — proposed components, system boundaries, and architecture diagram.
- [Workflow](docs/WORKFLOW.md) — end-to-end product flows and academic MVP workflow diagram.
- [Gemini integration](docs/GEMINI_INTEGRATION.md) — model routing, structured output, grounding, and validation.
- [Roadmap](docs/ROADMAP.md) — proposed build sequence.

## Project status

This repository currently contains product and technical planning documents. The architecture and workflows describe a proposal, not a deployed system. Opportunity sources, model IDs, integrations, and hackathon scope should be confirmed before implementation.
