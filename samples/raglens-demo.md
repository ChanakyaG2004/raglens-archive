# RAGLens Demo Document

RAGLens is a RAG evaluation and observability platform. Its main goal is to help developers understand and debug retrieval-augmented generation systems.

Users upload text or Markdown documents. RAGLens splits them into overlapping chunks, creates embeddings, and stores those vectors in PostgreSQL with pgvector. When a user asks a question, the application retrieves the most relevant chunks and builds a grounded prompt for a language model.

Every question creates a persisted trace. A trace captures the user question, retrieved chunks, similarity scores, final prompt, generated answer, model, and timestamp. The React Trace Viewer makes this RAG pipeline inspectable.
