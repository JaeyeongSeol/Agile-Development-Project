# Week 4 AI Demo Flow - Mateus

## Goal

Show that DAN can turn local user context into useful AI output without depending on a paid cloud AI API.

## Current AI stack

- Backend entry point: `backend/app/main.py`
- AI logic: `backend/app/ai_service.py`
- Local model host: Ollama at `DAN_OLLAMA_HOST`, default `http://127.0.0.1:11434`
- Primary model: `gemma4:e2b`
- Fallback model: `gemma3:1b`
- Safe fallback: deterministic mock mode when Ollama is unavailable or `DAN_AI_MODE=mock`

## Demo setup

1. Start the backend.
2. Start the React frontend.
3. Open the app and use Clear Mind so the demo starts with fresh local data.
4. Confirm `/health` reports the AI model settings.

## Recommended demo note

Title:

`Final presentation prep`

Content:

`We need to finish the DAN final demo, test the backend routes, polish the React screens, prepare screenshots, and make sure everyone knows their speaking part by Friday. The AI should summarize the plan, extract useful tasks, and help us decide what to do next.`

## Live demo path

1. Create or load the demo note.
2. Save the note.
3. Run Summary.
4. Run Extract tasks.
5. Go to AI suggestions and approve one useful task.
6. Open Tasks and show that the approved AI suggestion became a real task.
7. Ask DAN: `What should we do next?`
8. Explain that Ask DAN only answers from saved local notes.

## What to say

- DAN keeps user context local in SQLite.
- The frontend does not call the model directly. It asks FastAPI.
- FastAPI builds a focused prompt in `ai_service.py`.
- Ollama/Gemma returns the model output when available.
- If the local model fails during the demo, DAN still works in fallback mode, so the app is demo-safe.
- AI suggestions do not become tasks automatically. The user approves or dismisses them.

## Final checks

- Summary returns readable text.
- Extract tasks returns draft task suggestions.
- Approve creates a task.
- Ask DAN answers from the saved note.
- Fallback mode is ready if Ollama is unavailable.
