# 🔗 Doclink.io

Doclink is an AI-powered document assistant I built to make interacting with large collections of documents simple and intuitive. It allows users to upload files, organize them into custom knowledge bases, and ask questions in natural language to retrieve relevant information across their entire document library.

The project was developed from the ground up with a strong focus on Retrieval-Augmented Generation (RAG), efficient document processing, and privacy. Every part of the system, from the backend architecture to the retrieval pipeline, was designed and implemented by me. The project is fully open source and available for anyone to use free of charge.

---

# ✨ Features

* 📊 **Custom Knowledge Bases** – Create and organize multiple document collections for different projects or topics.
* 📑 **Multi-Format Support** – Upload and analyze PDF, DOCX, XLSX, PPTX, TXT files, and web content.
* 🔍 **Natural Language Search** – Ask questions about your documents and receive accurate answers.
* 🧠 **Context-Aware Responses** – Understands relationships between multiple documents to provide comprehensive answers.
* 📌 **Source Citations** – Every response includes references to the original documents.
* 🌐 **Responsive Web Interface** – Accessible from desktop, tablet, and mobile devices.
* 🔒 **Secure Authentication** – Google authentication protects every user's document library.

---

# 🚀 Getting Started

1. Sign in using your Google account.
2. Create a knowledge base (folder).
3. Upload your documents.
4. Ask questions in natural language.
5. Review answers together with their document references.
6. Export and share your findings.

---

# 🛠️ Tech Stack

The goal of Doclink was to keep the architecture lean while building a production-ready RAG system from scratch rather than relying heavily on external frameworks.

## 🖥️ Frontend

* HTML
* CSS (Bootstrap 5)
* Vanilla JavaScript

## 🔧 Backend

* FastAPI
* PostgreSQL
* Redis

## 🧠 AI & RAG

* OpenAI API
* OpenAI Embeddings
* FAISS

## 📝 Document Processing

* PyMuPDF (Fitz)
* python-docx
* openpyxl
* Web scraping pipeline

---

# 🔍 RAG Architecture

Rather than relying on an external vector database, Doclink implements a custom Retrieval-Augmented Generation pipeline built around PostgreSQL and FAISS.

## Database Design

The system stores:

* User information
* Document metadata
* Document chunks
* Embeddings
* Folder organization
* Query history

Keeping everything inside PostgreSQL simplifies deployment while maintaining a single source of truth.

## Retrieval Pipeline

The complete retrieval process consists of:

1. **Document Processing**

   * Extract text from uploaded files.
   * Split documents into meaningful chunks.
   * Preserve structural information such as titles, paragraphs, and tables.

2. **Embedding Generation**

   * Generate embeddings using OpenAI's embedding models.
   * Store embeddings alongside document metadata.

3. **Semantic Retrieval**

   * Convert the user's query into an embedding.
   * Retrieve the most relevant chunks using FAISS similarity search.
   * Apply additional filtering based on user-selected documents and folders.

4. **Context Construction**

   * Rank retrieved chunks by semantic similarity.
   * Merge related sections.
   * Build an optimized context window for the language model.

5. **Answer Generation**

   * Pass the constructed context together with the original question to the language model.
   * Return a grounded response including citations to the original documents.

---

# 🔐 Security

Doclink includes multiple layers designed to protect user data.

* AES-GCM encryption for document contents.
* Secure authentication using Google OAuth.
* User-level document isolation.
* Content is decrypted only when required during retrieval.
* Original documents remain protected even if the database is compromised.

---

# 🏗️ Design Goals

The project was built around a few core principles:

* Simple architecture
* Fast document retrieval
* Low infrastructure costs
* Easy deployment
* Transparent RAG implementation
* Secure document storage
* High-quality grounded answers

Instead of hiding retrieval behind third-party services, the system exposes a clear and understandable RAG pipeline that can easily be extended and customized.

---

# 📚 Technologies Used

* FastAPI
* PostgreSQL
* Redis
* OpenAI
* FAISS
* PyMuPDF
* Bootstrap 5
* Vanilla JavaScript
* HTML
* CSS

---

# 📜 License

Doclink is released under the MIT License.
