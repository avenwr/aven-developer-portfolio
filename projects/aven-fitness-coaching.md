# Aven Fitness Coaching

**A coach-controlled assessment, programming and review platform for Aven Fitness.**

## Problem

An online coach needs to connect movement assessments, client check-ins, exercise knowledge, program decisions and subsequent review without duplicating the workout delivery system. Generic workout tracking alone does not capture the reasoning behind changes to a client's program.

## Solution

Aven Fitness Coaching brings the coaching workflow into a dedicated workspace. It supports separate coach and client experiences, assessment evidence, program drafts, approval, check-ins and longitudinal decision support. Workout delivery and execution remain in a separate existing platform, PT Distinction.

### Key capabilities

- Client onboarding, assessment submission and coach review.
- Structured movement observations and private coach reasoning notes.
- Exercise knowledge with field-level provenance and governed programming rules.
- Client-specific program drafts, coach review and explicit approval.
- Longitudinal coaching context across assessment, programming and progress workflows.

## Architecture (conceptual)

```mermaid
flowchart TD
    C[Client portal] --> A[Assessment and check-in evidence]
    T[Coach portal] --> A
    A --> R[Coach review and decision support]
    E[Governed exercise knowledge] --> R
    R --> D[Program draft]
    D --> H[Human coach approval]
    H --> P[Manual workout delivery handoff]
    P --> F[Client feedback and reassessment]
    F --> R
```

**Stack:** Next.js App Router, TypeScript, Tailwind CSS, Supabase Auth / PostgreSQL / Storage, Vercel, GitHub.

## Engineering decisions

The system separates coaching decisions from workout execution. Exercise-library evidence informs draft generation, while the coach retains approval and delivery authority. Missing required evidence is not treated as reassurance or medical clearance. The architecture avoids automatic publishing and does not present internal coach reasoning to clients.

Development includes versioned database changes, automated checks, separate staging and production resources, and documented release verification. These are design and engineering practices, not a claim of independently certified security or clinical efficacy.

## Development evidence

As of the December 6, 2026 review, the latest production deployment record was READY and corresponded to a GitHub merge associated with PR #981. This is a pull request identifier, not a count of merged changes or customers.

## Next focus

Continue refining coaching decision support, usability and evidence-based program review, with human approval remaining central.

[Back to portfolio](../README.md)
