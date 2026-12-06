# AI Career Coach using Traditional RAG

An end-to-end AI-powered career assistance application that uses Retrieval-Augmented Generation (RAG) to analyze resumes against job descriptions and provide personalized career guidance.

## Features

- Upload resumes and job descriptions in `.txt`, `.pdf`, or `.docx` formats.
- Build a RAG index from both uploaded documents.
- Retrieve relevant context using semantic similarity search.
- Generate resume match summaries and skill gap analyses.
- Receive personalized resume improvement suggestions and project recommendations.
- Generate role-specific interview preparation questions.
- View retrieved document chunks and generate a complete career report.

## Tech Stack

| Technology | Purpose |
| --- | --- |
| Python | Core programming language |
| LangChain | RAG pipeline orchestration |
| Groq Chat Model | LLM-powered response generation |
| Hugging Face Embeddings | Text-to-vector conversion |
| ChromaDB | Vector storage and similarity search |
| Streamlit | Interactive web interface |

## RAG Architecture

```text
Resume + Job Description
          |
    Document Loading
          |
      Text Chunking
          |
   Hugging Face Embeddings
          |
     ChromaDB Storage
          |
     Query Embedding
          |
    Context Retrieval
          |
   Groq LLM Generation
          |
 Personalized Career Guidance
```

## How It Works

1. Upload a resume and a job description through the Streamlit interface.
2. Load and split the documents into smaller text chunks.
3. Convert the chunks into vector embeddings using Hugging Face embeddings.
4. Store the embeddings in ChromaDB.
5. Convert the user query into an embedding and retrieve relevant document chunks using similarity search.
6. Pass the retrieved context and query to the Groq chat model.
7. Generate personalized career insights based on the retrieved context.

## Installation and Setup

### 1. Create a virtual environment

```bash
python -m venv venv
```

### 2. Activate the virtual environment

**Windows PowerShell:**

```powershell
.\venv\Scripts\Activate.ps1
```

**macOS/Linux:**

```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure the Groq API key

Create a `.env` file in the project root and add your API key:

```env
GROQ_API_KEY=your_groq_api_key_here
```

Keep your API key private and add `.env` to your `.gitignore` file.

### 5. Run the application

```bash
streamlit run app.py
```

## Application Usage

1. Upload your resume and target job description.
2. Build the RAG index.
3. Generate a resume match summary, skill gap analysis, improvement suggestions, project recommendations, or interview questions.
4. Review the retrieved context and complete career report.

## Sample Files

Sample resumes and job descriptions are available in the `data/` folder for testing the application.

## Requirements

Python 3.10, 3.11, or 3.12 is recommended. Install the project dependencies using `requirements.txt`.

## Limitations

AI-generated career guidance may not always be accurate or complete. Review the recommendations before applying them to your resume or job applications. Avoid uploading confidential documents without understanding how they are processed by the application and its external services.
