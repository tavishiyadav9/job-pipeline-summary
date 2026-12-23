# Automated job application pipeline: project summary

A Python system that finds job openings, scores them and drafts application materials. I built it for my own job search and ran it from January to August 2026.

**Why there is no code here:** the full repository is private because it holds personal details from my job search. This page explains how the system works.

| Measure | Result |
| --- | --- |
| Openings found | 500+ a day |
| Sources | 8, including five hiring platforms' public job boards |
| Schedule | 3 runs a day on GitHub Actions |
| Tests | 739 passing, with every outside service mocked |
| Running cost | about $5 a month |

## How it works

```mermaid
flowchart LR
  A[8 job sources] --> B[Clean up and remove duplicates]
  B --> C[Score with fixed rules]
  C --> D[Notion database]
  D --> E[I pick the jobs]
  E --> F[Claude drafts a resume and cover letter]
  D --> G[Daily email and follow-ups]
```

1. **Find.** Each source has its own small adapter that returns jobs in one shared format. If one source fails, the others still run.
2. **Score.** Fixed rules score every job, with no AI cost. A larger Claude model takes a second look at the top matches only.
3. **Sort.** Jobs go into a Notion database as approved, new or backlog, depending on the score. Old ones are archived automatically.
4. **Draft.** For the jobs I pick, Claude drafts a resume and cover letter. The system never submits an application.
5. **Track.** It sends a morning email, reads the inbox for interview and rejection messages, and reminds me about follow-ups.

A Flask web app with 10 tabs covers the manual work, such as adding a job by hand, drafting answers and preparing for interviews.

## Design choices

- **Rules before AI.** Scoring uses fixed rules instead of a language model, so it costs nothing to run. It has 194 tests, the most of any part.
- **One source of facts.** Every draft must use a single file of verified facts about me. Skills and numbers that aren't in that file can't be used, which guards against made-up claims.
- **Drafts only on request.** An earlier version drafted materials for every approved job. The later one drafts only for the jobs I choose.
- **Two sizes of model.** A small Claude model handles routine drafts, and a larger one handles the few that need more reasoning.

## Known limits

- Matching inbox messages to companies is loose, so similar company names can be confused.
- Free tiers limit how many results some sources return.
- Scheduled runs can start late on GitHub's free plan.

## Tools

Python, Claude API, Notion API, Flask, GitHub Actions, Google Drive API, Gmail, Cloudflare Workers, pytest

## AI acknowledgement

Written by Tavishi Yadav with AI assistance from Claude (Anthropic).
