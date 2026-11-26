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
