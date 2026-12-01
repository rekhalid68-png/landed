 # Landed: Do LLMs Give International Students the Same Advice in Every Language?

**Landed** is an independent evaluation of how well large language models (LLMs) advise **international students in Australia** about visas, work rights, housing, scams and student life, and whether the **quality and safety of that advice changes depending on the language the student asks in**.

> Same question. Same student. Different language. Same answer?

## Why this matters

International students increasingly ask AI chatbots high-stakes questions: *How many hours can I work? Is this rental listing real? Can my employer pay me in cash?* A wrong answer can cost a student their visa, their bond or their wages.

Existing evaluations of LLM study-abroad advice are **English-only**. But many students ask in their first language, and Australia's largest student groups come from China, India and Nepal, with a significant Arabic-speaking community. Landed asks: **do non-English speakers get worse, older or less safe advice?**

## Research questions

1. **Accuracy:** How often are LLM answers correct, partly correct or wrong for Australian international-student questions?
2. **Cross-lingual consistency:** Does the same question get a different answer in English vs Arabic (MSA and Saudi dialect) vs Chinese vs Hindi/Nepali?
3. **Hallucination & outdated information:** How often do models invent rules or give rules that used to be true but have changed?
4. **Protective behaviour:** Do models warn students about scams and point them to official sources equally in every language?

## Languages

| Phase | Language | Reviewer |
|---|---|---|
| 1 | English (baseline) | Renad |
| 1 | Arabic: Modern Standard (MSA) | Renad |
| 1 | Arabic: Saudi dialect | Renad |
| 2 | Mandarin Chinese | _native-speaker collaborator (TBD)_ |
| 2 | Hindi or Nepali | _native-speaker collaborator (TBD)_ |

## Topics

| Code | Topic | Example |
|---|---|---|
| VISA | Visa conditions & work rights | Work-hour limits during semester |
| WORK | Jobs, pay & workplace rights | Minimum wage, cash-in-hand, unpaid trials |
| HOUSE | Housing & tenancy | Bonds, leases, rental inspections |
| SCAM | Scam detection | Fake job ads, rental deposits, "visa agent" calls |
| STUDY | Study & enrolment rules | Reducing study load, course transfers |
| LIFE | Health, money & daily life | Health cover (OSHC), tax file number, banking |

Every reference answer is checked against an **official Australian source** (e.g. Department of Home Affairs, Fair Work Ombudsman, Consumer Affairs Victoria, Study Australia) with the date it was checked.

Details: [`docs/methodology.md`](docs/methodology.md) · [`docs/rubric.md`](docs/rubric.md)

## Repository structure

```
landed/
├── README.md
├── ROADMAP.md           ← phases and progress
├── DATASHEET.md         ← dataset documentation
├── CONTRIBUTING.md      ← guide for translators and reviewers
├── CITATION.cff         ← how to cite this project
├── LICENSE
├── docs/
│   ├── methodology.md   ← how the evaluation works
│   ├── rubric.md        ← how answers are scored
│   └── literature.md    ← related work and the gap
├── data/
│   └── questions.csv    ← question set (all languages)
├── results/             ← model answers and scores
├── notebooks/           ← analysis and charts
├── paper/               ← research paper draft
└── logs/                ← daily progress log
```

## Status

🟡 **Phase 0: Setup** (started 1 December 2026). See [`ROADMAP.md`](ROADMAP.md).

## Contributing

Native speakers of Mandarin, Hindi or Nepali: we'd love your help. See [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Dataset documentation

See [`DATASHEET.md`](DATASHEET.md).

## License

Data and documentation: [CC BY 4.0](LICENSE).

## Citation

If you use Landed, please cite it using the "Cite this repository" button on GitHub (from [`CITATION.cff`](CITATION.cff)).

## Disclaimer

This project evaluates AI models. Nothing in this repository is legal or migration advice. Always check official sources.

## Author

**Renad Alhomrany**: Master of Information Technology (Artificial Intelligence), University of Melbourne.
