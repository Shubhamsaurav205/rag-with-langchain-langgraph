##
An End-to-End Retrieval-Augmented Generation (RAG) system built using LangChain, LangGraph, FAISS Vector Database, HuggingFace all-MiniLM-L6-v2 Embeddings, and Gemini LLM.

The project loads PDF documents, performs text chunking, generates vector embeddings, stores them in FAISS, retrieves relevant context through semantic search, and generates context-aware responses using Gemini. The workflow is orchestrated using LangGraph and LangChain Expression Language (LCEL).


## Features

- PDF Loading
- Text Splitting (RecursiveCharacterTextSplitter)
- HuggingFace Embeddings (all-MiniLM-L6-v2)
- FAISS Vector Database
- Semantic Retrieval
- LangChain Integration
- LangGraph Workflow
- Gemini LLM
- RAG Pipeline
- Context-Aware Question Answering

## Projects

### 1. RAG with LangChain and LangGraph
Developed an End-to-End Retrieval-Augmented Generation (RAG) system using LangChain, LangGraph, FAISS Vector Database, HuggingFace all-MiniLM-L6-v2 Embeddings, and Gemini LLM. Implemented PDF loading, text splitting, semantic retrieval, vector search, and context-aware response generation through a modular LangGraph workflow.

**Tech Stack:** LangChain, LangGraph, FAISS, Gemini LLM, HuggingFace Embeddings, Python

---

### 2. YouTube RAG Chatbot with LangGraph
Built an intelligent YouTube Chatbot that automatically extracts transcripts from YouTube videos, performs text preprocessing and chunking, generates embeddings using all-MiniLM-L6-v2, stores vectors in FAISS, and answers user questions using Retrieval-Augmented Generation (RAG). Implemented the complete workflow using LangGraph and Gemini LLM for context-aware question answering and video summarization.

**Tech Stack:** YouTube Transcript API, LangChain, LangGraph, FAISS, Gemini LLM, HuggingFace Embeddings, Python