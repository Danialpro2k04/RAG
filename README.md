# Biomedical RAG Prototype with Ollama & Qdrant

## 📌 Why Retrieval-Augmented Generation (RAG)?
Large Language Models (LLMs) are powerful, but on their own they often **hallucinate** or provide unverifiable answers.  
RAG fixes this by grounding answers in **real documents** — turning models from “guessers” into **evidence-backed assistants**.  

This is especially important in domains like **biomedicine, law, and finance**, where correctness and citations matter.

---

## 🚀 Project Overview
This repository contains a **minimal end-to-end RAG pipeline** built on the [PubMedQA dataset](https://huggingface.co/datasets/pubmed_qa):

- **Indexing**:  
  Biomedical passages are embedded using [SentenceTransformers](https://www.sbert.net/) and stored in a **Qdrant vector database**.

- **Retrieval**:  
  Relevant passages are fetched from Qdrant using semantic search.

- **Generation**:  
  A local LLM ([Gemma3:4b](https://ollama.ai/library/gemma3)) is run through [Ollama](https://ollama.ai/) to generate grounded answers from retrieved context.

- **Evaluation (Bonus)**:  
  A `Recall@k` metric is included to check retrieval quality across the dataset, with a chart to visualize results.

---

## ⚙️ Tech Stack
- [Python](https://www.python.org/)
- [Hugging Face Datasets](https://huggingface.co/docs/datasets/index)
- [SentenceTransformers](https://www.sbert.net/)
- [Qdrant](https://qdrant.tech/)
- [Ollama](https://ollama.ai/) + [Gemma3:4b](https://ollama.ai/library/gemma3)
- [Matplotlib](https://matplotlib.org/) (for Recall@k visualization)

---

## 📂 Workflow
1. **Load PubMedQA dataset**  
2. **Embed passages** with SentenceTransformers  
3. **Store embeddings** in Qdrant (in-memory for demo)  
4. **Search** for relevant passages given a user question  
5. **Generate grounded answers** with Gemma3:4b via Ollama  
6. **Evaluate retrieval** with Recall@k  

---
