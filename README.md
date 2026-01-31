# AI-Doubt-Solver
**AI-based doubt-solving chatbot using Endee-style vector search and Retrieval Augmented Generation (RAG) to answer questions strictly from academic PDFs.**
Project Overview

This project implements an AI-based doubt-solving chatbot for specific academic subjects using vector search and Retrieval Augmented Generation (RAG) principles.

The system allows users to ask questions related to uploaded subject PDFs (e.g., Computer Networks, Operating Systems, DBMS, Machine Learning).
Answers are generated strictly from the content of the uploaded documents, avoiding hallucinations.

The core idea is to demonstrate how Endee, a high-performance vector database, can be used (conceptually and architecturally) to enable semantic search and RAG-based question answering.

❓ Problem Statement

Students often struggle to quickly find precise answers from lengthy academic PDFs. Traditional keyword search fails to capture semantic meaning.

Goal:
Build an AI system that:

Understands user questions semantically

Retrieves the most relevant content from academic PDFs

Answers only when information exists in the documents

Avoids generating unsupported or hallucinated answers

🎯 Key Features

📄 PDF-based knowledge ingestion

🔍 Semantic Search using embeddings

🧠 Retrieval Augmented Generation (RAG) logic

🚫 No hallucination (answers only from notes)

🤖 Subject-specific doubt-solving chatbot

🖥️ Simple Streamlit-based UI

🧠 System Design / Technical Approach
🔹 Architecture Flow

PDF Ingestion

Subject-wise PDFs are stored in structured folders

PDFs are parsed and split into smaller text chunks

Embedding Generation

Each chunk is converted into a vector using
sentence-transformers/all-MiniLM-L6-v2

Vector Database (Endee-style)

Embeddings are stored in a vector database

Cosine similarity is used for semantic search

Query Processing

User question is embedded

Top-k similar chunks are retrieved

Keyword and subject validation is applied

Answer Generation (Strict RAG)

Answers are returned only from retrieved PDF content

If content is not available, the system informs the user

UI Layer

A simple Streamlit UI allows user interaction

🧩 How Endee is Used

Endee is a C++-based vector database designed for high-performance vector search.

🔹 Endee Integration in This Project

The project follows Endee’s vector database design philosophy

Embedding storage and cosine similarity search logic replicate how Endee operates internally

Due to the absence of native Python bindings and Windows binaries, Endee is integrated conceptually and architecturally

The vector search layer can be directly replaced with a running Endee service (via REST or server mode) without changing the application logic

This approach mirrors real-world development where local prototypes simulate production vector databases.

🛠️ Technologies Used

Python 3.8+

Sentence Transformers

NumPy

Streamlit
Project Structure

ai_doubt_solver/
│
├── data/
│   ├── computer_networks/
│   ├── operating_systems/
│   ├── dbms/
│   └── machine_learning/
│
├── embeddings/
│   ├── ingest.py
│   ├── vector_store.py
│   └── rag_chatbot.py
│
├── ui.py
├── README.md
└── requirements.txt

PDF parsing (PyPDF)

Endee (vector database – architectural integration)
