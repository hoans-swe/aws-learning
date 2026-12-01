# Exam Journey Section Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Bring back `exam_practices/` as a per-certification journey page, starting with
DVA-C02: a certification overview, then the practice history and the real result.

**Architecture:** Hand-written Markdown pages inside the MkDocs site, whose docs root is the
repo root. There is one static SVG chart, generated once by a throwaway script in the
scratchpad and committed as an image only. Nothing new runs in CI.

**Tech Stack:** Markdown, MkDocs Material (`mkdocs.yml` nav), SVG, `make lint`, `make site`.

**Spec:** `docs/superpowers/specs/2026-12-02-exam-journey-design.md`

## Global Constraints

- No practice-question text, options or explanations, not even paraphrased.
- No candidate ID, registration number or other personal identifiers.
- English, in the house style of `templates/README.md`: one H1, a breadcrumb, plain
  headings, and a Contents TOC when there are 4+ sections.
- Exam facts come from the official DVA-C02 exam guide, rewritten in our own words.
- No commit trailers (Co-Authored-By or Generated-with). Commit per piece and open the PR
  only when the user says the day is done.

## Review Focus

- The SVG renders on a dark theme (GitHub dark, site slate). Give it its own light
  background so the axes stay readable; check this in Task 2.
- Relative links from `exam_practices/DVA-C02/README.md` to `../README.md` and
  `images/…` must resolve on both GitHub and the site. `make site` with strict links
  covers it in Task 4.
- The domain-percentage table must add up to the raw counts below. Recompute it in
  Task 2, not by hand.
- `docs/` must not be published. Task 4 checks that `_site/docs` is absent.

## Practice data (source of truth)

| Attempt | Date | Dev | Sec | Dep | Trou | Total |
|---|---|---|---|---|---|---|
| 1 | 2026-11-22 | 13/21 | 10/18 | 3/10 | 10/16 | 36/65 |
| 2 | 2026-11-23 | 14/20 | 10/16 | 14/17 | 9/12 | 47/65 |
| 3 | 2026-11-24 | 17/24 | 7/9 | 5/9 | 17/23 | 46/65 |
| 4 | 2026-11-25 | 18/26 | 11/15 | 5/8 | 15/16 | 49/65 |
| 5 | 2026-11-25 | 15/21 | 11/17 | 9/13 | 11/14 | 46/65 |
| 6 | 2026-11-25 | 20/25 | 10/14 | 7/8 | 14/18 | 51/65 |
| Exam | 2026-11-26 | Meets | Meets | Meets | Meets | 856/1000 |

---

### Task 1: Branch and spec

**Files:** the spec and plan under `docs/superpowers/`, and `mkdocs.yml` (`exclude_docs`).

- [ ] **Step 1:** Run `git checkout -b exam-journey` from an up-to-date `main`.
- [ ] **Step 2:** Add `/docs/` to `exclude_docs` in `mkdocs.yml`.
- [ ] **Step 3:** Commit with the message "Add the design and plan for the exam journey section".

### Task 2: Practice score chart

**Files:** create `exam_practices/DVA-C02/images/practice-scores.svg`. The generator lives
only in the scratchpad.

- [ ] **Step 1:** The script prints overall and per-domain % for each attempt from the
  table above. Expected overall: 55, 72, 71, 75, 71, 78.
- [ ] **Step 2:** Draw the SVG:
  - one line for the overall % across attempts 1–6, with a 2px stroke and 8px markers;
  - each point labeled with its value;
  - a dashed reference line at 72% labeled "≈ pass (720)";
  - a y-axis from 40 to 100;
  - an opaque white background and the title "DVA-C02 practice scores".
- [ ] **Step 3:** Render it in the browser pane on both light and dark pages and check for
  label collisions.

### Task 3: Journey pages

**Files:**

- Create `exam_practices/README.md`: an index table with columns exam, status, date,
  score and link.
- Create `exam_practices/DVA-C02/README.md` with the 6 spec sections:
  1. Certification overview: domains with weight, task statements and key services;
     format; scoring.
  2. Timeline.
  3. Practice scores: the table and the chart.
  4. Recurring weak topics: by domain, one-line lessons.
  5. Real exam result.
  6. Takeaways.
- Delete the empty `exam_practices/CLF-C02/`.

- [ ] **Step 1:** Fetch the official exam guide and note the format and the task
  statements per domain.
- [ ] **Step 2:** Write both pages. Recurring topics come from the dashboard's topic list,
  for example IAM cross-account, Beanstalk environments, CodeCommit Git credentials,
  CodeDeploy rollback, SSE-C over HTTPS, Kinesis KCL/KPL, ElastiCache strategies, Cognito
  pools and triggers, and CloudFormation syntax.
- [ ] **Step 3:** Run `make markdown`. Expected: it passes.

### Task 4: Wire into README and site, verify, commit

**Files:**

- `README.md`: add a section row and a structure-tree line.
- `mkdocs.yml`: add a nav entry "Exam Practice" with the index and DVA-C02 pages.

- [ ] **Step 1:** Make the edits.
- [ ] **Step 2:** Run `make lint && make site`. Expected: both pass,
  `_site/exam_practices/DVA-C02/index.html` exists, and `_site/docs` does not.
- [ ] **Step 3:** Commit in pieces: chart, pages, and README/nav.
