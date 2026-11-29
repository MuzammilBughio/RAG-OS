# OS Learning Assistant — RAG System

A simple **Retrieval-Augmented Generation (RAG)** system designed to make learning Operating Systems more interactive through practical, context-based AI answers.

The system allows you to use your own study materials by adding PDF files to the `data/` folder. It retrieves relevant information from those documents and passes the retrieved context along with your question to an LLM using **Ollama (Llama 3.2)** to generate an answer.

Instead of relying only on the LLM's pretrained knowledge, the system uses your own documents as its knowledge source.

---

## 🚀 Features

- **Custom PDF Documents:** Add your own PDF files to the `data/` folder and use them as your knowledge base.
- **Document Loading:** Extract text from PDF documents.
- **Text Splitting:** Divide documents into smaller chunks for efficient retrieval.
- **Embeddings:** Convert text chunks into numerical representations for semantic search.
- **Vector Database:** Store and search document embeddings.
- **Semantic Retrieval:** Retrieve relevant document chunks based on the user's query.
- **Prompt Engineering:** Combine the retrieved context and user query into a structured prompt.
- **LLM Integration:** Use Ollama with Llama 3.2 to generate context-aware responses.
- **Context-Based Answers:** Instruct the model to answer using the retrieved context and acknowledge when information is unavailable.

---

## 🧠 How RAG Works

The system follows a typical Retrieval-Augmented Generation pipeline.

```text
             PDF Documents
                   |
                   v
             Document Loading
                   |
                   v
              Text Splitting
                   |
                   v
                Embeddings
                   |
                   v
             Vector Database
                   |
                   |
             User Question
                   |
                   v
             Semantic Search
                   |
                   v
           Retrieve Relevant Chunks
                   |
                   v
           Context + User Query
                   |
                   v
             Prompt Generation
                   |
                   v
              Ollama LLM
              (Llama 3.2)
                   |
                   v
             Generated Answer
```

### Pipeline Explanation

**1. Document Ingestion**

PDF files are loaded and their text is extracted.

**2. Text Splitting**

The extracted text is divided into smaller chunks so that relevant information can be retrieved efficiently.

**3. Embeddings**

Each chunk is converted into a vector representation that captures its semantic meaning.

**4. Vector Storage**

The generated embeddings are stored in a vector database.

**5. Retrieval**

When a user asks a question, the retriever performs semantic search and returns the most relevant chunks.

**6. Prompt Generation**

The retrieved context and user query are combined into a prompt with instructions for the LLM.

**7. Response Generation**

Ollama runs Llama 3.2 to generate an answer using the provided context.

---

## 📂 Using Your Own PDF Files

One of the main features of this project is that you can create your own knowledge base.

You don't have to use only Operating Systems materials.

All installation commands, dependencies, model downloads, and implementation steps are provided inside the Jupyter Notebook.

Steps to Run

Clone this repository:

git clone https://github.com/MuzammilBughio/RAG-OS.git

Open the notebook in Google Colab or Jupyter Notebook.

Follow the notebook cells sequentially. All required installation and setup instructions are included.

Add your own PDF documents to the data/ folder.

Run the document processing, embedding, and retrieval steps to build your knowledge base.

Ask questions about your documents and get context-based answers generated using Ollama (Llama 3.2).

Note: Run the notebook from beginning to end, especially when using a fresh Colab runtime, to install dependencies, download the model, and initialize the RAG pipeline.

📂 Using Your Own Documents

You can customize the knowledge base by adding your own PDF files to the data/ folder.

For example:

RAG-OS/
│
├── data/
│   ├── operating_systems.pdf
│   ├── computer_networks.pdf
│   └── your_notes.pdf
│
├── your_notebook.ipynb
└── README.md

After adding your PDFs, follow the document ingestion and processing cells in the notebook to build your own knowledge base.

You can use this system with your own study materials, lecture notes, textbooks, and other PDF documents.

## 🛠️ Technologies Used

- **Python** — Core programming language
- **PDF Processing** — Document text extraction
- **Text Embeddings** — Semantic representation of text
- **Vector Database** — Vector storage and retrieval
- **Ollama** — Local LLM runtime
- **Llama 3.2** — Text generation model
- **Google Colab** — Development and experimentation environment

---

## 🎯 Project Objective

The main objective of this project was to understand and implement the complete RAG workflow practically.

Through this project, I explored:

- How documents are processed for RAG.
- How text chunking affects retrieval.
- How embeddings represent semantic meaning.
- How vector databases support similarity search.
- How retrieved context is passed to an LLM.
- How prompt engineering helps generate context-aware answers.
- How to integrate a locally running LLM using Ollama.

---

## 🔮 Future Improvements

- Add a conversational interface.
- Display source documents for generated answers.
- Support additional document formats.
- Implement chat history and conversational memory.
- Improve retrieval quality.
- Add document-level filtering.

---

## 👨‍💻 Author

**Muzammil Bughio**

GitHub: [@MuzammilBughio](https://github.com/MuzammilBughio)

Project Repository: [RAG-OS](https://github.com/MuzammilBughio/RAG-OS)

---

⭐ If you find this project useful, consider giving the repository a star!
