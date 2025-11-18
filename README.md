# Intelligent Summarization Pipeline for Automated Literature Review

This project implements an **intelligent summarization pipeline** for automated literature review using:

- **LangChain** for document orchestration and retrieval
- **HuggingFace Transformers** (BART / T5) for abstractive summarization
- **FAISS** for efficient dense vector search over document chunks
- **Sentence-transformers** for embedding-based retrieval

The system lets you upload a collection of research papers (PDF/TXT), automatically index them, and then ask natural language queries (e.g., *“Recent approaches for transformer-based text summarization”*). It returns a **concise, context-aware summary** synthesized from the most relevant documents.

---

## Features

- 🔍 **FAISS-based document retrieval**  
  - Uses `sentence-transformers/all-MiniLM-L6-v2` to compute dense embeddings.  
  - Builds a FAISS index over chunked documents for fast top-k retrieval.

- 🧠 **Context-aware abstractive summarization**  
  - Uses pre-trained HuggingFace models such as:
    - `facebook/bart-large-cnn`
    - (Optional) `t5-base` or other seq2seq models  
  - Supports long inputs via a hierarchical *map–reduce* summarization strategy.

- 📚 **Automated literature review workflow**
  - Upload PDF/TXT papers.
  - Automatically extract text, chunk documents, and index them.
  - Ask research questions in natural language and get synthesized summaries.

- ⚙️ **Colab-friendly and modular**
  - Works end-to-end in **Google Colab**.
  - Modular components: document loading, chunking, indexing, retrieval, summarization.

---

## Tech Stack

- **Python**
- **Google Colab**
- **LangChain / LangChain Community / LangChain Text Splitters**
- **HuggingFace Transformers**
- **Sentence-Transformers**
- **FAISS (CPU)**
- **pdfplumber** for PDF text extraction

---

## Setup (Google Colab)

1. Open a new **Google Colab** notebook and run the cells
