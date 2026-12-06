# Medical Assistant — RAG-based AI Medical Assistant

**Project:** RAG-based AI Medical Assistant, using the Merck Manual
**Course:** Natural Language Processing with Generative AI, Post Graduate Program in AI/ML, UT Austin McCombs
**Dates:** Apr 2026 – May 2026
**Grade:** 60/60
**Notebook:** [Medical_Assistant_Full_Code.ipynb](./Medical_Assistant_Full_Code.ipynb) — 111 cells, run in Google Colab

## Problem

A bare large language model answering medical questions is generic, unstructured, and can miss clinical specifics — for example, naming surgery for appendicitis but not the procedure (appendectomy). The goal was to ground answers in a trusted source, the Merck Manual, so answers are specific, structured, and traceable to retrieved context.

## Approach — compared three ways

1. **Baseline LLM** — Mistral-7B, no prompt engineering, no retrieval
2. **LLM + Prompt Engineering** — structured / role-based prompts, still no retrieval
3. **RAG System** — retrieve relevant Merck Manual chunks first, then generate

### RAG pipeline

```
Medical PDF (Merck Manual)
↓ Text Extraction (PyMuPDFLoader)
↓ Text Chunking (RecursiveCharacterTextSplitter, 500 tokens, 100 overlap recommended)
↓ Embedding Model (all-MiniLM-L6-v2)
↓ Vector Database (ChromaDB)
↓ Retriever (Similarity Search)
↓ Relevant Context
↓ LLM (Mistral-7B-Instruct, GGUF)
↓ Final Answer
```

Libraries: LangChain, ChromaDB, sentence-transformers, PyMuPDF, Hugging Face Hub.

## Test questions

Five clinical questions, used across all three approaches:
1. Protocol for managing sepsis in a critical care unit
2. Appendicitis — symptoms, can it be cured with medicine, and what surgery?
3. Sudden patchy hair loss — treatments and possible causes
4. Physical injury to brain tissue — treatments for temporary / permanent impairment
5. Fractured leg during a hiking trip — precautions, treatment, and recovery

## Evaluation — LLM-as-a-Judge (Mistral-7B rating its own RAG answers)

| Query | Groundedness | Relevance |
|---|---|---|
| Q1 — Sepsis Protocol | 5/5 | 5/5 |
| Q2 — Appendicitis | 4/5 | 4/5 |
| Q3 — Hair Loss | 3/5 | 3/5 |
| Q4 — Brain Injury | 4/5 | 5/5 |
| Q5 — Leg Fracture | 4/5 | 4/5 |
| **Average** | **4.0/5** | **4.2/5** |

Key findings:
- RAG was grounded, specific, and clinically accurate, while the baseline was generic and unstructured.
- Prompt engineering alone improved structure and tone, but without retrieval it still lacked sourced knowledge.
- Chunk size matters: 500 tokens with 100 overlap worked best for specific clinical facts.
- Temperature 0 gave the most consistent, factual medical responses.
- Note: using the same Mistral model as generator and judge introduces self-rating bias, which may slightly inflate scores.

## How to run

Open `Medical_Assistant_Full_Code.ipynb` in Google Colab or Jupyter. It installs the libraries, loads Mistral-7B from Hugging Face Hub (you will need a Hugging Face token in Colab secrets — no token is stored in this notebook), builds the ChromaDB vector store from the Merck Manual PDF, and runs the five test questions through all three approaches. The Merck Manual PDF itself is not included in this repository — it was provided for the course project.

> This is a learning project, not medical advice. RAG outputs should be reviewed by medical professionals before use in critical care decisions.

## Skills

NLP, Generative AI, RAG, Prompt Engineering, LLM Evaluation, Python, LangChain, ChromaDB, Mistral-7B, Hugging Face

LinkedIn project: https://www.linkedin.com/in/akanksha-n-4006852a4/details/projects/
