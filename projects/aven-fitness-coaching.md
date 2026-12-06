# Aven Fitness Coaching

**A coach-controlled assessment, programming and review platform for Aven Fitness.**

## The problem

Online coaching requires more than workout logging. Assessment evidence, exercise selection, client feedback and program decisions need a connected workflow without duplicating the workout delivery platform.

## The solution

Aven Fitness Coaching provides separate coach and client experiences, assessment submissions, structured movement observations, coach reasoning notes, exercise knowledge, program drafts, explicit coach approval and longitudinal review. PT Distinction remains the workout delivery and execution system.

## Technology

Next.js App Router, TypeScript, Tailwind CSS, Supabase Auth, PostgreSQL and Storage, Vercel, GitHub.

## Conceptual architecture

```mermaid
flowchart TD
  C[Client portal] --> E[Assessment and check-in evidence]
  T[Coach portal] --> E
  E --> R[Coach review and decision support]
  K[Governed exercise knowledge] --> R
  R --> D[Program draft]
  D --> H[Human coach approval]
  H --> P[Manual workout delivery handoff]
  P --> F[Feedback and reassessment]
  F --> R
```

## Engineering decisions

- Separate coaching decisions from workout execution.
- Track exercise-library provenance and govern how evidence informs draft programming.
- Keep approval, delivery and consequential decisions under coach control.
- Keep internal reasoning private and avoid treating missing evidence as medical clearance.
- Use separate staging and production environments, versioned migrations, automated checks and release verification.

## Development milestone

The December 6, 2026 repository and deployment review confirmed a READY Vercel production deployment corresponding to GitHub PR #981. This is a pull request identifier, not a count of merged changes or users.

## Next focus

Refine coaching decision support, usability and evidence-based program review while maintaining human approval.

[Back to portfolio](../README.md)
