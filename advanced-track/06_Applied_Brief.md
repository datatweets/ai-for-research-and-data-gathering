
# Module 6 (Advanced): auditable, reproducible, self-scored brief

**Runs alongside:** Core Exercise 6 (15 min, in Google Docs) · **Uses:** R4 template, R3 ledger, your Module 5 output · **Output:** one-page brief + reproducibility appendix + rubric score

## The technique

A Core brief is clear and evidence-based. An Advanced brief is also **auditable**: a sceptical reader can check any sentence in under a minute.

1. **Ledger-linked claims.** Every factual sentence ends with a ledger ID (E1, E2 …). The **verb matches the evidence grade**: "shows" for A, "indicates" for B, "suggests" for C. A claim backed only by grade X does not appear.
2. **Three lengths.** The same conclusion at three lengths: **one line** (for a chat message), **30 seconds** (for a corridor conversation) and **one page** (the brief). If the one-liner doesn't match the page, your thinking isn't finished.
3. **Reproducibility appendix.** Tools used, dates, key prompts, sources excluded and why. Six months from now, someone else (or you) can repeat the work, or update it when new figures come out.
4. **Rubric self-score**, before anyone else scores it.

## The challenge (15 min)

**Step 1: Draft with grade-matched language (7 min).** Work in a Google Doc copy of R4 like the Core group. Paste RA-14 into the **✦ Gemini side panel** and replace the ledger rows with **@R3_Evidence_Ledger** (if @ cannot read the sheet, paste the rows). Then ask the panel: *“List every sentence and the verb it uses for each ledger ID. Flag any verb that is stronger than the grade allows.”*

```text
RA-14  LEDGER-LINKED BRIEF                                           (Gemini)
Draft a one-page insight brief for [Head of EV Charging] using ONLY these
ledger rows: [paste R3 rows with ID, claim, source, date, grade, status].
Structure: 1) Decision & question 2) Recommendation (verb first)
3) Three insights: sentence -> evidence (number + ledger ID) -> so-what
4) Confidence (approximate %) + what we don't know 5) Options considered
(with flip-test verdicts) 6) Next step/test with owner and date.
Rules:
- Every factual sentence ends with [E#].
- Verb strength matches grade: A = "shows"; B = "indicates";
  C = "suggests"; X = do not use.
- State the population for every survey or sample-based figure.
- Max 350 words. British English.
Then list any sentence you could not link to a ledger row.
```

**Step 2: Three lengths (2 min).**

```text
RA-15  THREE LENGTHS CONSISTENCY CHECK                               (Gemini)
From this brief, write: (a) a one-line message (max 25 words); (b) a
30-second spoken version (max 75 words). Then check: do (a), (b) and the
full brief make the SAME recommendation with the SAME confidence and the SAME
main reason? List any drift.
```

**Step 3: Reproducibility appendix (3 min).** Fill this in below the brief (it doesn't count towards the one page):

| Item | Entry |
|---|---|
| Research window | e.g. 14 Dec 2026, 14:10–17:20 |
| Tools used (and mode) | e.g. Gemini Temporary chat; Gemini Deep Research (plan edited); Gemini Notebook; =AI() in Google Sheets; Gemini side panel in Google Docs |
| Key prompts | RA-03, RA-09, RA-12 (paste or reference) |
| Public figures and their "as of" dates | E1 …, E2 … |
| Sources excluded and why | e.g. S5 "42%" (grade X, citation not found) |
| What to re-check before reuse | e.g. charge-point count (updated quarterly in Parliament answers) |

**Step 4: Self-score (3 min).** Score yourself honestly, then ask a **new** Gemini Temporary chat to score the brief with the same rubric (R-18 or RA-16).

```text
RA-16  RUBRIC SCORER                          (new Gemini Temporary chat)
Score this brief 0-2 on each criterion, quoting the text that justifies each
score: (1) recommendation is actionable and verb-first; (2) every factual
sentence has a ledger ID; (3) verb strength matches evidence grade;
(4) populations are stated, with no over-generalisation; (5) confidence is
calibrated and the flip condition is named; (6) options were rejected with
evidence; (7) next step has an owner, a date and a measurable outcome.
Total /14. Then give the ONE edit that would raise the score most.
```

## Success criteria

- [ ] Every factual sentence carries a ledger ID, and there are no grade-X claims.
- [ ] Verb strength matches grade throughout.
- [ ] The one-liner, the 30-second version and the page agree on recommendation, confidence and main reason.
- [ ] The reproducibility appendix is complete.
- [ ] Your self-score and the model's score are within 2 points of each other. If they aren't, find out why.

## Stretch

- **Brief for the sceptic.** Rewrite the opening paragraph for the VoltWay champion from Module 5. Same facts, but it leads with what they care about.
- **Refresh plan.** Write a 5-line plan for updating this brief when new official charger figures are published. Which ledger rows change, and which conclusions could change?
- **Build your Research Assistant** (R-19) with your rubric and grade-to-verb rules added to its instructions.

## Traps seen in testing

- Drafting tools **upgrade verbs** ("suggests" becomes "shows") during polishing. Re-check the verbs after every edit.
- **Excluded evidence reappears**. A model that has seen S5 in the conversation may slip "42% abandon" back in. Draft in a fresh chat that contains only the ledger.
- Self-scores are usually **1–3 points higher** than a strict reviewer's. That is normal. The gap tells you where you are blind.
