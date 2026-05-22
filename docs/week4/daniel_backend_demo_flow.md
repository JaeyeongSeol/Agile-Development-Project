# Week 4 Backend Demo Flow - Daniel McLean

## Goal

Show that FastAPI connects the React frontend, SQLite storage, uploads, and AI services into one working app.

## Key backend file

`backend/app/main.py`

## Important routes

- `GET /health`
- `POST /api/system/clear-mind`
- `GET/POST/PUT/DELETE /api/notes`
- `GET/POST/PUT/DELETE /api/tasks`
- `GET /api/ai/actions`
- `POST /api/ai/actions/run`
- `POST /api/ai/summarize`
- `POST /api/ai/extract-actions`
- `POST /api/ai/rewrite`
- `POST /api/ai/ask`
- `GET /api/ai/suggestions`
- `POST /api/ai/suggestions/{id}/approve`
- `POST /api/uploads/text`
- `POST /api/uploads/file`
- `POST /api/uploads/audio`

## Demo path

1. Start the backend with Uvicorn.
2. Check `/health`.
3. Create a note through the frontend.
4. Run one AI action.
5. Show that suggestions are saved and can be approved.
6. Import text or a file.
7. Use Clear Mind to reset the app.

## What to say

- FastAPI validates request payloads with Pydantic models.
- Routes call database functions and AI service functions instead of mixing all logic in the frontend.
- AI task suggestions stay in draft status until a user approves them.
- Upload routes convert text, files, and audio into saved local context.
- CORS allows the Vite frontend at `127.0.0.1:5173` or `localhost:5173`.

## Final checks

- `pytest` passes in the backend.
- `/health` returns status `ok`.
- Notes CRUD works.
- Tasks CRUD works.
- AI routes return useful JSON.
- Upload routes handle supported files cleanly.
