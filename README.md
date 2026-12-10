# Depression in MIMIC-III Discharge Summaries: spaCy vs. SciSpacy vs. medspaCy

This was the NLP assignment for AI 380H - Fall 2026. We had to run entity extraction, word2vec, and tuned t-SNE with three NLP libraries on real MIMIC-III notes, then compare them.

I wanted to stick with mental health, so my question was: when a patient is coded with depression, what do their discharge summaries actually say about it? And which tool can tell "has depression" apart from "history of depression" or "denies depression"?

## Data

For this project/assignment, I used discharge summaries for admissions that were coded with the ICD-9 code 311 (depressive disorder NEC) from the full MIMIC-III database. 

From there, there were 3,346 admissions that qualified, of which I took a 500 note sample, of 478 patients and 499 admissions. The notes were full of de-identification placeholders (28,449, mostly dates and names) so I stripped those out with a regex first.

The data isn't in the repo, and to run the Notebook you need the full MIMIC-III database with a PhysioNet account and a signed data use agreement. Thus, anyone running this needs to get approved themselves thru PhysioNet.

## What'd I do?

Within my notebook, I went through the same general process for each library: run NER on every note, train word2vec on the entities, then plot the top 150 entities with t-SNE. For tuning, I tried perplexity 5, 15, 30, and 50, plus more iterations and a few different seeds.

* **spaCy** (general English model) as the baseline
* **SciSpacy** (`en_ner_bc5cdr_md`), which tags DISEASE and CHEMICAL
* **medspaCy**, running SciSpacy's NER plus some rules I added. Its ConText component flags mentions as negated, historical, family history, etc.

## What'd I find?

spaCy really isn't made for clinical text. Most of its entities were numbers and organizations, and it tagged things like "CA" as a place. SciSpacy did a lot better (36,642 DISEASE and 26,848 CHEMICAL entities), and "depression" landed near other chronic conditions and a psych/substance use group.

medspaCy was the only one that could tell what kind of mention it was. Out of 982 depression mentions, about 60% were current, 28.7% historical, 10.3% negated, and 3.1% family history (a mention can have more than one flag).

So, 93.4% of the notes mention depression, but only around 60% of those mentions are about current depression. A lot of the time it's just sitting in the past medical history list.

## How do you run this?

I usually use Python 3.13 but SciSpacy and medspaCy did not want to work with me, so I ended up going back to 3.11.

```bash
pip install spacy==3.7.5 scispacy medspacy gensim scikit-learn duckdb pandas matplotlib
pip install https://s3-us-west-2.amazonaws.com/ai2-s2-scispacy/releases/v0.5.4/en_ner_bc5cdr_md-0.5.4.tar.gz
python -m spacy download en_core_web_sm
```

I started in Colab with BigQuery but kept getting disconnected, so I moved everything local. I exported MIMIC-III from BigQuery to parquet with DuckDB's BigQuery extension, and the notebook reads from those files.

## Files
* `mimic_nlp_local.ipynb`: the full pipeline
* `slides.pdf`: the presentation

## Notes/Food for Thought
* Everything is case-sensitive: I would put stuff in lowercase for next time: right now "Depression" and "depression" are two diff. words.
* In the interest of time I left my params as is, but I would tune Word2vec some more. The similarity scores for spaCy and SciSpacy were all bunched together.
