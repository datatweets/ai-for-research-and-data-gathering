
# Module 1 (Advanced): hypothesis tree, kill criteria, value of information

**Runs alongside:** Core Exercise 1 (9 min) · **Uses:** R1 research brief · **Output:** hypothesis tree + kill criteria + ranked evidence plan

## The technique

The Core track turns a vague request into one research question with sub-questions. That approach is **question-driven**: you collect evidence and see what emerges. Experienced analysts work **hypothesis-driven**:

1. **Hypothesis tree.** State your best early guesses at the answer, as statements that could be **wrong**. Example: "Inaccurate charger availability is the biggest cause of failed in-app charging." Each hypothesis is a branch with the evidence that would confirm or reject it.
2. **Kill criteria (pre-registration).** Before looking at the evidence, write down **what result would make you drop each hypothesis**. This protects you from confirmation bias: the tendency to read every piece of evidence as support for what you already believe. It matters even more with AI, which tends to agree with whatever framing you give it.
3. **Value of information.** You can't research everything in 3.5 hours, or in a 2-week project. Rank evidence gaps by **how much the answer could change the decision**, and research those first.

## The challenge (9 min)

**Step 1: Hypothesis tree (4 min).**

```text
RA-01  HYPOTHESIS TREE                                          (Any chat AI)
Decision: [which 2-3 EV-charging app improvements Setel should fund in 2027].
Owner: [Head of EV Charging]. Deadline: [2027 planning round].
Context: [paste the R1 brief — the request, the source list, the public
evidence to gather].

1. Write ONE focused research question (who, what, where, when).
2. Propose 4 competing hypotheses that answer it. Each must be a falsifiable
   statement and must point to a different investment (e.g. availability
   accuracy, pricing transparency, reservations, partner exclusivity).
3. For each hypothesis: evidence that would SUPPORT it, evidence that would
   REJECT it, and the best source (S1-S6 or a public source type).
4. Include at least one hypothesis that a vendor (S3) would want to be true,
   so it gets tested rather than assumed.
Do not answer the hypotheses yet.
```

**Step 2: Kill criteria (2 min).** For each hypothesis, write one line in your own words, *before* you see any evidence:

| Hypothesis | I will drop it if… |
|---|---|
| H1 Availability accuracy is the #1 pain point | …it's below 20% of EV complaints in S1 *and* not the top survey answer in S2 |
| H4 An exclusive partner network increases sessions | …most users use 2+ apps, *or* the partner's market claims fail verification |

**Step 3: Rank by value of information (3 min).**

```text
RA-02  VALUE-OF-INFORMATION RANKING                             (Any chat AI)
Here are my hypotheses and kill criteria: [paste].
For each open question, estimate:
- Decision impact: if the answer surprised me, would the recommendation
  change? (High / Medium / Low)
- Uncertainty now: how unsure am I? (High / Medium / Low)
- Cost to answer: minutes of research, and which source.
Rank the questions by (impact x uncertainty) / cost. Return the top 5 as my
research plan with time boxes that fit [90] minutes in total.
Flag any question that is interesting but would NOT change the decision.
```

## Success criteria

- [ ] There are 4 hypotheses, each falsifiable, each pointing to a different investment.
- [ ] Every hypothesis has a kill criterion **written before** you saw the evidence.
- [ ] Your plan ranks questions by decision impact, and drops at least one "interesting but irrelevant" question.
- [ ] The vendor's hypothesis (exclusivity) is on the tree, so it will be tested rather than assumed.

## Stretch

- **Disconfirming search.** For your favourite hypothesis, ask the AI: *"What is the strongest public evidence AGAINST this? Search for it specifically."*
- **Decision tree.** Turn the top 2 questions into a small decision tree: "If X is above [threshold] → fund A; otherwise → fund B."

## Traps seen in testing

- Ask an AI for hypotheses and it tends to give **topics** ("pricing", "reliability"), not falsifiable statements. Push back with: *"Rewrite each as a claim that could be proven wrong."*
- AI tends to propose **the hypotheses its sources favour**. If you attach S3 (the vendor pitch) first, exclusivity looks attractive. Scope **before** you load sources.
- The vague request says "EV is growing fast". Treat that as **a claim to verify**, not a premise.
