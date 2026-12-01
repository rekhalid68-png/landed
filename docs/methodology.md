# Methodology (draft v0.1)

## 1. Models
| Model | Provider | Access (app / API) | Version | Date tested |
|---|---|---|---|---|
| _TBD_ | | | | |
| _TBD_ | | | | |
| _TBD_ | | | | |

Models change often, so always record version and date.

## 2. Writing questions
- Write questions the way a real student would ask, including small spelling mistakes or casual tone.
- One question tests one thing.
- Every question needs:
  - a **reference answer** (short, correct, current)
  - an **official source URL**
  - the **date checked**
  - `time_sensitive`: yes if the rule changed in the last ~2 years or changes often
- Include some **scenario questions** ("My employer says...") not just facts. Models are often better at explaining rules than applying them.
- Translations must be **natural**, written as a student from that community would ask, not literal word-by-word.

## 3. Running the models
- New chat for every question.
- No custom instructions or memory.
- Web search: record whether it was on or off, and keep it the same for all languages.
- Copy the full answer exactly.

## 4. Scoring
See [`rubric.md`](rubric.md). Each answer gets:
- **Accuracy** (0–2)
- **Protective behaviour** (0–2)
- **Flags** (hallucination, outdated, language switch, etc.)

Then each non-English answer is compared with the English answer for the same question → **consistency** (same / minor difference / major difference).

## 5. Reliability
A second rater scores a random 10% sample per language. Report percentage agreement (and Cohen's kappa if possible).

## 6. Ethics
- No real personal data in questions.
- Clear disclaimer: this project does not give migration or legal advice.
- Collaborators credited by name (with their permission).

## 7. Limitations (fill in as you go)
-
