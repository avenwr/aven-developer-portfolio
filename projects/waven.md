# Waven Group Bible Study

**An invitation-only workspace for Scripture memorization, devotional study and private group collaboration.**

## Problem

Families and small groups need a shared devotional space that does not turn personal spiritual reflection into a public feed. Personal notes and progress should remain private, while group content should be restricted to authorized participants.

## Solution

Waven combines Scripture memorization, study material, prayer and praise, notes and group collaboration with explicit visibility choices and membership boundaries.

### Key capabilities

- Invitation-based membership, group roles and private personal study.
- Scripture memorization and individual progress tracking.
- Group and private prayer, praise, notes and takeaways.
- Group studies, series, announcements and participant messaging.
- Independent study groups and secure invitation workflows.
- Private personal study libraries and reading plans.

## Architecture (conceptual)

```mermaid
flowchart TD
    U[Authenticated participant] --> M[Membership and access checks]
    M --> G[Authorized group workspace]
    U --> P[Personal study workspace]
    G --> S[Group-shared content]
    P --> N[Author-only notes and progress]
    O[Administrative role] --> M
```

**Stack:** JavaScript single-page application, Supabase Auth, PostgreSQL, row-level security, SQL migrations and Vercel.

## Engineering decisions

Personal content is author-only by design; group content is limited to authorized members. App administration does not automatically grant access to personal notes or private group material. The project maintains separate staging and production resources and documents access-control verification and migration history.

## Development evidence

As of December 6, 2026, the latest production deployment record was READY and corresponded to PR #153, an independent study-group workspace and invitation release. No membership figures or independent security certification are claimed.

## Next focus

Continue improving independent study-group and private study workflows without weakening confidentiality or membership boundaries.

[Back to portfolio](../README.md)
