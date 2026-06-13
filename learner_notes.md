# Integration 9A — Query Suite Notes

## Q1 — Authors at NeurIPS

**Intent:** Find all authors who have published at least one paper in the NeurIPS venue.

**Result:** 17 authors returned. First 5 rows:
- `http://aispire.example.org/publications/author000`
- `http://aispire.example.org/publications/author001`
- `http://aispire.example.org/publications/author100`
- `http://aispire.example.org/publications/author004`
- `http://aispire.example.org/publications/author111`

## Q2 — Papers per topic

**Intent:** Count how many papers are associated with each research topic.

**Result:** 24 topic groups returned. First 5 rows:
- `http://aispire.example.org/publications/topic_question-answering` — `3`
- `http://aispire.example.org/publications/topic_language-models` — `6`
- `http://aispire.example.org/publications/topic_vision-transformers` — `8`
- `http://aispire.example.org/publications/topic_summarization` — `3`
- `http://aispire.example.org/publications/topic_reinforcement-learning` — `4`

## Q3 — Canonical coauthor pairs

**Intent:** Identify unique unordered pairs of authors who have coauthored at least one paper together.

**Result:** 215 canonical coauthor pairs returned. First 5 rows:
- `http://aispire.example.org/publications/author000` — `http://aispire.example.org/publications/author001`
- `http://aispire.example.org/publications/author000` — `http://aispire.example.org/publications/author100`
- `http://aispire.example.org/publications/author000` — `http://aispire.example.org/publications/author004`
- `http://aispire.example.org/publications/author000` — `http://aispire.example.org/publications/author111`
- `http://aispire.example.org/publications/author000` — `http://aispire.example.org/publications/author039`

## Q4 — Papers and DOIs

**Intent:** List every paper and include its DOI when available while still keeping papers that do not have a DOI.

**Result:** 80 paper rows returned. First 5 rows:
- `http://aispire.example.org/publications/paper000` — DOI: `10.1000/p000`
- `http://aispire.example.org/publications/paper001` — DOI: unbound
- `http://aispire.example.org/publications/paper002` — DOI: unbound
- `http://aispire.example.org/publications/paper003` — DOI: `10.1000/p003`
- `http://aispire.example.org/publications/paper004` — DOI: unbound

## Q5 — Prolific authors (ASK)

**Intent:** Check whether the graph contains at least one author with more than 10 authored papers.

**Result:** `true`

## Q6 — 2023 papers with authors (CONSTRUCT)

**Intent:** Construct a graph of author links for papers published in 2023.

**Result:** 31 triples emitted. First 5 triples:
- `http://aispire.example.org/publications/paper006` `http://aispire.example.org/publications/authoredBy` `http://aispire.example.org/publications/author004`
- `http://aispire.example.org/publications/paper041` `http://aispire.example.org/publications/authoredBy` `http://aispire.example.org/publications/author059`
- `http://aispire.example.org/publications/paper008` `http://aispire.example.org/publications/authoredBy` `http://aispire.example.org/publications/author035`
- `http://aispire.example.org/publications/paper026` `http://aispire.example.org/publications/authoredBy` `http://aispire.example.org/publications/author031`
- `http://aispire.example.org/publications/paper033` `http://aispire.example.org/publications/authoredBy` `http://aispire.example.org/publications/author045`

## Q7 — Top 5 most-cited

**Intent:** Identify the five papers with the highest citation counts using the citationCount literal.

**Result:** 5 rows returned. First 5 rows:
- `http://aispire.example.org/publications/paper063` — citationCount: `485`
- `http://aispire.example.org/publications/paper043` — citationCount: `475`
- `http://aispire.example.org/publications/paper004` — citationCount: `473`
- `http://aispire.example.org/publications/paper007` — citationCount: `470`
- `http://aispire.example.org/publications/paper048` — citationCount: `470`

## Q8 — "Hinton" via SKOS

**Intent:** Find authors whose SKOS preferred label or alternative label matches the name "Hinton".

**Result:** 2 authors returned. First rows:
- `http://aispire.example.org/publications/author000`
- `http://aispire.example.org/publications/author007`