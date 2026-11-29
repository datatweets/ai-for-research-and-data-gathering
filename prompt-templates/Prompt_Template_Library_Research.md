
# Prompt Template Library: Research & Data Gathering

Reusable, fill-in-the-blank prompt templates for every stage of a research task: scoping, discovery, verification, synthesis, insight and the final brief. They are **not tied to the workshop case**. Use them for market research, competitor scans, policy questions, customer insight or any desk research.

- **Core** templates work for everyone. **Advanced** templates assume you're comfortable chaining prompts, using several tools on one question and grading evidence.
- Replace every `{{variable}}`. Delete any line that doesn't apply.
- A plain-text version for copy-paste is in `Prompt_Template_Library_Research.txt`.

## How the templates are built

| Part | Purpose | Example |
|---|---|---|
| **ROLE** | Who the AI should act as | "You are a sceptical research analyst." |
| **CONTEXT** | Decision, question, sources | "Decision: … Sources: S1–S6 attached." |
| **TASK** | Numbered steps | "1. … 2. … 3. …" |
| **CONSTRAINTS** | What it must not do | "Say NOT FOUND rather than guess." |
| **OUTPUT** | The exact format | "Table: Claim \| Source \| Date \| Grade" |
| **SELF-CHECK** | What it verifies before answering | "List claims resting on a single source." |

**Four rules for research prompts**

1. **Ask for dates.** Always ask for both the data's "as of" date and the publication date.
2. **Ask for the source, not just the answer.** Require organisation, document and link for every fact, and open the links yourself.
3. **Allow "NOT FOUND".** Models invent when they think a gap is unacceptable. Say explicitly that "NOT FOUND" is a good answer.
4. **Separate finding from judging.** Use one tool to find, and another tool (or a fresh chat) to check.

## Evidence grades used in these templates

| Grade | Meaning | Typical sources |
|---|---|---|
| **A** | Primary / official, current, method visible | Statistics offices, regulators, parliamentary records, filings, peer-reviewed |
| **B** | Credible secondary citing a primary | Reputable press quoting official data; industry bodies |
| **C** | Self-interested, unclear method, small or biased sample | Vendor material, opt-in surveys, newsletters |
| **X** | Untraceable, contradicted or fabricated | AI citations that can't be found; outdated targets presented as facts |

## Index

| Stage | Core | Advanced |
|---|---|---|
| A. Scope | RT-01, RT-02 | RT-03, RT-04 |
| B. Discover | RT-05, RT-06, RT-07, RT-09 | RT-08 |
| C. Verify | RT-10, RT-11, RT-15 | RT-12, RT-13, RT-14 |
| D. Synthesise | RT-16, RT-17, RT-20, RT-21 | RT-18, RT-19 |
| E. Insight | RT-22, RT-23, RT-27 | RT-24, RT-25, RT-26 |
| F. Communicate | RT-28 | RT-29, RT-30 |
| G. Reuse | | RT-31, RT-32 |
| Advanced patterns | | Y-1 to Y-6 |

---

## A. Scope

### RT-01 · Scope coach: vague request → research question
`Core` · **Best in:** any chat AI

```text
ROLE: You are a senior research analyst.
CONTEXT: My manager asked: "{{original request}}". The decision it supports:
{{decision, owner, deadline}}.
TASK:
1. Rewrite as ONE focused research question (who, what, where, when).
2. Break it into 4-6 sub-questions in logical order.
3. For each: evidence that would answer it, best source types, and what
   result would change the recommendation.
4. List what is OUT of scope.
CONSTRAINTS: Ask me up to 3 clarifying questions first if anything is
ambiguous.
```

### RT-02 · Evidence plan & quality bar
`Core` · **Best in:** any chat AI

```text
For this research question: {{paste}}
OUTPUT: Table: Sub-question | Evidence needed | Minimum grade (A/B/C) |
Where to look | Search terms | How I will verify | Time box (min).
Add a row for "disconfirming evidence": what would prove me wrong.
```

### RT-03 · Hypothesis tree + kill criteria
`Advanced` · **Best in:** any chat AI · **Use when:** you have a decision to support and limited time. Hypothesis-driven research is faster and less prone to bias.

```text
CONTEXT: Decision: {{decision}}. Question: {{question}}. Known sources:
{{list}}.
TASK:
1. Propose {{4}} competing hypotheses, each a FALSIFIABLE statement pointing
   to a different action.
2. For each: evidence that would SUPPORT it, evidence that would REJECT it,
   best source.
3. Include at least one hypothesis that an interested party
   ({{vendor/partner/sponsor}}) would want to be true.
4. Draft a kill criterion for each: "Drop if …".
CONSTRAINTS: Do not answer the hypotheses. Rewrite any topic as a claim.
```
**Tip:** edit the kill criteria yourself and save them **before** you collect evidence.

### RT-04 · Value-of-information ranking
`Advanced` · **Best in:** any chat AI · **Use when:** there are more questions than time.

```text
Hypotheses and open questions: {{paste}}.
For each question estimate: decision impact if the answer surprises me
(H/M/L); current uncertainty (H/M/L); cost to answer (minutes + source).
Rank by (impact x uncertainty) / cost. Return the top {{5}} as a plan that
fits {{N}} minutes. Flag questions that are interesting but would NOT change
the decision.
```

## B. Discover

### RT-05 · Primary-source hunter
`Core` · **Best in:** Perplexity (Search), Gemini, ChatGPT search

```text
What is the latest official figure for {{metric}} in {{market}}?
Give: the number; the "as of" date of the data; the publication date; who
reported it (organisation + document); a direct link.
Prefer government, regulator and primary sources; label media and vendor
sources. Then list other recent figures that differ and explain why
(date, definition, tracker, scope). Return a table.
```

### RT-06 · Search-string builder (bilingual)
`Core` · **Best in:** any chat AI, then run the strings in Google

```text
Rewrite my question into {{6}} Google search strings: {{3}} in English and
{{3}} in {{local language}}. Use site:, filetype:, exact-phrase quotes,
minus-terms and date terms. Prioritise {{official domains, e.g. .gov.xx,
parliament, statistics office, regulator}}.
Question: {{paste}}
```

### RT-07 · Deep Research brief
`Core` · **Best in:** Gemini Deep Research, ChatGPT deep research, Perplexity Deep Research

```text
Research question: {{question}}.
Scope: {{market first; comparators}}; period {{from-to}}.
Inclusion: prefer government data, regulators, peer-reviewed studies and
established industry bodies. Exclusion: {{marketing pages, forums, …}}.
Label vendor and media sources as such.
Output: executive summary (5 bullets); evidence table (claim, source, "as
of" date, publication date, evidence grade A/B/C); contradictions between
sources; evidence gaps.
```
**Tip:** open **Edit plan** before it runs and delete off-scope steps.

### RT-08 · Triangulation probe + diff
`Advanced` · **Best in:** paste the probe *identically* into 3 tools (e.g. Perplexity, Gemini Deep Research, Gemini Notebook web search), then run the diff in any model

```text
PROBE (identical in all tools):
{{factual question}}. Give: value; definition used; "as of" date;
publication date; organisation + document; link.

DIFF (afterwards, any chat AI):
Three tools answered the same question: {{paste table}}.
For each difference classify the most likely cause: "as of" date /
definition / scope / tracker / error. Name the single check that settles
it, and which answer belongs in my ledger and why.
```

### RT-09 · Suggested-source triage
`Core` · **Best in:** Gemini Notebook (after "Search the web for new sources"), or any tool that suggests sources

```text
Before I import these suggested sources, assess each: {{paste titles/URLs}}.
Table: Source | Publisher & interest | Date of data | Primary or secondary |
Likely grade (A/B/C/X) | Import? (Y/N) and why.
Flag any duplicates that quote the same original.
```

## C. Verify

### RT-10 · Claim check (SIFT in a prompt)
`Core` · **Best in:** Perplexity, Gemini, ChatGPT search

```text
Fact-check: "{{claim}}".
Stop: what exactly is claimed (number, period, definition)?
Investigate the source: who published it, and what is their interest?
Find better coverage: what do 2-3 independent, authoritative sources say?
Trace: find the original data and its "as of" date.
Verdict: Verified / Partly true / Misleading / False / Unverifiable, with
links.
```

### RT-11 · Citation tracer
`Core` · **Best in:** any AI with web access, plus your own search

```text
This claim cites a source: "{{claim + citation}}".
1. Does the source exist? Exact title, publisher, date, URL.
2. Quote the passage that supports the claim, with page/section.
3. If you cannot find it, say "NOT FOUND". Do not guess or substitute.
4. Suggest the most authoritative alternative source for the same fact.
```

### RT-12 · Atomic claim decomposer
`Advanced` · **Best in:** any chat AI · **Use when:** a claim bundles several facts in one sentence.

```text
Break each claim into atomic claims: the smallest independently checkable
statements (measure, definition, population/scope, period, direction,
magnitude, attribution).
OUTPUT: Table: Claim ID | Atomic claim | What would verify it | Best source
type | Publicly checkable? (Y/N)
Do NOT verify yet.
Claims: {{C1 …, C2 …}}
```
**Then:** verify each atom, recombine, and write a **safer wording** that keeps only the true parts.

### RT-13 · Citation forensics
`Advanced` · **Best in:** any AI with web access, plus Google with exact-phrase search · **Use when:** a citation looks authoritative but you can't find it quickly.

```text
Claim: "{{claim with citation}}".
Test in order; STOP at the first failure:
1. Publisher exists and publishes this kind of document?
2. Document with this EXACT title exists? URL.
3. The cited location (page/section) exists? What does it say?
4. The exact statistic appears there? Quote it.
If any step fails, say "NOT FOUND at step n". Do not substitute a similar
document or statistic.
```

### RT-14 · Plausibility check
`Advanced` · **Best in:** any chat AI (code-capable is better) · **Use when:** before you spend time searching for a surprising number.

```text
Verified facts: {{paste ledger rows}}.
For each claim {{…}}:
1. What growth rate or volume would make it true? Show the arithmetic.
2. Compare with the verified run-rate: plausible / implausible / impossible
   on the stated timeline?
3. Who benefits if the claim is believed?
```

### RT-15 · Why numbers differ (definition reconciler)
`Core` · **Best in:** any AI with the sources

```text
Sources disagree on {{metric}}: {{value A, source A}} vs {{value B,
source B}}.
List every possible reason: "as of" date vs publication date; definition
(e.g. sales vs registrations, installed vs operational); scope (national vs
regional; subtype vs total); tracker/method; sample; rounding; error.
Say which reason is most likely given the documents, and the single check
that would settle it.
```

## D. Synthesise

### RT-16 · Claims audit across sources
`Core` · **Best in:** Gemini Notebook, Claude with sources

```text
Act as a sceptical research analyst. Build a table of every numerical claim
in these sources: Claim | Source | Period/date | Type of evidence (internal
data, survey, vendor, newsletter, AI output) | Conflicts with.
Then list (1) contradictions and the likely reason, and (2) claims that
cannot be verified from the sources themselves. Cite every row.
```

### RT-17 · Comparison matrix
`Core` · **Best in:** Gemini Notebook, Claude

```text
Compare sources {{IDs}} on: {{dimensions}}.
Matrix: Dimension | what each source says (cited) | agreement (agree /
partly / conflict) | strongest source | gap.
Finish with the 3 findings supported by at least two INDEPENDENT sources.
```

### RT-18 · Structured extraction schema
`Advanced` · **Best in:** Gemini Notebook, Claude Project · **Use when:** you have 4 or more sources and want a consistent comparison instead of a summary.

```text
For EACH source fill this schema exactly, with citations:
source_id | type | author & interest | date of data | date of publication |
population/scope | method + sample size | key quantitative claims (value +
period + definition) | weaknesses (selection bias, period mismatch,
second-hand, self-reported, untraceable, snapshot, definition change) |
grade (A/B/C/X) + reason
Then list the weaknesses a busy reader would most likely MISS.
Do not summarise the sources.
```
**Tip:** do your own quick read first. Compare what *you* caught with what the AI caught.

### RT-19 · Weighted evidence scoring
`Advanced` · **Best in:** any chat AI or a spreadsheet

```text
Candidate findings: {{list}}. Ledger: {{paste rows with grades}}.
For each finding: supporting sources (count sources that quote the same
origin ONCE); score A=3, B=2, C=1, X=0; total; has >= 1 A/B source?
Keep only findings with total >= {{4}} AND >= 1 A/B source; label the rest
"signal only".
OUTPUT: Table: Finding | Sources (grade) | Score | A/B present? | Keep?
```

### RT-20 · Grounded summary with limits
`Core` · **Best in:** Gemini Notebook (select sources)

```text
Using only the selected sources, summarise what we know about {{topic}} in
5 bullets. After each bullet put the source IDs and a confidence label
(High/Medium/Low). Then list 3 things the sources do NOT tell us.
Do not generalise beyond the population each source covers.
```

### RT-21 · Cross-model second opinion
`Core` · **Best in:** a different AI from the one that produced the summary

```text
Here is a research summary produced by another AI: {{paste}}.
Identify the 5 claims most likely to be wrong, outdated or
over-generalised. For each: why it is risky, how to verify it, and a safer
wording. Do not rewrite the whole summary.
```

## E. Insight

### RT-22 · So-what ladder
`Core` · **Best in:** any chat AI

```text
For each finding, climb the ladder:
Observation → Insight (why it matters) → Implication for {{organisation}} →
Possible action → What would make this wrong?
Findings: {{3-5 verified findings with ledger IDs}}
```

### RT-23 · Options, trade-offs and confidence
`Core` · **Best in:** Claude, ChatGPT, Gemini

```text
Role: strategy analyst. Decision: {{decision}}.
Using the attached sources (treat {{vendor}} as biased, {{newsletter}} as
second-hand, {{AI output}} as unverified) and these verified facts: {{paste}}:
1. 3 options with trade-offs (impact, effort, dependency, evidence strength).
2. Recommend one; confidence (High/Medium/Low) and why.
3. Pre-mortem: it is {{date}} and it failed. Give the 3 most likely reasons.
4. The 3 evidence gaps that would most change the answer + cheapest test.
Max 400 words. Cite source IDs.
```

### RT-24 · Fermi sizing with an assumptions table
`Advanced` · **Best in:** a code-capable tool

```text
Using ONLY these facts {{ledger rows}}, estimate for each option
{{A, B, C…}} how many {{users / sessions / RM}} it could plausibly affect
in {{period}}.
OUTPUT: (1) Assumptions table: Assumption | Value | Basis (ledger ID or
"judgement") | Low | High. (2) Low / central / high estimate per option,
with arithmetic or code.
CONSTRAINTS: Label every judgement call. Never present an estimate as a
fact.
```

### RT-25 · Flip test
`Advanced` · **Best in:** any chat AI · **Use when:** you're about to reject an option.

```text
My recommendation: {{paste}}. Options rejected/deferred: {{list}}.
For EACH rejected option:
1. What would have to be true for it to be best? 2-4 checkable conditions.
2. For each condition, what does my evidence say (ledger ID)? Holds / Does
   not hold / Unknown.
3. Verdict: rejected on evidence / on judgement / should NOT be rejected yet.
Then: the single unknown most likely to flip my recommendation.
```

### RT-26 · Hostile review
`Advanced` · **Best in:** a different AI from the author

```text
You are {{the stakeholder most motivated to reject this recommendation}}:
smart, fair, but motivated. Recommendation + evidence: {{paste}}.
1. Attack the 3 weakest points in the reasoning (not the formatting).
2. For each: backed by evidence in the ledger, or opinion?
3. What evidence would change YOUR mind?
```

### RT-27 · Assumptions register
`Core` · **Best in:** any chat AI

```text
List every assumption behind this recommendation: {{paste}}.
Table: Assumption | Evidence for it | Risk if wrong (H/M/L) | Cheapest test |
Owner. Sort by risk.
```

## F. Communicate

### RT-28 · One-page insight brief (ledger-linked)
`Core` (add the bracketed rules for Advanced) · **Best in:** a fresh chat containing only your ledger

```text
Draft a one-page insight brief for {{audience}} using ONLY my evidence
ledger below. Structure: 1) Decision & question 2) Recommendation (verb
first) 3) Three insights: sentence → evidence (number + ledger ID) → so-what
4) Confidence & what we don't know 5) Options considered 6) Next step with
owner and date. Max 350 words. {{spelling variant}}.
[ADVANCED: every factual sentence ends with [E#]; verbs match grade:
A "shows", B "indicates", C "suggests", X not used; state the population for
every sample-based figure; list any sentence you could not link.]
Ledger: {{paste rows}}
```

### RT-29 · Rubric scorer
`Advanced` · **Best in:** a different AI from the author

```text
Score this brief 0-2 per criterion, quoting the text that justifies each:
(1) actionable, verb-first recommendation; (2) every factual sentence has a
ledger ID; (3) verb strength matches grade; (4) populations stated, no
over-generalisation; (5) calibrated confidence + flip condition named;
(6) options rejected with evidence; (7) next step has owner, date and a
measurable outcome. Total /14, then the ONE edit that raises the score most.
```

### RT-30 · Three lengths consistency check
`Advanced` · **Best in:** any chat AI

```text
From this brief write: (a) one line (max 25 words); (b) a 30-second spoken
version (max 75 words). Then check that (a), (b) and the full brief make the
SAME recommendation, with the SAME confidence and the SAME main reason. List
any drift.
```

## G. Reuse

### RT-31 · Build your Research Assistant (Gem / GPT / Project / agent)
`Advanced` · **Best in:** Gemini Gems, ChatGPT custom GPT or Project, Claude Project, Copilot agent

```text
You are my research assistant at {{organisation}}. For every request:
1) restate the decision and research question; ask up to 3 clarifying
   questions;
2) propose hypotheses with kill criteria and an evidence plan (A/B/C bar);
3) for every fact: value, "as of" date, publication date, publisher, link,
   grade;
4) flag contradictions and classify the cause (date, definition, scope,
   tracker, error); never fill gaps with guesses;
5) separate facts, interpretation and recommendation;
6) end with calibrated confidence, the flip condition, evidence gaps and
   the cheapest next test.
RULES: prefer official sources ({{list for your market}}); say "NOT FOUND"
rather than invent a citation; verbs match evidence grade; {{spelling}}.
```

### RT-32 · Reproducibility log
`Advanced` · **Best in:** any chat AI, at the end of a research session

```text
From this conversation, compile a reproducibility appendix:
Research window | Tools and modes used | Key prompts (verbatim) | Sources
included with "as of" dates | Sources excluded and why | Figures that will
go out of date and when to re-check them.
Do not add anything that did not happen in this conversation.
```

---

## Advanced patterns

### Y-1 · The research chain
Run each step as a separate prompt, and check the output before moving on.

```text
1. RT-03 hypotheses + kill criteria   → RT-04 prioritise
2. RT-08 triangulate key public facts → ledger rows (A/B only)
3. RT-12 / RT-13 / RT-14 verify every claim you will use
4. RT-18 structured extraction        → RT-19 weighted findings
5. RT-24 size → RT-25 flip test → RT-26 hostile review (different model)
6. RT-28 brief → RT-30 three lengths → RT-29 rubric (different model)
7. RT-32 reproducibility log
```

### Y-2 · "Write my research prompt" (meta-prompting)

```text
I need a reusable research prompt for: {{task, decision, sources, output}}.
Write it with ROLE / CONTEXT / TASK / CONSTRAINTS / OUTPUT / SELF-CHECK,
variables marked {{like_this}}. It must ask for "as of" dates, sources with
links, evidence grades, and allow "NOT FOUND". Then list 3 ways it could
fail and add a line preventing each.
```

### Y-3 · Consistency across tools
Run the same factual prompt in two or three tools (RT-08). **What all tools agree on is a candidate fact**, which you still trace to the primary source. **Where they disagree, you have a research lead.**

### Y-4 · Finder / checker split
Tool A finds (Perplexity, Deep Research). Tool B checks (a fresh chat in a different model, using RT-21 or RT-13). Never let the tool that found a claim be the only one that verifies it.

### Y-5 · Structured output straight into your ledger

```text
Return ONLY CSV rows with these columns, no commentary:
id,claim,value,unit,definition,as_of_date,publication_date,publisher,url,
grade,status,notes
Use "NOT FOUND" for any value you cannot source. Never guess.
```

### Y-6 · Refresh check
`Advanced` · **Use when:** you're reusing a brief weeks or months later.

```text
Here are the facts in my brief with their "as of" dates: {{ledger rows}}.
For each, search for a newer official figure. Return: Fact | Old value +
date | New value + date + source | Changed? | Does the change affect the
conclusion?
```

---

## Department variables

| Department | Typical research question | Strongest sources to ground on |
|---|---|---|
| Product | Which feature most improves {{metric}} for {{segment}}? | Product analytics, user research, competitor scans |
| Marketing | Which segment/channel should the next campaign target? | Campaign data, market statistics, audience research |
| Finance | What explains the variance in {{cost line}}, and what guardrails fit? | Ledgers, budgets, benchmark data |
| Operations / CX | What are the root causes of the top ticket drivers? | Ticket data, CSAT, process logs |
| HR / People | Which upskilling approach gives the best adoption? | Surveys, programme data, published studies |
| Partnerships | Which partner categories fit our audience? | Public industry data, partner case studies, internal reach data |
| Strategy / Policy | What do regulation and official targets imply for us? | Parliament, ministries, regulators, statistics office |

*Use public, synthetic or approved data only. Never upload confidential dashboards, contracts or personal data to tools your organisation hasn't approved.*
