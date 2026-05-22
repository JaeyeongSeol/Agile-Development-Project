# Week 4 Frontend Demo Checklist - Benny Ma

## Goal

Show that the React app is polished enough for the final demo and clearly exposes the core DAN workflow.

## Frontend files

- App shell and UI logic: `frontend/DAN-react/src/App.jsx`
- Main styling: `frontend/DAN-react/src/styles.css`
- Build config: `frontend/DAN-react/vite.config.js`

## Main screens to demo

- Home dashboard
- Notes
- Tasks
- AI suggestions
- Ask DAN
- Capture
- Settings

## Demo path

1. Open the frontend.
2. Use Clear Mind.
3. Create a note.
4. Run selected AI actions from the note screen.
5. Review generated outputs and suggested tasks.
6. Approve one suggested task.
7. Ask DAN a question.
8. Open Settings to show the system map.

## What to say

- The UI is organized around the demo workflow: capture, summarize, review, approve, ask.
- The frontend talks to FastAPI through `VITE_API_BASE`, defaulting to `http://127.0.0.1:8000`.
- Users can see backend/AI status through the status pill.
- The app includes a guided tutorial for the main flow.
- AI suggestions stay separate until the user approves them.

## Final checks

- Frontend builds successfully.
- Buttons do not overlap on the demo screen size.
- Notes editor saves and reloads content.
- AI action cards run and show progress.
- Review screen shows generated outputs and task suggestions.
- Capture screen handles text import and file import.
