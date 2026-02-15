# 🧑‍💼 AI-Powered HR Policy Assistant (RAG Chatbot)

A Retrieval-Augmented Generation (RAG) chatbot that answers HR policy questions directly from a PDF document.

Built using:
- LangChain
- OpenAI Embeddings + GPT
- Chroma Vector Database
- Gradio UI

---

## 🚀 Features
- PDF ingestion & semantic chunking
- Meaning-based search with embeddings
- Policy-grounded answers (reduces hallucination)
- Interactive chat interface

---

## 🧠 Architecture

User Question → Embedding → Vector Search → Retrieved Context → GPT Answer

---

## ⚙️ Setup

Install dependencies:

```bash
pip install -r requirements.txt
