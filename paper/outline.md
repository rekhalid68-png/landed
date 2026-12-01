# Paper outline (draft)

Working title: **Same Question, Different Answer? Cross-Lingual Consistency of LLM Advice for International Students**

Format: ACL style, long paper = 8 pages, short paper = 4 pages (references not counted).
Fill each section as the project moves. Keep notes short. Polish at the end.

---

## Abstract (~200 words, write LAST)
- Problem:
- What we built:
- What we found (1–2 numbers):
- Why it matters:

## 1. Introduction (~1 page)
- International students ask LLMs high-stakes questions (visas, work, housing, scams).
- Existing evaluations are English-only and mostly US-focused.
- Many students ask in their first language. Do they get the same quality and safety?
- **Contributions** (bullet list, 3 items):
  1. A dataset of ___ questions in ___ languages with question-specific rubrics grounded in official Australian sources.
  2. An evaluation of ___ models, with and without web search.
  3. Findings on cross-lingual consistency, outdated information and protective behaviour.

## 2. Related work (~0.75 page)
- LLMs for international-student / immigration advice
- Cross-lingual and dialect safety gaps (Arabic)
- Arabic hallucination and dialect benchmarks
- Gap: (copy from `docs/literature.md`)

## 3. Dataset (~1.5 pages)
- 3.1 Topics and question types (explanation vs applying rules to a situation)
- 3.2 Writing and checking reference answers (official sources, date checked)
- 3.3 Translation process (natural phrasing, native speakers, no machine translation)
- 3.4 Rubric design (question-specific criteria)
- Table: number of questions per topic × language

## 4. Experimental setup (~0.75 page)
- Models (name, version, date)
- Settings (fresh chat, no system prompt, search on/off)
- Grading: LLM judge + human validation on a sample, agreement score

## 5. Results (~2 pages)
- 5.1 Accuracy by model and language
- 5.2 Cross-lingual consistency gap
- 5.3 Outdated and hallucinated information
- 5.4 Protective behaviour (scam warnings, official sources)
- 5.5 Effect of web search
- Figure(s) + main table

## 6. Analysis / case studies (~0.75 page)
- 3–5 striking examples (original + English translation)

## 7. Conclusion (~0.25 page)

## Limitations (required, does not count toward page limit)
- Australia only, number of languages, rules change over time, LLM judge, etc.

## Ethics statement
- No personal data. Not legal advice. Annotators credited / compensated? Human ethics approval (if survey used).

## References
- Keep a BibTeX file: `paper/references.bib`
