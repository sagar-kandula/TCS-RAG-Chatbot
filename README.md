# TCS Annual Report Chatbot using Generative AI and RAG

An AI-powered question-answering chatbot that helps users retrieve information from the TCS Annual Report using Retrieval-Augmented Generation (RAG).

## Project Overview

This project uses RAG to answer questions based on the TCS Annual Report. It retrieves relevant document sections using semantic similarity search and generates answers using a locally running Large Language Model (LLM).

## Technologies Used

- **Python** – Programming language
- **Jupyter Notebook** – Development environment
- **LangChain** – Document processing and RAG workflow
- **PyPDF** – PDF text extraction
- **Hugging Face** – Text embeddings
- **FAISS** – Vector database for similarity search
- **Ollama** – Local LLM execution
- **Llama 3.2 (1B)** – Language model

## Project Workflow

1. Load the TCS Annual Report PDF.
2. Extract text from PDF pages.
3. Split extracted text into smaller chunks.
4. Generate embeddings using Hugging Face.
5. Store document embeddings in FAISS.
6. Retrieve relevant chunks based on the user's question.
7. Pass the retrieved context to the Ollama LLM.
8. Generate an answer based on the retrieved information.

## Architecture

User Question → Embedding Model → FAISS Similarity Search → Relevant Context → Ollama LLM → Generated Answer

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/sagar-kandula/TCS-RAG-Chatbot.git
cd TCS-RAG-Chatbot
```

### 2. Install Required Packages

```bash
pip install pypdf langchain langchain-community langchain-text-splitters langchain-huggingface sentence-transformers faiss-cpu ollama flask
```

### 3. Install and Run Ollama

Download Ollama from:

https://ollama.com/

Pull the model:

```bash
ollama pull llama3.2:1b
```

### 4. Add the Annual Report PDF

Place your TCS Annual Report PDF in your local project folder.

Update the `pdf_path` variable in the notebook to match your PDF location.

### 5. Run the Notebook

Open `TCS_RAG_Chatbot.ipynb` in Jupyter Notebook and execute the cells in order.

## Sample Questions

- What is the total revenue of TCS?
- What is the profit after tax of TCS?
- What are the services provided by TCS?
- How does TCS recognize revenue?

## Key Features

- PDF-based question answering
- Semantic search using FAISS
- Hugging Face sentence embeddings
- Local LLM integration using Ollama
- Context-based answer generation
- No OpenAI API key required

## Future Enhancements

- Flask REST API integration
- React frontend
- Chat history
- Improved document source citations

## Author

**Krupasagar**

GitHub: https://github.com/sagar-kandula

---

*This project was developed for learning and demonstrating Generative AI and Retrieval-Augmented Generation (RAG) concepts.*
