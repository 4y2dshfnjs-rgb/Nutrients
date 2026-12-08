# Nutrient Ledger

A Cronometer-style tracker for ~50 nutrients (macros, fats, essential amino acids, 14 vitamins, 13 minerals).

- **Live page:** https://claude.ai/artifact/EnZaPZFruvrzH4efKppAfs (private to the owner)
- **Source:** `index.html`
- **Data:** stored in the artifact's database:
  - `config/profile`: sex, age, weight, height, activity, absorption level, gut conditions
  - `config/supplements`: `{ items: [{ id, name, dose, since, until?, active, nutrients }] }`, counted every day
  - `days/<YYYY-MM-DD>`: `{ date, items: [{ id, name, kind: food|drink|supplement, amount, meal, nutrients }], skippedSupplements: [ids] }`

Nutrient keys and units are defined in the `NUTRIENTS` table in `index.html`.

## Absorption model
Targets = DRI ÷ estimated relative absorption, where absorption = 1 − Σ(site dependency × site impairment)
over five gut regions (stomach, duodenum/jejunum, ileum, pancreas/bile, colon). Clinical guideline minimums
(NIH ODS B12, ASMBS 2019 bariatric) override when higher. These are planning estimates, not a diagnosis.

# Sleep Ledger

Companion page for sleep: `sleep.html`, live at https://claude.ai/artifact/PGwe4ebLSMRKKKmk6a4mEn (private).

- `nights/<wake date>`: `{ bed, wake, latency, waso, napMin, alcohol, caffeineLast, quality, stages?, notes }`
- `config/profile`: `{ needH, naturalWake, age }`
- `nutrition/<date>`: sleep-relevant nutrition summary synced from Nutrient Ledger by Claude

Model: Borbély two-process model (deep sleep from homeostatic pressure, τ≈4.2 h; REM gated by a circadian curve
peaking 2.5 h before natural wake), 14-night debt ledger with 60% repayment efficiency, and body-system strain scores
calibrated to published effect sizes. Nutrient Ledger reads `sleep/<date>` summaries that Claude syncs.

# Character Word Banks

Word-bank tool for writing characters' narration and dialogue: `wordbank.html`, live at
https://claude.ai/artifact/N2cFacUUAiHQcfnmJGAVx9 (private).

- Starts empty: add characters, your own themes and words. Words are stickers grouped by theme, with stars and notes.
- Suggestions come from Claude, then a local recommender ranks them by sound similarity (letter trigrams, endings,
  syllables, phrase length) to the words already chosen. Starred and kept words weigh more; turned-down words push away
  and are sent back to Claude to avoid.
- Passage check (folded): highlights bank words in pasted text.
- Data: `data/users/<id>/bank-<id>` per character in the artifact database (private to the viewer), mirrored in localStorage `wordbanks.v2`.
