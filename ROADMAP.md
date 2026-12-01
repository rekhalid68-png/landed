# Roadmap

Time budget: 3–4 hours per day. Estimated total: ~18 weeks (finish around April 2027).
Write every decision and its reason in `logs/`. The paper's Method section is built from them.
Tick each box (`- [x]`) when done, then commit.

## Phase 0: Setup (Day 1)
- [x] Check the name "Landed" is free on GitHub, Hugging Face and Google Scholar (rename if needed)
- [x] Create GitHub repo and upload these files
- [x] Write first daily log
- [ ] Choose 3–4 models to test
- [ ] Write the first 10 English questions with official sources

## Phase 1: Literature review (Week 1–2)
- [ ] Read existing work on LLMs advising international students (English-only)
- [ ] Read work on cross-lingual consistency and cross-lingual safety gaps
- [ ] Read work on Arabic hallucination and Arabic dialect evaluation
- [ ] Summarise each in `docs/literature.md`
- [ ] Write the gap statement in one paragraph

## Phase 2: Design (Week 3)
- [ ] Finalise topics and number of questions per topic
- [ ] Finalise rubric, then pilot on 10 answers and fix unclear parts
- [ ] Decide on the student survey: either drop it, or get University of Melbourne human ethics approval BEFORE collecting any responses (needed to publish)

## Phase 3: English + Arabic dataset (Week 4–6)
- [ ] 120 English questions (20 per topic), each with reference answer + official source + date checked
- [ ] Translate each into MSA and Saudi dialect (natural phrasing, not word-for-word)
- [ ] Mark questions whose rules changed recently (`time_sensitive = yes`)

## Phase 4: Find collaborators (in parallel, Week 4–6)
- [ ] Find 1 Mandarin and 1 Hindi/Nepali native speaker (classmates, student societies)
- [ ] Agree on credit (named as collaborators in README and report)
- [ ] They translate the question set and later score answers in their language

## Phase 5: Run models (Week 7–8)
- [ ] Fresh chat per question, no custom instructions, record model version and date
- [ ] Save raw answers to `results/`

## Phase 6: Scoring (Week 9–10)
- [ ] Score every answer with the rubric
- [ ] Second rater on a 10% sample, then report agreement
- [ ] Compare each non-English answer with its English pair (consistency score)

## Phase 7: Analysis & report (Week 11–12)
- [ ] Charts: accuracy by model, by language, by topic
- [ ] "Consistency gap": how often the answer changes by language
- [ ] 10 most striking examples (with translations)
- [ ] Final report `docs/report.md`

## Phase 8: Write the paper (Week 15–18)
- [ ] Fill `paper/outline.md` section by section (most of Method comes from `logs/`)
- [ ] Move to the official ACL template (Overleaf)
- [ ] Get feedback from a supervisor or the ACL SRW mentorship program
- [ ] Anonymise for double-blind review (no names, no repo link)
- [ ] Target: ArabicNLP 2027 (check the call for papers). Backup: ALTA 2027 or ACL SRW

## Phase 9: Publish (after submitting)
- [ ] Post preprint on arXiv
- [ ] README with key findings and charts
- [ ] Release dataset on Hugging Face
- [ ] LinkedIn post + short article
- [ ] Share with UMSU International and Study Melbourne
