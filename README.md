# RAG-based Document QA System 📄🤖

An AI-powered document question answering system built using Retrieval-Augmented Generation (RAG), LangChain, FAISS, HuggingFace Embeddings, Groq LLM, and Streamlit.

---

# 🚀 About the Project

The RAG-based Document QA System allows users to upload PDF documents and interact with them conversationally using natural language queries.

The system extracts text from uploaded PDFs, converts the content into semantic embeddings, stores them in a FAISS vector database, retrieves the most relevant chunks based on the user's query, and generates intelligent responses using a Large Language Model (LLM).

This project demonstrates the practical implementation of:
- Retrieval-Augmented Generation (RAG)
- Vector Databases
- Semantic Search
- Conversational AI
- LLM Integration

---

# 🧠 Tech Stack

- Python
- Streamlit
- LangChain
- FAISS Vector Database
- HuggingFace Embeddings
- Groq API (Llama 3.3 70B)
- PyPDF2

---

# ⚙️ Features

- 📂 Upload and process multiple PDF files
- 💬 Conversational question answering over documents
- 🧠 Context-aware responses using conversation memory
- 🔎 Semantic document retrieval using embeddings
- ⚡ Fast inference using Groq LLM API
- 🖥️ Interactive and clean Streamlit interface

---

# 🏗️ RAG Pipeline Architecture

```text
PDF Upload
   ↓
Text Extraction
   ↓
Text Chunking
   ↓
Embeddings Generation
   ↓
FAISS Vector Store
   ↓
Retriever
   ↓
Groq LLM
   ↓
Generated Response
```

---

# 📦 Installation

## 1. Clone the Repository

```bash
git clone https://github.com/yourusername/rag-document-qa-system.git
```

## 2. Navigate to the Project Directory

```bash
cd rag-document-qa-system
```

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

# 🔑 Environment Variables

Create a `.env` file in the root directory and add your Groq API key:

```env
GROQ_API_KEY=your_api_key_here
```

---

# ▶️ Running the Project

Start the Streamlit application:

```bash
streamlit run app.py
```

The application will open in your browser automatically.

---

# 📋 Usage

1. Upload one or more PDF documents
2. Click on the **Process** button
3. Ask questions related to the uploaded documents
4. Receive AI-generated answers based on document content

---

# 🧩 Project Structure

```text
├── app.py
├── htmlTemplates.py
├── requirements.txt
├── .env
├── .env.example
├── icon.png
└── README.md
```

---

# 💡 Example Use Cases

- Research paper analysis
- Academic document querying
- Resume/document understanding
- Technical documentation assistant
- Knowledge base chatbot

---

# 🔍 Key Concepts Used

## Retrieval-Augmented Generation (RAG)
RAG combines retrieval systems with Large Language Models to generate more accurate and context-aware responses.

## Vector Embeddings
Text chunks are converted into numerical vector representations using HuggingFace embedding models.

## FAISS
FAISS is used as a vector database for efficient similarity search and retrieval.

## Conversational Memory
ConversationBufferMemory helps maintain conversational context across multiple queries.

---

# 📜 Future Improvements

- Chat history persistence
- Source citation support
- PDF preview
- Authentication system
- Cloud deployment
- Multi-format document support

---

# 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push the branch
5. Open a pull request

---

# 📄 License

This project is licensed under the MIT License.

---

# 👨‍💻 Developed By

Rishav Kumar

AI/LLM Engineering Project focused on RAG-based conversational document intelligence.