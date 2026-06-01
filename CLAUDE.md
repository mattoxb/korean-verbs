# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project Overview

Self-contained single-file HTML/CSS/JS web app for practicing Korean present-tense verb
conjugations. Verbs are grouped into 8 ending categories (ㅗ/ㅏ verbs, ㄷ-irregular, ㅂ-irregular,
하다 verbs, etc.) and the user picks which categories to drill and how (vocab meanings,
conjugation, or final mixed quiz).

## Running

```bash
# Serve locally — single static file, no build step
python3 -m http.server
```

## File Format

Each set has one CSV: `infinitive,english,present,bad1,bad2,bad3`
- First three columns power the vocab and conjugation-learning drills.
- The three `bad*` columns are plausible wrong conjugations used as distractors in the
  multiple-choice final quiz.

`manifest.csv` indexes the sets: `id,title,filename` (title is what appears in the setup table).

## Workflow

1. **Setup screen** — table with one row per verb set and three checkboxes (vocab / endings /
   final). Ticking *endings* auto-ticks *final*. User also picks mastery count and final-quiz
   format (multiple choice, type, or both).
2. **Vocab quiz** — all vocab-selected sets pooled together, drilled both directions
   (infinitive ↔ English).
3. **Conjugation learning quiz** — one set at a time in manifest order; user types the
   present-tense form for each infinitive, must master before moving to the next set.
4. **Final quiz** — all final-selected verbs pooled. Multiple-choice version shows 4 options
   (1 correct + 3 distractors from CSV); typed version requires typing the conjugation.

Answer matching: lowercased, slash-delimited alternatives accepted (e.g. `to call/to sing`).

## Deployment

Target: `/srv/www/verbs` on `momo.beckman-park.net`. Run `./deploy.sh` (rsync).
