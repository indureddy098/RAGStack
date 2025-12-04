📅 AI Medical Assistant Chatbot — RAG-based Application

🧠 Project Overview

Medical Assistant AI is a Retrieval-Augmented Generation (RAG) chatbot for the medical domain.
Users can upload medical PDFs (notes, textbooks, reports), and the system retrieves the most relevant content before generating intelligent, context-aware answers using a Large Language Model (LLM).


🔄 Architecture Overview
User Input
   ↓
Query Embedding → Pinecone Vector DB ← Embedded Chunks ← Chunking ← PDF Loader
   ↓
Retrieved Documents
   ↓
RAG Chain (Groq + LangChain)
   ↓
LLM-generated Answer


For a detailed view, refer to the MedicalAssistant.pdf

📚 Features

Upload medical PDFs for intelligent querying

Extracts text and creates semantic chunks automatically

Embeds documents using Google/BGE embeddings

Stores vectors in Pinecone DB for efficient retrieval

Generates answers using Groq’s LLaMA3-70B via LangChain

Backend API built with FastAPI

🌐 Tech Stack
Component	Technology
LLM	Groq API (LLaMA3-70B)
Embeddings	Google Generative AI / BGE
Vector DB	Pinecone
Framework	LangChain
Backend	FastAPI
Deployment	Render