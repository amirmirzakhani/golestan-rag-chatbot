# 🎓 Golestan Bot: Persian RAG Chatbot

A Persian-language support assistant for the **Golestan** university system, built with Retrieval-Augmented Generation (RAG).

<div dir="rtl">

دستیار هوشمند فارسی برای پاسخ به سوالات دانشجویان درباره‌ی سامانه‌ی گلستان.

</div>

![Screenshot](assets/screenshot.png)

## Features
- Semantic search over a Golestan knowledge base (ChromaDB + multilingual embeddings)
- Follow-up questions understood through conversation history
- Streaming answers with the retrieved sources
- Right-to-left Persian chat interface (Gradio)

## How it works
```mermaid
flowchart LR
    Q[Question] --> C[Rewrite using history] --> R[Retrieve top 4 documents] --> L[LLM via Groq] --> A[Answer + sources]
```

## Tech stack
Python, LangChain, ChromaDB, `paraphrase-multilingual-MiniLM-L12-v2`, Groq (`qwen/qwen3.8-27b`), Gradio

## Getting started
1. Get an API key from [Groq](https://console.groq.com/).
2. Clone the repository and install the dependencies:
   ```bash
   pip install -r requirements.txt jupyter
   ```
3. Open `golestan_bot.ipynb` and run the cells in order. Enter your API key when asked.

The vector database (`chroma_db/`) is built automatically on the first run. Delete that folder after changing `golestan_kb.json`.

## Limitations
This is a student project, not an official Golestan service. Answers may be wrong, especially when the knowledge base does not cover the question, so verify important matters with your university.

## Authors
- امیرحسین میرزاخانی
- سارا نوروزی
