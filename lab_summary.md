
---

## 4. lab_summary.md content

Put this in `lab_summary.md`:

```md
# Lab Summary

Reranking helped most when the baseline FAISS similarity search returned chunks that were semantically related but not directly useful for answering the question. For example, a query about scoring rules could retrieve broad sections such as rule order or game timing, while reranking helped prioritize chunks that were more directly relevant to the query. I would recommend using reranking in RAG systems where documents contain overlapping vocabulary and where precise answers are important, such as rulebooks, compliance documents, legal documents, or policy manuals.