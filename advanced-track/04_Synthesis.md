
# Module 4 (Advanced): trap hunt, structured matrix, weighted evidence

**Runs alongside:** Core Exercise 4 (15 min, breakouts) · **Uses:** S1–S6, your ledger · **Output:** trap list + contradiction matrix + 3 weighted findings

## The technique

Core participants find 3 findings supported by at least two sources. Advanced participants treat synthesis as a **data problem**:

1. **Trap hunt with no hints.** Every source in the pack has at least one weakness: a period mismatch, a biased sample, a vendor incentive, a second-hand number, a fabricated citation, a snapshot in time. The Core workbook points to some of them. **You get no hints.** Find them yourself, and only then use AI as a second pair of eyes.
2. **Structured extraction.** Instead of asking for a summary, make the model fill a **fixed schema** for every source: the same fields, every time. Gaps and conflicts become visible, and you can't be swayed by whichever source sounds most confident.
3. **Weighted evidence.** "Supported by two sources" isn't enough if both are grade C. Score each finding by the **grade** of its support, and require at least one A or B source for any finding that drives the recommendation.

## The challenge (15 min, breakout groups of 2–3)

**Step 1: Human-first trap hunt (5 min). No AI.** Read S1–S6 yourselves. For each source, write the **single biggest reason to distrust it** and the **single most useful fact in it**. Divide the sources between you, then swap.

| Source | Most useful fact | Biggest weakness | Grade |
|---|---|---|---|
| S1 | | | |
| S2 | | | |
| S3 | | | |
| S4 | | | |
| S5 | | | |
| S6 | | | |

**Step 2: AI as second pair of eyes (3 min).** Load S1–S6 into Gemini Notebook (or attach them in Gemini). Then:

```text
RA-09  STRUCTURED EXTRACTION + TRAP HUNT                (Gemini Notebook / Gemini)
For EACH source, fill this schema exactly, with citations:
source_id | document type | author & interest | date of data | date of
publication | population or scope covered | method (and sample size) |
key quantitative claims (value + period + definition) | weaknesses
(selection bias, period mismatch, second-hand, self-reported, untraceable,
snapshot, taxonomy change) | grade (A/B/C/X) with one-line reason
Then list every weakness you found that a busy reader would most likely
MISS. Do not summarise the sources.
```

Compare with your Step 1 table. **Who found more: you or the AI?** Note anything the AI missed. That's your personal checklist for the future.

**Step 3: Contradiction matrix (4 min).**

```text
RA-10  CONTRADICTION MATRIX                             (Gemini Notebook / Gemini)
Using the schema above, build a matrix:
Topic | S1 | S2 | S3 | S4 | S5 | S6 | Public ledger fact | Agreement
(agree / partly / conflict) | Most likely reason for any conflict
Topics: growth of in-app charging; size of the charger network; main
driver pain point; competitor feature gaps; driver loyalty to one network.
For each conflict, name the single check that would resolve it.
```

**Step 4: Weighted findings (3 min).** Score each candidate finding: **A = 3, B = 2, C = 1, X = 0**, summed over *independent* sources. Two items from the same author count as one.

| Finding | Supporting sources (grade) | Score | ≥ 1 A/B source? | Keep? |
|---|---|---|---|---|
| e.g. Wrong availability info is the top pain point | | | | |

Keep a finding only if its score is **≥ 4** *and* it has at least one A or B source. Otherwise mark it "signal only".

## Success criteria

- [ ] Your human-first table names a real weakness for **all six** sources before you use the AI.
- [ ] You can list at least one weakness the AI missed, or one the AI caught that you missed.
- [ ] The contradiction matrix covers the five topics and explains every conflict.
- [ ] Three findings are kept, each with a score of 4 or more and at least one A/B source. Anything weaker is marked "signal only".

## Stretch

- **Population check.** For every finding, write *who it is true for*. Example: S2 surveyed existing Setel EV users who had charged in the past 90 days. It did not survey "Malaysian EV drivers". Rewrite each finding so its population is accurate.
- **Grounded vs true.** Ask the notebook: *"Which statements in your previous answer rest only on S3, S4 or S5?"* Then decide which of them you would remove.
- **Visual synthesis.** Generate a Notebook mind map or infographic, and check it against your matrix. Does it drop or distort a key number?

## Traps seen in testing

- **Grounded is not the same as true.** Gemini Notebook took S4's "10,000 chargers" as its baseline, because it was "in the sources". Grounded tools repeat your sources' errors faithfully.
- Notebook **over-generalised** the survey to "most motorists", and its **infographic dropped the survey's biggest number** (61%). Visual outputs need the same verification as text.
- Two sources that **quote the same origin** (for example, a newsletter quoting a news article) are not independent. Count them once.
