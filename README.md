cat > README.md << 'EOF'
# 🤖 AI RAG Assistant (Chat with PDF)

[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?logo=fastapi)](https://fastapi.tiangolo.com/)
[![Angular](https://img.shields.io/badge/Angular-16+-DD0031?logo=angular)](https://angular.io/)
[![ChromaDB](https://img.shields.io/badge/ChromaDB-0.5+-4C9A2A)](https://www.trychroma.com/)
[![OpenRouter](https://img.shields.io/badge/OpenRouter-GPT--4o--mini-FF8800)](https://openrouter.ai/)

Full-stack RAG application: upload PDFs → semantic search → chat with LLM.


## ✨ Features

- 📄 Upload PDF documents (multi-page, multi-doc)
- 🔍 Semantic search with ChromaDB + HuggingFace embeddings
- 💬 Chat with your documents using OpenRouter LLM
- ⚡ Streaming-ready FastAPI backend
- 🎨 Modern Angular frontend

## 🛠️ Tech Stack

| Layer       | Technology                          |
|-------------|-------------------------------------|
| Backend     | FastAPI, Python 3.11+               |
| Frontend    | Angular 16, TypeScript, Tailwind    |
| Vector DB   | ChromaDB (persistent)               |
| Embeddings  | sentence-transformers/all-MiniLM-L6-v2 |
| LLM         | OpenRouter (GPT-4o-mini)            |

## 📦 Setup

### 1. Backend (`rag_backend/`)
```bash
cd rag_backend
python -m venv venv
source venv/bin/activate  # or .\venv\Scripts\activate on Windows
pip install -r requirements.txt

# Create .env file
echo "OPENROUTER_API_KEY=your_key_here" > .env

# Run server
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```
### 2. Frontend (`ai-rag-frontend/`)
```bash
cd ai-rag-frontend

# Install dependencies
npm install

# Run development server
ng serve --open
```
## 📸 Demo

### Upload PDF Screen
![Upload PDF UI](docs/upload.png)

### Chat Interface
![Chat with PDF](docs/chat.png)
