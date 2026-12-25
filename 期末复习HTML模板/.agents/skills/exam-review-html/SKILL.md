---
name: exam-review-html
description: Create or adapt a lightweight, reusable single-file HTML exam review site with course notes, quality questions, scoring rubrics, answer history, and optional AI tutoring.
---

# Exam Review HTML

## Workflow

- Inspect the supplied syllabus, teacher's key-points document, textbook edition, and existing HTML before editing.
- Keep the deliverable self-contained in one HTML file unless the user requests another architecture.
- Separate course content into chapters, concise notes, expanded explanations, questions, exams, and a compact AI knowledge base.
- For every subjective question, provide a scoring rubric, reference answer, and explanation. Send the prompt, rubric, reference answer, and student's answer together to AI feedback.
- Preserve answer history locally so learners can review prior attempts.
- Generate questions from named learning objectives. Use plausible distractors based on real misconceptions, and avoid padding counts with duplicates.
- For embedded code or hardware procedures, verify against the supplied source and identify model-specific assumptions.
- Keep local progress, notes, and settings in namespaced localStorage keys. Handle absent or malformed saved data safely.
- Make desktop layout stable first, then add responsive rules that stack panels and keep controls touch-friendly on mobile.
- Make all core study features work offline. Treat AI as optional and explain browser API-key storage plainly.
- Never include private course files, credentials, or personal answer history in a public template repository.

## Quality review

- Check chapter navigation, question scoring, explanations, subjective rubric transmission, saved answer history, and mobile overflow.
- Confirm the file opens directly in a browser without a build step.
- Summarize source coverage and unresolved source/version ambiguity.
