# Lecture 1: Introduction to NLP

**Session format (3 h):** 1h30 lecture · 15 min break · 1h15 hands-on (TD1)

## Contents

| Path | What it is |
|---|---|
| `slides/lecture1.tex` | Beamer slides (build with `latexmk -pdf lecture1.tex`) |
| `slides/figures/` | Figures used by the slides (reused from last year's introduction) |
| `td/TD1-first-contact-with-text.ipynb` | Student notebook: exercises + homework 1 |
| `td/TD1-first-contact-with-text-SOLUTION.ipynb` | Version with solutions, shared with students from the first session |
| `td/data/les-trois-mousquetaires.txt` | Backup copy of the novel (Project Gutenberg #13951, public domain), in case the download fails |

## Lecture plan (≈ 90 min)

| Time | Section | Main interactive moments |
|---|---|---|
| 10' | Welcome: goals, session format, evaluation, course contents, resources | |
| 20' | What is NLP? Definitions, rules vs data, `wc` example, tokens | Warm-up question; "how many words?" sentence |
| 15' | Where does text come from? Sources, screenshots, OCR, big data, annotated corpora | "Find the 6 OCR problems" |
| 20' | Why is NLP hard? Ambiguity, variation, coreference, context, similarity | One "Your turn" per difficulty |
| 5' | A short history: from rules to data | |
| 20' | Applications: each with an input → output example | Obama question; write an ELIZA rule |

The slides use `\pause` on a few "Your turn" slides so that answers appear only after students have tried.

## TD1 (≈ 75 min in class, then homework)

A guided exploration of *Les Trois Mousquetaires*, mirroring the lecture:

1. Download the novel; see an encoding error; strip the Gutenberg header
2. A short introduction to regular expressions (building blocks + 3 small exercises), then tokenisation: `split()` vs. regex (students build their own, step by step) vs. spaCy, on one sentence and on the whole novel
3. Character counts: the `d'Artagnan` = 0 surprise (typographic apostrophe), "one person, many names", per-chapter plots (distant reading)
4. Concordance of *pièce(s)*: 21 occurrences, 7 senses in the novel, with hand annotation (10 lines in class)
5. Ready-made models: spaCy NER, Hugging Face sentiment (+ Milady vs. Constance mini-study ⭐)
6. Wrap-up questions, then **Homework 1**: the same analysis on a book of the student's choice (optional, not graded)

**Runs on Google Colab.** The first cell installs spaCy and its French model. The Hugging Face sentiment model (~700 MB) downloads on first use (a minute or two on Colab).

Project Gutenberg is sometimes down for maintenance. The notebook then tries two mirrors; if all of them fail, students upload `td/data/les-trois-mousquetaires.txt` into Colab's *Files* panel.

## Main changes from last year's introduction

- Merged the three "What is NLP" slides; added a worked tokenisation example and "Your turn" questions
- Expanded the "key difficulties" slide into one example slide per difficulty
- Updated big-data figures; corrected the history timeline and the question-answering example
- Moved the detailed information retrieval / PageRank slides to the IR lecture, and the data-warehouse slides to the data-acquisition lecture
- Removed HuffPost, patents, online discussion analysis and the Lexalytics demo
- Filled in reference books and online resources
- New hands-on notebook (TD1) and homework
