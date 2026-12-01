# Exam journey section — design

## Intent

Bring back `exam_practices/` as a record of each certification journey: what the exam
measures, how practice went, and the final result. It is a keepsake and a story, not a
question bank. The section was removed on 2026-11-03 because copying practice questions
risked copyright; this design keeps that risk out.

## Goals

- One overview page per certification that explains what the exam assesses and how it is
  broken down, before any personal history.
- The practice journey: timeline, scores per attempt and per domain, recurring weak topics
  with lessons, the real exam result, and takeaways.
- The section is back in the README and the website navigation.

## Non-goals and anti-goals

- No practice-question text, options, or explanations, not even paraphrased.
- No candidate ID, registration number, or other personal identifiers.
- No scripts or generated data (approach B was rejected).

## Approaches

| | Approach | Trade-off |
|---|---|---|
| **A (chosen)** | Hand-written Markdown page per exam, tables plus one pre-rendered SVG chart | Reads as a story, matches the existing mind-map and lab pages; the next exam's tables are filled by hand |
| B | YAML data plus a script that generates the tables and chart | Easier to add an exam, but adds a script, Makefile, and CI for a few pages |
| C | Like A, with Mermaid `xychart` charts | No image file, but `xychart` is beta and needs extra MkDocs setup |

The user picked A and asked that each page open with an overview of the certification.

## Structure

```text
exam_practices/
├── README.md            # index: one row per exam (status, date, score, link)
└── DVA-C02/
    ├── README.md        # overview + journey
    └── images/
        └── practice-scores.svg
```

The empty `exam_practices/CLF-C02/` folder is removed, because it holds nothing.

### `DVA-C02/README.md` sections

1. **Certification overview**
   - What the exam validates and who it is for.
   - Format: question count (scored and unscored), time, question types, the 100–1000
     scale, pass mark 720, cost, validity.
   - Domain breakdown table: weight, task statements, key services per domain.
   - Facts are taken from the official DVA-C02 exam guide and rewritten in our own words.
2. **Journey timeline**: study period, practice attempts 2026-11-22 → 25, exam 2026-11-26.
3. **Practice scores**
   - Table: attempt, date, overall %, and the % for each of the 4 domains.
   - One chart: overall % per attempt against the 72% (≈ 720) line.
4. **Recurring weak topics**: grouped by domain; each topic gets a one-line lesson in our
   own words, with no question text.
5. **Real exam result**: 856/1000 (pass 720) and the "Meets Competencies" result in all
   four domains.
6. **Takeaways**: what worked in preparation.

## Calls left to the builder

- English, to match the rest of the site.
- The repo's house style and badges, following `templates/`.
- Chart styling, following the dataviz rules.
- This spec lives in `docs/`, which the site excludes (`/docs/` is added to `exclude_docs`).
