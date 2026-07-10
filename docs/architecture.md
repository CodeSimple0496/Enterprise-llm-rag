# Enterprise RAG System Architecture

## Project Structure

```text
enterprise-llm-rag/
│
├── backend/
├── frontend/
├── docs/
├── tests/
├── docker/
├── kubernetes/
├── README.md
├── .gitignore
└── requirements.txt
```

## System Architecture

```text
                      │
                React / Next.js
                      │
                 FastAPI Backend

      ┌────────────────────────────────┐
      │ Authentication (JWT)           │
      │ User Management                │
      │ Organization                   │
      │ Chat APIs                      │
      │ Upload APIs                    │
      └────────────────────────────────┘

          │               │
          │               │

 PostgreSQL          Redis Cache

          │               │
          └───────────────┐
                          │

                Celery Workers

                          │

          Document Processing Pipeline

      PDF
      DOCX
      PPT
      XLSX
      Images
      Emails
      Websites

                          │

               Text Cleaning

                          │

                 Smart Chunking

                          │

                  Embeddings

                          │

             Vector Database Layer

       FAISS
       Chroma
       Pinecone

                          │

                Retriever

                          │

                  LLM Layer

         OpenAI
         Ollama
         Claude
         Gemini

                          │

                 Final Response
```
