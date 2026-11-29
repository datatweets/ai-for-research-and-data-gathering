
# Module 3 (Advanced): atomic claims and citation forensics

**Runs alongside:** Core Exercise 3 (9 min, pairs) · **Uses:** S3, S4, S5, R3 ledger · **Output:** atomic-claim table + citation forensics verdict + ledger rows

## The technique

Core participants give each claim one verdict. But most real claims are **bundles**. One sentence can contain a measure, a scope, a period, a direction and a size, and **each part can be true or false independently**. A claim can be 80% right and still mislead.

1. **Atomic decomposition.** Split each claim into its smallest checkable parts, verify each part, then recombine them into an overall verdict and a **safer wording**.
2. **Citation forensics.** When a source cites a report ("MIDA EV Outlook 2026, p.14"), test in order: does the **publisher** exist and publish this kind of report? Does the **document** exist? Does the **page / passage** exist? Does it say **this exact thing**? Each "no" is a stronger signal of fabrication.
3. **Plausibility check.** Before searching, ask whether the number is even **possible**, given figures you have already verified. This takes 30 seconds and often settles the claim.

## The challenge (9 min, pairs: one decomposes, one verifies)

**Step 1: Decompose (3 min).**

```text
RA-06  ATOMIC CLAIM DECOMPOSER                                  (Any chat AI)
Break each claim below into atomic claims: the smallest statements that can
each be checked independently (measure, definition, population/scope,
period, direction, magnitude, source attribution).
Return a table: Claim ID | Atomic claim | What would verify it | Best source
type | Can it be checked from public data? (Y/N)
Claims:
C1 (S5) "battery-electric sales more than doubling in 2025 to over 30,000"
C2 (S5) "The government targets 10,000 public charging points by 2025,
        which has been achieved ahead of schedule"
C3 (S3) "The public charger network will triple to 20,000 points by end-2026"
C4 (S3) "Malaysia will have 1 million EVs on the road by 2027"
C5 (S4) "EV charging sessions in the app have doubled this year"
Do NOT verify yet.
```

**Step 2: Verify each atom (4 min).** Use your ledger facts from Module 2 and the source pack. Example for C1:

| Atom | Verdict | Evidence |
|---|---|---|
| Measure is BEV (not all EV) | ✔ | MAA reports BEV sales |
| It is *sales* (not registrations) | ✔ | MAA = sales; JPJ = registrations (44,813 EVs) |
| Period = 2025 | ✔ | MAA full-year 2025 |
| More than doubled | ✔ | +109% |
| Over 30,000 | ✔ | 30,848 |
| **Overall** | **Verified**, but the source of record is MAA (A), not S5 (X) | |

Then a **plausibility check** for C3 and C4:

```text
RA-07  PLAUSIBILITY CHECK                                       (Any chat AI)
Verified facts: [paste your ledger rows: charge points 7,341 at 30 Sep 2026;
5,624 at end-2025; BEV sales 30,848 in 2025; EV registrations 44,813 in 2025
and 58,129 Jan-Oct 2026].
For each claim: [C3, C4]
1. What growth rate or volume would make it true? Show the arithmetic.
2. Compare with the verified run-rate. Is it plausible, implausible or
   impossible on the stated timeline?
3. Who benefits if the claim is believed?
```

**Step 3: Citation forensics on S5 (2 min).**

```text
RA-08  CITATION FORENSICS                     (Perplexity / Gemini / any AI with
                                                web access + your own Google search)
Claim: "According to the MIDA EV Outlook 2026 report (p.14), 42% of EV
drivers abandon a charging app after a single failed session."
Test in order and STOP at the first failure:
1. Publisher: does MIDA exist, and does it publish market outlook reports?
2. Document: can you find a document with this exact title? Give the URL.
3. Location: if found, does p.14 exist, and what does it say?
4. Statement: quote the passage that contains "42%".
If any step fails, say "NOT FOUND at step n". Do not substitute a similar
report or statistic.
```

Then search Google yourself for the exact phrase in quotes (`"42%" "abandon" "charging app"`), and for the report title in quotes.

## Success criteria

- [ ] All 5 claims are decomposed, and at least one shows a **mixed** result (some atoms true, some false). C2 does: the target existed (true), but it was achieved (false).
- [ ] Plausibility arithmetic is shown for C3 and C4.
- [ ] The S5 citation is tested step by step, and your verdict says *where* it failed.
- [ ] Each claim has a ledger row with a grade, a status and a **safer wording**.

## Stretch

- **Reverse the burden.** Ask a second model to *defend* the S5 citation ("find any evidence this report exists"). If it produces a URL, open it. Fabricated citations often come with fabricated URLs.
- **C5 in detail.** S4 says sessions "doubled this year" using January 22k → September 50k. Decompose it: what period is being compared, is it month-on-month or year-on-year, and what does S1 give as the like-for-like figure? (Jan–Oct 2026 vs Jan–Oct 2025: **3.1×**.)

## Traps seen in testing

- **Unverifiable is not the same as false.** Gemini Notebook marked "30,000+ BEV sales in 2025" as *unverified*, because no source in the notebook supported it. The claim is **true** (30,848, MAA). Check outside your sources before you dismiss anything.
- When a citation can't be found, AI tools often **substitute a similar real report** and present it as the source. Your prompt must forbid this, and you must check the title matches *exactly*.
- **"Triple to 20,000"** is internally inconsistent with the verified base: tripling 7,341 gives about 22,000, and tripling 5,624 gives about 16,900. Vendor claims often mix bases.
