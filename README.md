# Relevance Scoring and Rerankers Lab

This project implements a RAG pipeline using two sports rulebook PDFs: PSU Intramural Quidditch Rules and the 2025 NFL Official Playing Rules. The notebook demonstrates document loading, metadata enrichment, chunking, embeddings, FAISS vector search, metadata filtering, LLM relevance scoring, cross-encoder reranking, and final RAG answer generation.

## Project Structure

- `relevance_scoring_rerankers.ipynb` - main notebook with the full implementation
- `data/quidditch_rules.pdf` - Quidditch rules source document
- `data/nfl_rulebook_2025.pdf` - NFL rulebook source document
- `lab_summary.md` - short reflection summary for the lab
- `README.md` - instructions and file map

## How to Run

1. Clone this repository.
2. Install dependencies used in the notebook.
3. Add your OpenAI API key to a local `.env` file:

```env
OPENAI_API_KEY=