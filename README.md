# MATH152Fall2026

Quarto source for the MATH 152-04 Calculus II course website:
<https://megmillet.github.io/MATH152Fall2026/>

## Edit

| What | File |
|---|---|
| Title, menu, footer | `_quarto.yml` |
| Home page and weekly schedule | `index.qmd` |
| Syllabus | `syllabus.qmd` |
| Homework, labs, tests | `assignments.qmd` |
| Tutoring and student support | `resources.qmd` |
| Files to link to (PDFs and so on) | `files/` |

Search the `.qmd` files for `Placeholder` to find what still needs filling in.
Run `quarto preview` to see changes as you save.

## Publish

Pushes to `main` build and deploy through `.github/workflows/publish.yml`.
One-time setup: **Settings → Pages → Source → GitHub Actions**.

This repository is public, including its history. Keep the WebAssign class key,
grades, student information, and unreleased tests or solutions on Canvas.

## Reuse for another semester

Copy the files into a new repository, such as `MATH152Spring2027`. Update the
title, `site-url`, and description in `_quarto.yml`, then the dates in
`index.qmd`, `syllabus.qmd`, and `assignments.qmd`.
