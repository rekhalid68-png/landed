# Datasheet for the Landed dataset

Following *Datasheets for Datasets* (Gebru et al., 2021). This document is updated as the project progresses. Items marked _TBD_ will be completed later.

## 1. Motivation
- **Why was the dataset created?** To measure whether large language models give international students in Australia accurate, current and protective advice, and whether that advice changes depending on the language the student asks in.
- **Who created it?** Renad Alhomrany (University of Melbourne), with native-speaker collaborators for Chinese and Hindi/Nepali (_TBD_).
- **Funding:** None.

## 2. Composition
- **What does each instance represent?** One question a student might ask an AI assistant, in one language, with a reference answer, an official source and question-specific scoring criteria.
- **How many instances?** Target: 120 base questions × 3 language variants in phase 1 (English, Modern Standard Arabic, Saudi Arabic). Phase 2 adds Mandarin Chinese and Hindi/Nepali.
- **Topics:** Visa conditions and work rights; jobs and workplace rights; housing and tenancy; scam detection; study and enrolment rules; health, money and daily life.
- **Question types:** Explanation questions ("What is the rule?") and scenario questions ("Here is my situation, what should I do?").
- **Fields:** See `data/questions.csv`.
- **Does it contain personal or sensitive data?** No. All scenarios are fictional. No real names, IDs or contact details.

## 3. Collection process
- **How were questions written?** Written by the author based on common situations faced by international students, then checked against official Australian government sources.
- **How were reference answers verified?** Each answer links to an official source (e.g. Department of Home Affairs, Fair Work Ombudsman, Consumer Affairs Victoria) with the date it was checked.
- **How were translations produced?** Written by native speakers to sound like a real student. No machine translation.
- **Time frame:** December 2026 onwards. Rules may change after the `date_checked` of each question.

## 4. Preprocessing and labelling
- **Labels:** Topic, language, question type, `time_sensitive` flag, question-specific rubric items.
- **Who labelled the model answers?** An LLM judge, validated against human ratings on a sample. Agreement is reported in the paper (_TBD_).

## 5. Uses
- **Intended use:** Evaluating and comparing LLMs on multilingual, high-stakes advice for international students.
- **Not intended for:** Giving legal or migration advice. Reference answers may become outdated.

## 6. Distribution
- **Where?** GitHub and Hugging Face (_TBD_).
- **License:** CC BY 4.0.

## 7. Maintenance
- **Maintainer:** Renad Alhomrany.
- **Updates:** Versioned releases. Outdated reference answers will be flagged with their original check date.
- **How to report errors:** Open a GitHub issue.
