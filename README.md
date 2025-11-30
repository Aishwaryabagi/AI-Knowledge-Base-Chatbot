# 📚 AI Knowledge Base Chatbot (RAG + FastAPI + LangChain + FAISS + Streamlit)

An AI-powered **multi-user Document Chatbot** built using a full Retrieval-Augmented Generation (RAG) pipeline.  
Users can upload or browse preloaded PDFs/TXT files, ask questions, and get smart answers using **LangChain**, **FAISS**, **Transformers**, and **Google Gemini**.

This project includes:
- Backend (FastAPI)
- Frontend (Streamlit)
- Vector DB (FAISS)
- PostgreSQL database with user-wise chat history
- RAG pipeline with LangChain
- HuggingFace embeddings
- Google Gemini LLM API



🧪 Tech Stack

-Backend-- API	FastAPI
-Frontend--	Streamlit
-LLM--	Google Gemini
-Embeddings--	HuggingFace Transformers
-RAG	--LangChain
-Vector-- DB	FAISS
-Database---	PostgreSQL
-Auth--	Simple username-based
-Deployment-- Render

## ✨ Features

### 🚀 AI / RAG Features
- Load PDFs & text files from a knowledge base
- Chunk documents into small pieces
- Generate embeddings using **sentence-transformers**
- Store embeddings in **FAISS vector database**
- Retrieve relevant chunks using similarity search
- Generate answers using **Google Gemini**
- Uses LangChain’s Retrieval Chain & StuffDocuments chain

### 👥 User Features
- Login / Signup system
- User-wise chat history stored in PostgreSQL
- Multi-session support
- Persistent conversations

### 🧠 Backend
- FastAPI for API endpoints
- Secure .env support (API keys & DB URL)
- Models for user accounts, queries, answers

### 🎨 Frontend
- Streamlit UI for chat interface
- Automatic conversation loading
- Real-time LLM responses with typing display

---

## 📂 Folder Structure

