# role-craft

Tailors a resume to a specific job description, so it passes ATS screening,
without inventing anything.

**Status: designed, not built yet.** This repo holds the product scope, the
architecture and a step-by-step implementation plan. There's no code yet.

## The idea

Career switchers have to rewrite their resume for every application, in the
language of a new field. role-craft takes a job description (a URL or pasted
text) and a resume (PDF or text), finds the gaps, and rewrites the existing
content to match the role.

The rule that shapes the design: **it never fabricates.** It only rewrites what
is already in the resume. If the job needs a skill that isn't there, it asks
"Do you have experience with X?" before adding it, and flags what it can't
fill. The user reviews a before/after diff and edits the final version before
downloading it.

## Planned architecture

- **Client:** Next.js, Tailwind and shadcn/ui, with a diff view. No accounts;
  session state only.
- **Server:** FastAPI. PDF parsing with pdfplumber, job scraping with httpx
  (Playwright as fallback), ATS scoring with spaCy and sentence-transformers,
  and streamed AI calls for gap analysis, clarifying questions and the
  rewrite. The model provider can be swapped.

## Documents

- [project-scope.md](project-scope.md): problem, target user, decisions and guardrails
- [Tech-Stack.md](Tech-Stack.md): architecture and libraries
- [IMPLEMENTATION.md](IMPLEMENTATION.md): 20 build phases, from server setup to deployment
