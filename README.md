# 📚 Chat With PDF — Gemini-Powered Document QA

A Streamlit application that allows users to upload PDF files, convert them into embeddings, store them in a FAISS vector database, and ask natural-language questions directly from the content.  
This project integrates **Google Gemini-Pro**, **Google Embeddings**, **FAISS**, and **LangChain** to deliver a smooth and intelligent PDF question-answering experience.

---

## 🚀 Features

- Upload multiple PDF files  
- Extract and process text from PDFs  
- Automatic text chunking for efficient retrieval  
- Vector embedding using **Google Generative AI Embeddings**  
- FAISS vector store for semantic search  
- Ask any question related to the uploaded PDFs  
- Gemini-Pro generates accurate answers strictly from context  
- Clean and simple Streamlit user interface  

---

## 🛠️ Tech Stack Overview

- **LLM:** Google Gemini-Pro  
- **Embeddings:** Google Generative AI (embedding-001)  
- **Vector Store:** FAISS  
- **Framework:** LangChain  
- **UI:** Streamlit  
- **Text Extractor:** PyPDF2  
- **Environment Management:** python-dotenv  

---

## 📦 Project Setup (High-Level)

1. Install all required Python packages  
2. Create a `.env` file with your **GOOGLE_API_KEY**  
3. Run the Streamlit application  
4. Upload one or more PDF documents  
5. Click **Submit & Process** to generate the FAISS index  
6. Enter your question and get context-aware answers  

---

## 📂 Folder Structure

- **app.py** — Main Streamlit application  
- **faiss_index/** — Folder storing FAISS vector DB (auto-generated)  
- **.env** — API key file  
- **requirements.txt** — Project dependencies  

---

## 🧠 How the App Works

- Extracts text from uploaded PDF files using PyPDF2  
- Splits text into overlapping chunks for improved retrieval accuracy  
- Creates vector embeddings using Google’s embedding model  
- Stores these embeddings inside a FAISS vector index  
- Uses similarity search to find the most relevant chunks  
- Passes these chunks + user question into a LangChain QA pipeline  
- Gemini-Pro generates a detailed answer based solely on PDF context  

---

## 📸 Use Cases

- Summarizing long PDF documents  
- Extracting key information from reports  
- Legal document or contract Q&A  
- Academic research assistance  
- Financial report analysis  

---

## 🔮 Future Enhancements

- Add PDF preview in sidebar  
- Add chat history  
- Allow storing multiple FAISS indexes  
- Enable cloud deployment  
- Add file-type support for DOCX and TXT  

---

## ⭐ Support This Project

If this project helps you, don’t forget to star the repository or share it with others!
