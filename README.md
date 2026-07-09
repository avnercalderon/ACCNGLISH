# ACCNGLISH — Aviation English Vocabulary Trainer | ACC North

A **fully static** app for building the aviation English vocabulary of the unit's controllers. No server, no database, nothing that can go to sleep — just two files served from a CDN.

## What's inside
- **Smart distractor selection:** near-synonyms (like landing gear / undercarriage) never appear together as options in the same question, and in Fill the Gap, words that fit the same sentence (like flaps / slats) are blocked from competing. Hard questions — with exactly one correct answer.
- **4 practice modes:** Flashcards (missed words come back), two-way multiple-choice Quiz, Fill the Gap, and a timed Match-Up.
- **Dictionary** — browse and search the full word bank.
- **Filters** by category (8 categories) and level (Core / Extended / Advanced).
- **Admin panel** (gear icon): add / edit / delete, bulk import pasted from Excel, TSV/JSON export.
- **347-word bank** in `words.json`, plus an embedded copy inside `index.html` as a fallback.

## Repository layout
```
index.html
words.json
```

## Deployment (3 minutes, zero configuration)
1. Create a GitHub repository (e.g. `accnglish`) and upload both files.
2. Vercel → New Project → Import the repo → Deploy. **No environment variables. No integrations.**
3. That's it. The link works for everyone, forever. (Works equally well on GitHub Pages.)

## Updating words — the new workflow
1. Open the site → gear icon → edit, add, or bulk-paste from Excel.
2. Click **Download words.json** — an updated file is downloaded.
3. On GitHub: open `words.json` in the repo → edit/replace → paste or upload the new file → Commit.
4. Vercel detects the change and updates the site automatically within a minute — for all controllers.

**Security:** there is no password because none is needed — anyone can play with the editor locally in their own browser, but nothing goes live without write access to the GitHub repository. Your GitHub account is the real permission layer.

## Bulk import from Excel
Columns in this order: `term | pos | definition | example | category | level`. Category accepts a code (`WX, ACFT, EMRG, GND, MOV, NAV, COM, GEN`) or a full name; level is 1–3.

**Important:** the example sentence must contain the exact term — that's what feeds Fill the Gap. Words that don't comply are flagged ⚠ in the admin table (they still work in the other games).

## Notes
- "Tricky words" and the Match-Up best time are stored locally on each controller's device (localStorage).
- Fully mobile-optimized — can be embedded in Google Sites or shared as a direct link.
- When adding new near-synonym words, the safety groups in the code should be updated too — ask Claude and it will handle both together with the new words.
