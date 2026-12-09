
# Module 2 (Advanced): three-tool triangulation and bilingual operator search

**Runs alongside:** Core Exercise 2 (12 min) · **Uses:** R3 ledger · **Output:** triangulation table + 3 ledger rows with "as of" dates + a search log

## The technique

Core participants find three public facts with one tool. Advanced participants **ask the same question in three tools** and learn more from the *differences* than from any single answer:

1. **Triangulation.** Gemini (Temporary chat), Gemini Deep Research and Gemini Notebook's web search work differently and reach different sources and time windows. When their numbers differ, the reason is usually one of five things: **date, definition, scope, tracker** or **error**. Finding that reason *is* the research.
2. **Operator and bilingual search.** Many official Malaysian figures first appear in **Bahasa Malaysia** (Hansard answers, ministry statements) or in **PDFs on .gov.my sites**. AI search tools under-weight these sources. Your own Google search with operators often reaches the primary source faster than any AI.
3. **Search log.** Record what you searched, where, when, and what you found. It makes your research **reproducible**: someone else can repeat it. It also stops you re-running the same search.

## The challenge (12 min)

**Step 1: Same prompt, three tools (4 min).** Paste RA-03 into **Gemini (Temporary chat)**, **Gemini Deep Research (if time is short, read its plan and first sources)** and **Gemini Notebook → Search the web for new sources (Fast Research)**.

```text
RA-03  TRIANGULATION PROBE (paste identically into 3 tools)
What is the latest official number of public EV charging points in
Malaysia? Give: the number; AC vs DC split; the "as of" date of the data;
the publication date; who reported it (organisation + document); a direct
link. Also give the national target(s) for public charging points with
target year(s) and source. Prefer government and parliamentary sources.
```

**Step 2: Diff the answers (3 min).**

| Tool | Number | AC / DC | "As of" date | Published | Source | Grade |
|---|---|---|---|---|---|---|
| Gemini (Temporary chat) | | | | | | |
| Gemini Deep Research | | | | | | |
| Gemini Notebook | | | | | | |

Then ask any model:

```text
RA-04  EXPLAIN THE DIFFERENCES                                       (Gemini)
Three tools gave these answers to the same question: [paste table].
For each difference, classify the most likely cause: different "as of"
date / different definition (installed vs operational; AC vs DC; public vs
total) / different scope / different tracker / error. Say which single
check would settle it, and which answer should go in my ledger and why.
```

**Step 3: Go to the primary source yourself (3 min).** Use operators. Search in English **and** Bahasa Malaysia:

```text
RA-05  OPERATOR SEARCH STRINGS (run in Google)
site:parlimen.gov.my "pengecas" 2026
site:parlimen.gov.my "kenderaan elektrik" "pengecasan"
site:gov.my "EV charging" filetype:pdf 2026
"charging points" Malaysia Hansard November 2026
"stesen pengecasan" kenderaan elektrik 2026 jumlah
Ask an AI: "Rewrite my question into 6 Google search strings — 3 English,
3 Bahasa Malaysia — using site:, filetype:, quotes and date terms, aimed at
Hansard, ministries and official statistics."
```

Add your final figures to **R3** with *both* dates (data "as of" and published), and log your searches:

| Time | Tool / engine | Query | Useful result? | Note |
|---|---|---|---|---|

**Step 4: Date audit with =AI() (2 min).** Open R3 saved as Google Sheets (File → Save as Google Sheets). Paste the source sentence behind each of your three answers into column B. Core participants use =AI() to split number, date and publisher (R-21). You add one more column: is the date in each sentence the **data date** or the **publication date**?

```text
RA-17  DATE AUDIT                       (Google Sheets: type in a cell, then Generate and insert)
=AI("Is the date in this sentence the 'as of' date of the data, or the date
it was published? Answer DATA, PUBLICATION or UNCLEAR, then quote the date.", B5)
```

Every UNCLEAR is a row to trace before it goes in the brief. Then check every DATA verdict against the source yourself: the formula reads words, it does not know the data. =AI() can use Google Search, so treat its output like any AI citation.

## Success criteria

- [ ] All three tools are run with the identical prompt, and every difference is classified by cause.
- [ ] Your ledger figure for charge points has an "as of" date, a publication date and grade **A** (primary source).
- [ ] You can explain why at least one tool's number was out of date or used a different definition.
- [ ] Your search log has at least 4 entries, including one in Bahasa Malaysia.
- [ ] Every ledger row has a DATA / PUBLICATION / UNCLEAR verdict, and you checked each DATA verdict against the source.

## Stretch

- **Deep Research plan editing.** In Gemini Deep Research, open **Edit plan** before it runs. Add inclusion rules ("government, parliamentary and statistics sources first; label vendor and media sources") and exclusion rules ("no charging-network marketing pages"). Compare the cited sources with an unedited run.
- **Deep Research → Notebook.** Export the report to Gemini Notebook and ask: *"Which claims rest on a single source?"* (R-20). Then corroborate the riskiest one.
- **Sales vs registrations.** Find both 2025 figures: BEV *sales* (MAA) and EV *registrations* (JPJ). Write one sentence explaining why they differ and which one fits a question about "drivers who need chargers".

## Traps seen in testing

- **Notebook Fast Research surfaced the May 2026 count (6,416)**, not the September one (7,341), because a newer article quoted older data. Publication date is not the same as data date.
- **Gemini (Temporary chat) gave the right figure (7,341), but its three citation chips were one EV blog** (dated 2025-09-11, "updated 24 Nov 2026"). Count the distinct sources, not the chips.
- **AI search answers and press coverage disagreed on the AC/DC split** of the old national target. Trace the split to the original policy document, or mark it as "split varies by source".
- AI tools sometimes present the **old 10,000-by-2025 target** as if it had been achieved. It was **missed**. The current target is 30,000 by 2030.
- Gemini Deep Research cited "**137,147 cumulative BEV registrations**". The figure is plausible, but we could not trace it. Until you can, it is grade **X**.
