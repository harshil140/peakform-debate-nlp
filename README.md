# PeakForm Debates: NLP analysis of contestation in multi-agent debates

## The problem

What changes in the language of AI agents when they are not allowed to challenge a strategy? Two AI-simulated
debates about a **fictional** nutrition brand are compared: executives who may contest the strategy, and
functional leads (with a human-played Product Head) who may raise only operational concerns.

## Approach and architecture

One notebook, `peakform_nlp_pipeline.ipynb`:

```
labelled turns (xlsx) -> cleaning (spaCy, NLTK) -> VADER sentiment + rule-based stance tags
  -> BERTopic topics -> MiniLM turn-to-turn similarity -> hedge/certainty word density
  -> comparison with evaluator scores
```

Stance and hedging use hand-built phrase lists written after reading this corpus, so they will not transfer to
other text without rework.

## Setup

The transcript workbook is **not included**. Supply `peakform_debates_labeled.xlsx` with the sheets
`transcript_turns`, `phase2_board_eval`, `phase3_team_eval` and `mandate_text`.

```bash
python -m venv .venv
.venv\Scripts\activate          # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python -m spacy download en_core_web_sm
jupyter notebook peakform_nlp_pipeline.ipynb
```

## Results

n = 33 turns (18 with contestation allowed, 15 without). Treat these as exploratory.

| Measure | Contestation allowed | Contestation banned |
|---|---|---|
| Turns tagged resistant | 7 of 18 | 0 of 15 |
| Turns tagged conditional agreement | 6 | 11 |
| Mean words per turn | 78.9 | 89.0 |
| Hedge words per 100 (p = 0.33) | 1.41 | 2.39 |
| Certainty words per 100 | 0.50 | 1.03 |
| Turn-to-turn similarity (p = 0.74) | 0.401 | 0.392 |
| Mean evaluator score out of 10 (different criteria) | 6.40 overall success | 8.40 composite |

The hedging and similarity differences are not statistically distinguishable, and the two evaluator scores
measure different things.

## Licence

MIT, covering the code in this repository. See [LICENSE](LICENSE).
