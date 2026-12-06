# Seminary Study App

**A private cross-device academic workspace for seminary coursework and study.**

## Problem

Course documents, class notes, deadlines, language review and study preparation often live across unrelated tools. I wanted a private workspace that connects them without replacing established theological research libraries or doing graded work on my behalf.

## Solution

The application organizes semesters, courses, assignments, notes, documents, study cards and language review. Study tools can use explicitly approved source materials to prepare practice questions and exam study guides.

### Key capabilities

- Semester and course organization, weekly plans and deadline tracking.
- Private notes and academic document storage, including an in-app Word viewer.
- Review-first syllabus import and planning proposals.
- Source-grounded practice quizzes and exam study guides.
- Koine Greek and Biblical Hebrew review decks with mastery tracking.
- Opt-in AI Study Coach with a read-only access boundary.

## Architecture (conceptual)

```mermaid
flowchart TD
    U[Private authenticated workspace] --> C[Courses and planning]
    U --> N[Notes and documents]
    N --> G{Explicit study approval}
    G -->|Approved material| S[Practice quizzes and study guides]
    G -->|Not approved| X[Private material stays excluded]
    C --> A[Assignment submission workspace]
    A --> B[Excluded from study connector]
```

**Stack:** Next.js, React, TypeScript, Tailwind CSS, Supabase Auth / PostgreSQL / private Storage, Vercel, GitHub.

## Engineering decisions

Official deadlines and personal preparation dates are separate concepts. Imported syllabus proposals require review before becoming calendar entries. AI study access is opt-in; assignment submission content is excluded from the relevant study workflows. The application is private and complements existing research tools rather than replacing them.

## Development evidence

As of December 6, 2026, the latest production deployment record was READY and corresponded to a GitHub merge associated with PR #68. The project is designed for personal academic use; no public adoption claims are made.

## Next focus

Improve review workflows and course organization while maintaining source grounding, academic boundaries and private-by-default storage.

[Back to portfolio](../README.md)
