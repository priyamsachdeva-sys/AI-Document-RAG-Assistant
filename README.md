# AI Document RAG Assistant

An AI-powered document question-answering system built using **Retrieval-Augmented Generation (RAG)**. The system processes PDF documents, converts their content into vector embeddings, retrieves relevant information using semantic search, and generates context-aware responses using a Large Language Model.

## Overview

Large Language Models can generate useful responses, but they may not have access to information contained in private or custom documents.

This project addresses that problem using a **Retrieval-Augmented Generation (RAG)** pipeline.

The system:

1. Loads PDF documents.
2. Extracts and processes text.
3. Splits documents into smaller chunks.
4. Converts chunks into vector embeddings.
5. Stores embeddings in a vector database.
6. Retrieves the most relevant document chunks for a user query.
7. Sends the retrieved context along with the query to an LLM.
8. Generates a context-aware response.

## Architecture

```text
                    ┌──────────────────┐
                    │   PDF Documents  │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │ Document Loader  │
                    │ PyPDF / PyMuPDF  │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │  Text Chunking   │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │ Embedding Model  │
                    │SentenceTransformers│
                    └────────┬─────────┘
                             │
                             ▼
              ┌────────────────────────────┐
              │       Vector Store         │
              │     FAISS / ChromaDB       │
              └──────────────┬─────────────┘
                             │
                             │ User Query
                             │
                             ▼
                    ┌──────────────────┐
                    │ Semantic Search  │
                    │    Retrieval     │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │ Relevant Context │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │      OpenAI      │
                    │       LLM        │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │ Context-Aware    │
                    │     Response     │
                    └──────────────────┘
```

## Tech Stack

* **Python**
* **LangChain**
* **OpenAI**
* **Sentence Transformers**
* **FAISS**
* **ChromaDB**
* **PyPDF**
* **PyMuPDF**
* **python-dotenv**

## Project Structure

```text
AI-Document-RAG-Assistant/
│
├── data/
│   └── Documents used for retrieval
│
├── notebook/
│   └── RAG experimentation and development notebooks
│
├── src/
│   └── rag_project/
│       └── Core RAG implementation
│
├── .gitignore
├── .python-version
├── pyproject.toml
├── requirements.txt
├── uv.lock
└── README.md
```

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/priyamsachdeva-sys/AI-Document-RAG-Assistant.git
```

### 2. Navigate to the project directory

```bash
cd AI-Document-RAG-Assistant
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

Activate the environment.

**Windows**

```bash
venv\Scripts\activate
```

**macOS/Linux**

```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

## Environment Variables

Create a `.env` file in the project root.

```env
OPENAI_API_KEY=your_openai_api_key
```

Do not commit your `.env` file or API key to GitHub.

## How It Works

### Step 1: Document Loading

PDF documents are loaded using PDF processing libraries such as PyPDF or PyMuPDF.

### Step 2: Text Chunking

The extracted document text is divided into smaller chunks to improve retrieval efficiency and provide focused context to the language model.

### Step 3: Embedding Generation

Each text chunk is converted into a numerical vector representation using Sentence Transformers.

```text
Document Chunk
      │
      ▼
Sentence Transformer
      │
      ▼
Vector Embedding
```

### Step 4: Vector Storage

The generated embeddings are stored in a vector database such as FAISS or ChromaDB.

### Step 5: Semantic Retrieval

When a user asks a question, the query is converted into an embedding.

The system searches the vector database to identify the most semantically relevant document chunks.

### Step 6: Response Generation

The retrieved context and user query are passed to an OpenAI-powered language model to generate a context-aware response.

```text
User Question
      +
Retrieved Context
      │
      ▼
      LLM
      │
      ▼
Generated Answer
```

## Example Queries

The following are example questions that can be asked depending on the documents added to the knowledge base:

```text
What is the main topic of this document?
```

```text
Summarize the key points discussed in the document.
```

```text
What are the important findings mentioned in the document?
```

```text
Explain the concept discussed in section 3.
```

```text
What information does the document provide about [topic]?
```

```text
Compare the different approaches mentioned in the document.
```

## Example Workflow

```text
User:
What are the key findings mentioned in the document?

        ↓

Convert query into embedding

        ↓

Search FAISS / ChromaDB

        ↓

Retrieve most relevant document chunks

        ↓

Provide retrieved context to OpenAI LLM

        ↓

Assistant:
The key findings mentioned in the document are ...
```

## Key Features

* PDF document ingestion
* Text extraction and processing
* Document chunking
* Sentence Transformer embeddings
* Semantic similarity search
* FAISS vector indexing
* ChromaDB support
* Context-aware LLM responses
* Retrieval-Augmented Generation pipeline
* Environment variable management using python-dotenv

## Future Improvements

* [ ] Interactive Streamlit or web interface
* [ ] Support for multiple document uploads
* [ ] Source citations in generated responses
* [ ] Conversation memory
* [ ] RAG evaluation metrics
* [ ] Hybrid search
* [ ] Re-ranking of retrieved documents
* [ ] Support for additional document formats
* [ ] Docker deployment
* [ ] REST API using FastAPI

## Screenshots

### Document Processing

*Add a screenshot here showing document ingestion or indexing.*

```text
screenshots/document-processing.png
```

### Semantic Retrieval

*Add a screenshot showing the retrieved document chunks.*

```text
screenshots/retrieval.png
```

### Question Answering

*Add a screenshot showing a user query and generated response.*

```text
screenshots/question-answering.png
```

## Learning Outcomes

Through this project, I gained hands-on experience with:

* Retrieval-Augmented Generation
* Vector embeddings
* Semantic search
* Vector databases
* Document chunking strategies
* LangChain
* LLM integration
* Prompt context construction
* Building end-to-end document question-answering pipelines

## Author

**Priyam Sachdeva**

If you found this project useful, feel free to star the repository.
