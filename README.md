### Mohammed Furkhan Shaikh

Backend and data engineer in the San Francisco Bay Area. I lead a team building PG&E's
undergrounding-planning apps and reporting pipelines; before that, I was an SDE at Amazon.

**Open-source contributions**

- **Apache SedonaDB (Rust):** made long spatial joins cancellable; time to stop after an
  abort fell from 8.82 s to 4.4 ms ([#1610](https://github.com/apache/sedona-db/pull/1610),
  follow-up [#1619](https://github.com/apache/sedona-db/pull/1619)). Join memory estimates
  ([#1626](https://github.com/apache/sedona-db/pull/1626)).
- **Apache Sedona:** fixed a race in ST_Force4D that silently returned wrong elevations under
  parallel Spark tasks ([#3549](https://github.com/apache/sedona/pull/3549),
  [write-up](https://furkhan.dev/writing/st-force4d-race)).
- **Correctness fixes in Sedona and SedonaDB:**
  [#3552](https://github.com/apache/sedona/pull/3552), [#3571](https://github.com/apache/sedona/pull/3571),
  [#3577](https://github.com/apache/sedona/pull/3577), [#1600](https://github.com/apache/sedona-db/pull/1600),
  [#1602](https://github.com/apache/sedona-db/pull/1602).
- **OpenLineage:** Spark column lineage for Python UDFs and the Expand operator
  ([#5170](https://github.com/OpenLineage/OpenLineage/pull/5170),
  [#5171](https://github.com/OpenLineage/OpenLineage/pull/5171)).

**Projects:** [Axiom RAG Engine](https://github.com/FurkhanShaikh/axiom-rag-engine): a
citation-verified RAG service with CI-gated retrieval evals.

[furkhan.dev](https://furkhan.dev) · [LinkedIn](https://linkedin.com/in/furkhan-shaikh)
