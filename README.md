# YouTube Transcript RAG Pipeline

A **Retrieval-Augmented Generation (RAG)** pipeline that allows you to **query YouTube video transcripts** using vector embeddings and language models.  

---

## 🔹 Features

- Fetch transcripts from YouTube using `youtube-transcript-api`.
- Split transcripts into manageable chunks for retrieval.
- Generate embeddings with Hugging Face `sentence-transformers`.
- Store embeddings and query them with **FAISS**.
- Retrieve relevant transcript chunks and answer questions with an LLM.
- Handles videos without transcripts gracefully.

---

## ⚙️ Installation

```bash
pip install -q langchain langchain-core langchain-huggingface langchain-community \
               faiss-cpu torch tiktoken python-dotenv youtube-transcript-api
```

---

## 🛠️ Tech Stack

- **Programming Language:** Python 3.8+
- **Machine Learning & NLP:** Hugging Face Transformers, Sentence Transformers, PyTorch
- **Vector Database:** FAISS
- **Frameworks & Libraries:** LangChain, LangChain-HuggingFace, LangChain-Community
- **APIs:** YouTube Transcript API
- **Environment & Tools:** Google Colab, Jupyter Notebook, Python-dotenv

### The link for the Video Used : https://www.youtube.com/watch?v=Gfr50f6ZBvo
