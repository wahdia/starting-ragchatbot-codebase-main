# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the application

Always use `uv` for all dependency management and running commands — never use `pip` or `python` directly.

```bash
# Install dependencies
uv sync

# Add a new dependency
uv add <package>

# Start the server (from project root, using Git Bash or WSL on Windows)
./run.sh

# Or directly (works in PowerShell)
cd backend; uv run uvicorn app:app --reload --port 8000
```

Requires a `.env` file at the project root with `ANTHROPIC_API_KEY=...` (copy from `.env.example`).

App runs at `http://localhost:8000`. On startup it auto-ingests all `.txt`/`.pdf`/`.docx` files from `docs/` into ChromaDB.

## Architecture

This is a RAG chatbot with a FastAPI backend and a plain HTML/JS frontend served as static files from the same server.

**Request flow for a user query:**

1. `frontend/script.js` — `sendMessage()` POSTs `{query, session_id}` to `/api/query`
2. `backend/app.py` — `query_documents()` creates a session if needed, calls `RAGSystem.query()`
3. `backend/rag_system.py` — fetches conversation history, then calls `AIGenerator.generate_response()` with the `search_course_content` tool definition
4. `backend/ai_generator.py` — makes **two Claude API calls**: the first lets Claude decide whether to invoke the search tool; if it does, the tool result is appended and a second call generates the final answer
5. `backend/search_tools.py` — `CourseSearchTool.execute()` delegates to `VectorStore.search()`, which does semantic course-name resolution then chunk retrieval from ChromaDB
6. Sources are collected from the tool, session history is updated, and `{answer, sources, session_id}` is returned to the frontend

**Two ChromaDB collections** (in `backend/vector_store.py`):
- `course_catalog` — one document per course (title, instructor, link, lessons list as JSON string); used for fuzzy course-name resolution
- `course_content` — chunked lesson text with `course_title` and `lesson_number` metadata; used for semantic search

**Session state** is in-memory only (`backend/session_manager.py`). It stores the last `MAX_HISTORY=2` exchanges per session and passes them as plain text appended to the system prompt.

## Course document format

Files in `docs/` must follow this structure for `DocumentProcessor` to parse them correctly:

```
Course Title: <title>
Course Link: <url>
Course Instructor: <name>

Lesson 0: <lesson title>
Lesson Link: <url>
<lesson content...>

Lesson 1: <lesson title>
Lesson Link: <url>
<lesson content...>
```

The course title doubles as the unique ID in ChromaDB — duplicate titles are skipped on re-ingestion.

## Key configuration (`backend/config.py`)

| Setting | Value |
|---|---|
| Claude model | `claude-sonnet-4-20250514` |
| Embedding model | `all-MiniLM-L6-v2` (sentence-transformers) |
| Chunk size / overlap | 800 / 100 chars |
| Max search results | 5 |
| Conversation history | 2 exchanges |
| ChromaDB path | `backend/chroma_db/` |
