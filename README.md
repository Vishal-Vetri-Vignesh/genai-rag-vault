# Gen AI Internship — Day 5: RAG, Embeddings & Vector Databases

## Overview
End-to-end Retrieval-Augmented Generation (RAG) system ("Chat With Your Documents") built using Python, Google Gemini API (`gemini-3.5-flash-lite` + `gemini-embedding-001`), and ChromaDB.

## Pipeline Architecture
`Document (Text/PDF) → Overlapping Chunking → Gemini Embeddings → ChromaDB Vector Store → Semantic Retrieval → Grounded LLM Answer`

## Key Objectives Covered
1. **Hallucination Mitigation:** Demonstrated ungrounded LLM behavior vs. context-grounded RAG responses.
2. **Embeddings & Vector DB:** Computed cosine similarity, implemented overlapping text chunking, and stored vectors with metadata in ChromaDB.
3. **Retrieval & Grounding:** Added top-k semantic retrieval, source citations, low-temperature grounding, and out-of-scope refusal.
4. **Chat With Your Documents:** Built a reusable `ChatWithDocuments` class supporting text/PDF ingestion and multi-turn document Q&A.

## Repository Structure
- `Day5_RAG_Chat_With_Documents.ipynb` — Complete runnable Google Colab notebook.
- `requirements.txt` — Python dependencies.
- `README.md` — Project overview and setup instructions.

## Quick Start
1. Open `Day5_RAG_Chat_With_Documents.ipynb` in Google Colab.
2. Add `GEMINI_API_KEY` in Colab Secrets.
3. Run all cells sequentially.
