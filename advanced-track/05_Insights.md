
# Module 5 (Advanced): Fermi sizing, the flip test, a hostile review

**Runs alongside:** Core Exercise 5 (9 min; do Steps 1 and 3, the flip test is stretch) · **Uses:** your weighted findings, ledger, S1–S6 · **Output:** sized options + flip-test table + calibrated recommendation

## The technique

Core participants compare options, recommend one and state confidence as High/Medium/Low. Advanced participants make the reasoning **quantitative and attackable**:

1. **Fermi sizing.** A rough order-of-magnitude estimate with **every assumption written down**. The goal isn't precision. The goal is to see whether an option matters at all, and which assumption the answer depends on.
2. **The flip test.** For each option you are *not* recommending, ask: **"What would have to be true for this to be the best option?"** Then check whether those conditions hold. This is the most honest way to reject an option, and the fastest way to discover you were wrong.
3. **Calibrated confidence.** "Medium" means different things to different people. Say instead: *"I'd put roughly 70% on this being the right priority. The main thing that would lower that is…"*
4. **Hostile review.** Give your recommendation to a new Gemini Temporary chat (no memory of your work) playing the person **most motivated to reject it**.

## The challenge (12 min)

**Step 1: Fermi sizing (4 min).** Code-capable tool preferred (Gemini can run Python; or Google Sheets):

```text
RA-11  FERMI SIZING WITH AN ASSUMPTIONS TABLE        (Any AI; code-capable preferred)
Using ONLY these facts [paste ledger rows: S1 366,000 sessions Jan-Oct 2026,
failed starts 6.8%, complaint shares; S2 shares with sample caveats;
charge points 7,341 at 30 Sep 2026, 5,624 at end-2025, target 30,000 by
2030], estimate for each option [A availability accuracy, B price-before-
plug + start reliability, C reservations, D VoltWay exclusivity]:
1. How many sessions or users per year it could plausibly affect in 2027.
2. The assumptions behind each estimate, in a table:
   Assumption | Value used | Basis (ledger ID or "judgement") | Low | High
3. Low / central / high estimates. Show the arithmetic (or code).
Label every judgement call. Do not present estimates as facts.
```

Sanity anchors: about **24,900 failed starts** in Jan–Oct 2026 (6.8% × 366,000). The charger network has grown about **44 per week** since end-2025, against about **102 per week** needed to reach 30,000 by 2030.

**Step 2: Flip test (4 min).**

```text
RA-12  FLIP TEST                                                     (Gemini)
My recommendation: [paste]. Options I am rejecting or deferring: [list].
For EACH rejected option:
1. What would have to be true for it to be the best option? List 2-4
   specific, checkable conditions.
2. For each condition: what does my evidence say (ledger ID)? Holds /
   Does not hold / Unknown.
3. Verdict: rejected on evidence / rejected on judgement / should NOT be
   rejected yet.
Then: which single unknown, if resolved, is most likely to flip my
recommendation?
```

Example: for VoltWay exclusivity to be best, drivers would need to be loyal to one network (S2: **74% use 2+ apps**, so this does **not hold**), and VoltWay's market claims would need to be credible (C3/C4 from Module 3 **failed**).

**Step 3: Hostile review + calibration (4 min).** In a **new** Gemini Temporary chat:

```text
RA-13  HOSTILE REVIEW                         (new Gemini Temporary chat)
You are the executive who championed the VoltWay partnership and wants it
approved. You are smart and fair, but motivated. Here is an analyst's
recommendation and evidence: [paste recommendation + ledger + flip test].
1. Attack the 3 weakest points in the reasoning (not the formatting).
2. For each: is your attack backed by evidence in the ledger, or is it an
   opinion?
3. Say what evidence would change YOUR mind.
```

Then finish with a calibrated statement:

> **Recommendation:** [verb first] … **Confidence:** about [__]% that this is the right 2027 priority. **It would drop below 50% if:** [the flip-test unknown] … **Cheapest test:** [what, who, by when].

## Success criteria

- [ ] Every option is sized with low, central and high estimates, and every assumption is labelled with its basis.
- [ ] Every rejected option has a flip test with a verdict, and at least one rejection is honestly "on judgement".
- [ ] The hostile review produced at least one point you **changed** your brief to address.
- [ ] Confidence is stated as an approximate probability, with the condition that would lower it.

## Stretch

- **Sensitivity.** Ask: *"Which single assumption, moved from low to high, changes the ranking of options?"* Put that assumption into your "what we don't know" section.
- **Pre-mortem with numbers.** "It's December 2027 and the availability-accuracy project failed. Give the 3 most likely reasons, each with a metric we could monitor monthly as an early warning."

## Traps seen in testing

- AI Fermi estimates **quietly invent inputs** (an average session value, a churn rate). Each must be labelled "judgement" in the assumptions table, or removed.
- Models default to "**Medium confidence**" for everything. Ask what evidence would move it to High, and whether that evidence exists.
- The survey (S2) is an **opt-in sample of existing users** (n = 612, about 4% response, with an incentive). Use its percentages as **directional**, not as market shares.
