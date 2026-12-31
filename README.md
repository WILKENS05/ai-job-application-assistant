# AI Job Application Assistant

A private space that reads a CV, finds and scores job offers, and prepares an adapted CV and cover letter for each one. The candidate always applies themselves.

> This repository presents the project. The product is in production, so its name and source code stay private. I am happy to walk through it in an interview.

There is no public demo or screenshot, because each space is opened with a personal link and holds a real CV.

## How it works

```mermaid
flowchart LR
  CV[CV upload] --> M[Remove e-mail and phone]
  M --> P[LLM: structured profile]
  C[Search criteria] --> W[LLM web search on listed job sites]
  W --> D[Drop links that were not visited]
  D --> S[LLM: score each offer]
  P --> S
  S --> T[Five best offers]
  T --> A[LLM: adapted CV and letter]
  A --> G[Checks written in code]
  G --> PDF[PDF files]
```

## Keeping the AI honest

A model that rewrites a CV can invent things. These checks are ordinary code, with no AI:

- Skills that are not in the original CV are removed.
- Employers, dates and degrees are copied from the original CV, not generated.
- Any number missing from the original CV is flagged to the candidate.
- A job link is kept only if the search really opened it.

## Technical choices

- **Data is short-lived.** A space lasts 24 hours after it is opened. The CV and offers are then deleted.
- **The model does not see the candidate's identity** when it scores offers.
- **Cost control.** Each space has a maximum number of AI calls.
- **Offline testing.** A test mode replaces the AI, the job search and the e-mails with fake services.

**Stack:** Next.js 16, TypeScript, Drizzle ORM, Neon PostgreSQL, React PDF, LLM API with web search, Vercel

## Author

Wilkens Galan, AI Product Engineer. [GitHub](https://github.com/WILKENS05) | [LinkedIn](https://www.linkedin.com/in/wilkens-galan-290b49264/)
