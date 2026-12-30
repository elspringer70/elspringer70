# Elias Springer

**Senior Product Manager · Applied AI · Consumer Lending**

I lead digital home equity lending initiatives at a large U.S. bank. In my independent work, I build and evaluate AI products for decisions where a wrong answer can cost more than asking a person to review the evidence.

## How much evidence should an AI assistant read?

I built an email search and question-answering system in Python and tested four ways to retrieve evidence from 26,278 emails. I wanted to know when the assistant should search again and how much context it needed to answer reliably.

**I chose five emails per search, with up to three searches.** Compared with retrieving ten at a time, this cut estimated inference cost by 62.5% and improved the benchmark score from 24/25 to 25/25. Both configurations made 39 model calls.

| Emails per search | Search limit | Correct answers | Estimated cost per 1M questions |
|---:|---:|---:|---:|
| 10 | 1 | 12/25 | $599 |
| 10 | 3 | 24/25 | $1,145 |
| **5** | **3** | **25/25** | **$430** |
| 3 | 3 | 24/25 | $255 |

Three emails per search was cheaper, but the assistant left one question unanswered. I prioritized coverage. With only 25 questions, I’d repeat the comparison on unseen cases before deploying either version.

[View the full experiment, methodology and results →](https://github.com/elspringer70/rag-retrieval-optimization)

<details>
<summary>Method and limitations</summary>

I used Codex to help implement a BM25 keyword index and a multi-hop retrieval-augmented generation (RAG) pipeline as independent study using [Stanford CS329Z course materials](https://github.com/cs329z/assignment1-harness).

I held the model and question set fixed. The grader checked for accepted answer text and overlap with reference email IDs. All 25 answers in the selected configuration cited a reference email. That check alone cannot establish that every claim was supported.

Costs are projections using estimated uncached input and visible output tokens. They exclude hidden reasoning and infrastructure costs. The benchmark questions were also used during development.

</details>

## Background

I previously founded a renewable energy company, co-founded a fintech startup and led sales in consumer finance. I earned my MBA at UC Berkeley’s Haas School of Business.

