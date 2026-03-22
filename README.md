
DocuQuery is a Java-powered RAG system that enables AI-driven question answering from documents. It uses document ingestion, vector embeddings, and large language models (LLMs) to provide precise answers from large PDFs, Word files, or text documents.

This project demonstrates a production-ready RAG pipeline implemented entirely in Java, leveraging Spring AI, MongoDB Atlas, and Apache Tika.

**Features**
Document Parsing: Extracts content from PDFs, Word files, and text documents using Apache Tika.
Vector Embeddings & Storage: Converts document chunks into embeddings and stores them in MongoDBAtlasVectorStore for efficient retrieval.
Retrieval-Augmented Generation: Retrieves relevant document chunks based on query similarity and generates answers using an LLM via ChatClient.
Conversation Memory: Maintains context across multiple queries using MessageWindowChatMemory.
Metadata Filtering & Candidate Limiting: Supports filtering by document metadata and limits search candidates for faster, more accurate retrieval.

**Tech Stack**
Language: Java
Frameworks & Libraries: Spring Boot, Spring AI, Apache Tika
Database: MongoDB Atlas (Vector Store)
AI Components: Embedding Models, ChatClient (LLM)
