# AI Agent Todo Manager

A full-stack AI-powered Todo Manager application that uses natural language processing to manage tasks. Built with React, FastAPI, LangGraph, and Groq LLM.

## 🌟 Features

- **Natural Language Task Management**: Create, read, update, and delete todos using conversational language
- **Real-time Streaming**: Responses stream token-by-token via WebSocket
- **Semantic Search (RAG)**: Find todos using meaning-based queries
- **Modern UI**: Clean, responsive React frontend with real-time updates

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Frontend (React)                        │
│  ┌──────────────────┐  ┌──────────────────────────────────────┐ │
│  │   Chat Component │  │         TodoList Component           │ │
│  │   - User Input   │  │         - Real-time updates          │ │
│  │   - Streaming    │  │         - Display todos              │ │
│  └────────┬─────────┘  └──────────────────────────────────────┘ │
│           │ WebSocket                                           │
└───────────┼─────────────────────────────────────────────────────┘
            │
            ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Backend (FastAPI)                          │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                   WebSocket Endpoint                      │   │
│  │                     /ws/chat                              │   │
│  └────────────────────────┬─────────────────────────────────┘   │
│                           │                                      │
│  ┌────────────────────────▼─────────────────────────────────┐   │
│  │                   LangGraph Agent                         │   │
│  │  ┌─────────────────────────────────────────────────────┐ │   │
│  │  │              Agent Reasoning Node                    │ │   │
│  │  │         (1st LLM Call - Intent & Tool Selection)     │ │   │
│  │  └───────────────────────┬─────────────────────────────┘ │   │
│  │                          │                                │   │
│  │            ┌─────────────┼─────────────┐                  │   │
│  │            ▼             ▼             ▼                  │   │
│  │  ┌──────────────┐ ┌────────────┐ ┌────────────────────┐  │   │
│  │  │  CRUD Tools  │ │ RAG Search │ │  Direct Response   │  │   │
│  │  │ (1 LLM call) │ │            │ │   (1 LLM call)     │  │   │
│  │  └──────────────┘ └─────┬──────┘ └────────────────────┘  │   │
│  │                         │                                 │   │
│  │                         ▼                                 │   │
│  │                ┌────────────────┐                         │   │
│  │                │ RAG Synthesis  │                         │   │
│  │                │ (2nd LLM call) │                         │   │
│  │                └────────────────┘                         │   │
│  └───────────────────────────────────────────────────────────┘   │
│                                                                   │
│  ┌───────────────┐  ┌─────────────────────────────────────────┐  │
│  │  PostgreSQL   │  │            ChromaDB (RAG)               │  │
│  │  (Todo CRUD)  │  │         (Semantic Search)               │  │
│  └───────────────┘  └─────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────────┘
```

### LLM Call Rules

| Operation | LLM Calls | Flow |
|-----------|-----------|------|
| CRUD (Create/Read/Update/Delete) | **1** | Agent → Tool → Response |
| General Questions | **1** | Agent → Direct Response |
| Semantic Search (RAG) | **2** | Agent → RAG Tool → Synthesis LLM → Response |

## 📁 Project Structure

```
todo_app/
├── backend/
│   ├── app/
│   │   ├── agent/
│   │   │   ├── __init__.py
│   │   │   ├── graph.py       # LangGraph workflow
│   │   │   ├── tools.py       # CRUD tools
│   │   │   └── rag.py         # Semantic search
│   │   ├── models/
│   │   │   ├── __init__.py
│   │   │   └── todo.py        # SQLAlchemy model
│   │   ├── routers/
│   │   │   ├── __init__.py
│   │   │   ├── websocket.py   # WebSocket endpoint
│   │   │   └── todos.py       # REST API
│   │   ├── __init__.py
│   │   ├── config.py          # Settings
│   │   ├── database.py        # DB connection
│   │   └── schemas.py         # Pydantic schemas
│   ├── main.py                # FastAPI app
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Chat.jsx
│   │   │   ├── ChatInput.jsx
│   │   │   ├── ChatMessage.jsx
│   │   │   ├── TodoList.jsx
│   │   │   └── *.css
│   │   ├── hooks/
│   │   │   └── useWebSocket.js
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── main.jsx
│   │   └── index.css
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
└── README.md
```

## 🚀 Setup Instructions

### Prerequisites

- Python 3.10+
- Node.js 18+
- PostgreSQL 14+
- Groq API Key ([Get one here](https://console.groq.com))

### Backend Setup

1. **Create and activate virtual environment:**
   ```bash
   cd backend
   python -m venv venv
   
   # Windows
   .\venv\Scripts\activate
   
   # macOS/Linux
   source venv/bin/activate
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up PostgreSQL:**
   ```sql
   -- Connect to PostgreSQL and create database
   CREATE DATABASE todo_agent_db;
   ```

4. **Configure environment:**
   ```bash
   # Copy example env file
   cp .env.example .env
   
   # Edit .env with your settings
   DATABASE_URL=postgresql://postgres:your_password@localhost:5432/todo_agent_db
   GROQ_API_KEY=your_groq_api_key_here
   ```

5. **Run the backend:**
   ```bash
   uvicorn main:app --reload --host 0.0.0.0 --port 8000
   ```

### Frontend Setup

1. **Install dependencies:**
   ```bash
   cd frontend
   npm install
   ```

2. **Start development server:**
   ```bash
   npm run dev
   ```

3. **Open in browser:**
   Navigate to `http://localhost:5173`

## 📝 Example Prompts

### CRUD Operations (1 LLM Call)

| Intent | Example Prompt |
|--------|----------------|
| **Create** | "Add a task to buy groceries" |
| **Create** | "Create a todo: Finish the project report by Friday" |
| **Read** | "Show all my todos" |
| **Read** | "What's on my list?" |
| **Update** | "Update todo 1 to include eggs" |
| **Update** | "Change the milk task to say 'Buy milk and bread'" |
| **Delete** | "Delete todo 3" |
| **Delete** | "Remove my last task" |

### Semantic/RAG Queries (2 LLM Calls)

| Intent | Example Prompt |
|--------|----------------|
| **Semantic Search** | "What tasks have I been postponing?" |
| **Semantic Search** | "Show todos related to exams" |
| **Analysis** | "Summarize my work tasks" |
| **Discovery** | "Find tasks about shopping" |
| **Temporal** | "What did I plan last weekend?" |

## 🔧 Configuration

### Backend Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `DATABASE_URL` | PostgreSQL connection string | `postgresql://postgres:password@localhost:5432/todo_agent_db` |
| `GROQ_API_KEY` | Groq API key for LLM | Required |
| `GROQ_MODEL` | Groq model to use | `llama-3.3-70b-versatile` |

### Supported Groq Models

- `llama-3.3-70b-versatile` (default, recommended)
- `llama-3.1-70b-versatile`
- `llama-3.1-8b-instant`
- `mixtral-8x7b-32768`

## 🧪 API Reference

### WebSocket Endpoint

**URL:** `ws://localhost:8000/ws/chat`

**Client → Server:**
```json
{
  "message": "Add a task to buy groceries"
}
```

**Server → Client (Streaming):**
```json
{"type": "thinking", "content": "Processing..."}
{"type": "token", "content": "I've "}
{"type": "token", "content": "created "}
{"type": "token", "content": "your "}
{"type": "token", "content": "todo! "}
{"type": "complete", "content": "I've created your todo!", "todos": [...]}
```

### REST API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/todos` | List all todos |
| GET | `/api/todos/{id}` | Get todo by ID |
| POST | `/api/todos` | Create todo |
| PUT | `/api/todos/{id}` | Update todo |
| DELETE | `/api/todos/{id}` | Delete todo |

## 🎯 Design Decisions

### Why LangGraph?

LangGraph provides a structured way to build AI agent workflows with:
- Clear state management
- Conditional routing between nodes
- Native streaming support
- Easy tool integration

### Why Single Agent?

Using one primary agent for reasoning and tool selection:
- Minimizes LLM calls
- Maintains context across conversation
- Simplifies debugging
- Reduces latency

### RAG Architecture

RAG is intentionally separate from CRUD:
- CRUD operations are deterministic (1 LLM call)
- Semantic queries need context retrieval (2 LLM calls)
- ChromaDB provides efficient vector search
- Results are synthesized with a second LLM call

## 🐛 Troubleshooting

### Common Issues

1. **WebSocket connection fails:**
   - Check if backend is running on port 8000
   - Verify CORS settings in `main.py`

2. **Database connection errors:**
   - Verify PostgreSQL is running
   - Check `DATABASE_URL` in `.env`

3. **LLM errors:**
   - Verify `GROQ_API_KEY` is set correctly
   - Check Groq API rate limits

4. **RAG not working:**
   - Ensure ChromaDB directory is writable
   - Check if todos exist in database

## 📄 License

MIT License - feel free to use this for your projects!

## 🙏 Acknowledgments

- [LangChain](https://langchain.com) - LLM framework
- [LangGraph](https://langchain-ai.github.io/langgraph/) - Agent orchestration
- [Groq](https://groq.com) - Fast LLM inference
- [FastAPI](https://fastapi.tiangolo.com) - Python web framework
- [React](https://react.dev) - Frontend library
