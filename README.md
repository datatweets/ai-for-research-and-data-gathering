# AI for Research and Data Gathering

Participant materials for a 3.5-hour hands-on workshop on using AI tools to scope research, discover and verify sources, synthesise multiple documents, and turn evidence into a decision-ready brief.

**Tools you use:** Gemini (chat, Temporary chat, Deep Research), Gemini Notebook, Google Sheets, Gemini in Google Docs (side panel). Perplexity appears as a short trainer demo.
**Case study:** EV charging app strategy (all documents and data are synthetic)

## Contents

| Folder | What's inside |
|---|---|
| `participant-materials/` | Workshop Hub (start here), joining instructions, Secure AI use card, illustrated participant workbook, prompt library (R-01 to R-21, plus ready-to-run exercise prompts, also as copy-paste `.txt`), source validation checklist (SIFT, evidence grades A/B/C/X) |
| `slides/` | Workshop slide deck (PDF) |
| `practice-pack/` | Research brief, evidence ledger template (`.xlsx`), insight brief template (`.docx`), and `source-pack/` with six synthetic documents (S1-S6) to analyse |
| [`advanced-track/`](advanced-track/) | Harder challenges for every module, for participants who already prompt fluently (prompts RA-01 to RA-17) |
| [`prompt-templates/`](prompt-templates/) | Reusable prompt template library for any research task (RT-01 to RT-32 + advanced patterns), as `.md`, `.pdf` and copy-paste `.txt` |
| [`model-answers/`](model-answers/) | Completed evidence ledger and model insight brief |

## Pick your topic: Track A or Track B

- **Track A: the EV case.** You are a Setel research analyst answering your manager's question. You need no EV knowledge: everything is in the research brief and the source pack, and every demo uses this case.
- **Track B: your own research question.** A real question from your job, or one of the department questions on the last page of the workbook. Public data only. The prompts are the same; only the [brackets] change. Modules 3 and 4 use the source-pack traps for everyone.

## Pick your level: Core or Advanced

Every module has a **Core** exercise (in the participant workbook) and an **Advanced** challenge (in `advanced-track/`). Both run in the same time slot on the same case, so you can choose your track module by module. Not sure which to follow? Take the 5-question self-check at the top of [`advanced-track/README.md`](advanced-track/README.md).

| Module | Core (one main task; the rest is optional stretch) | Advanced |
|---|---|---|
| 1. Scoping and evidence plan | Let Gemini interview you (Prompt 1), then one focused research question | Hypothesis tree, kill criteria, value of information |
| 2. Source discovery | Your own Deep Research run (Prompt 2A) + one verified fact in your ledger (Prompt 2B) | Three-tool triangulation, bilingual operator search, date audit |
| 3. Verification and credibility | Verify two claims (Prompt 3A) | Atomic-claim decomposition and citation forensics |
| 4. Gemini Notebook masterclass | Your own notebook with S1–S6; one finding backed by two sources, added to your ledger | Trap hunt with no hints, contradiction matrix, weighted evidence |
| 5. Insights and recommendations | One recommendation with a confidence level (Prompt 5 interviews you first) | Fermi sizing, flip test, hostile review |
| 6. Applied research brief | A short brief in Google Docs; every number checked against its ledger ID (Prompt 6B); AI-manager review | Ledger-linked, reproducible, self-scored brief |
| 7. Your Research Assistant | Build a Gemini Gem (or Skill) with Prompt 7 | Same for everyone |

The live prompts are named **Prompt 1, 2A, 2B … 7**; each says which library prompt (R-01 to R-21) it is based on. **Track A** pastes them as they are; **Track B** changes only the words in [brackets]. When Gemini interviews you (Prompts 1, 5, 6C and your Gem), the Workshop Hub has **ready replies** for every question. Don't know an answer? Type: *I don't know yet. Make a reasonable assumption, label it ASSUMPTION, and continue.*

## Before you start

**New to GitHub?** Use the Google Drive folder from your invitation instead: it has the same workshop files. To download here, click a file, then the download button (↓) at the top right.

Start with `participant-materials/00_START_HERE_Workshop_Hub.pdf`: every exercise with its tool, file and prompt. Read `participant-materials/C2_Joining_Instructions.pdf` and the one-page `C2_Secure_AI_Use_Card.pdf`, then save `practice-pack/R3_Evidence_Ledger.xlsx` as a Google Sheet and upload the `practice-pack/source-pack/` PDFs into Gemini Notebook as instructed in the workbook. Open `model-answers/` only after you have built your own ledger and brief.

## Safe-use note

The source pack is synthetic and some documents contain deliberate errors for you to catch. Do not paste confidential company data into public AI tools.
