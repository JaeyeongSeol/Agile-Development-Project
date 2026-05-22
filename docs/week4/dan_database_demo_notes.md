# Week 4 Database Demo Notes - Dan Shakya

## Goal

Show that DAN stores user context locally and can reset cleanly between demo users.

## Database files

- Main backend database module: `backend/app/database.py`
- SQLite file location at runtime: `backend/data/dan.db`
- Schema support file: `backend/db/schema.sql`

## Tables used in the final app

- `notes`: saved manual notes and imported context
- `tasks`: tasks created manually or from approved AI suggestions
- `ai_suggestions`: generated summaries, rewrites, and draft task suggestions
- `uploads`: imported text, files, or audio metadata
- `transcripts`: text extracted from uploads or recordings
- `notes_fts`: optional full-text search table when SQLite FTS5 is available

## Demo path

1. Use Clear Mind before the demo.
2. Create a note and save it.
3. Run AI actions so `ai_suggestions` is populated.
4. Approve one task so `tasks.source_ai_suggestion_id` is connected.
5. Import text or a small file to show an upload can become a note.
6. Use Ask DAN to show local note search.

## What to say

- The app is local-first. Data is stored in SQLite.
- Foreign keys connect suggestions and tasks back to source notes where possible.
- Clear Mind removes notes, tasks, suggestions, uploads, and transcripts so each demo starts fresh.
- Search uses FTS5 when available and falls back to simple LIKE matching when FTS5 is unavailable.

## Final checks

- Backend starts without database errors.
- Clear Mind resets counts.
- Creating a note persists after refresh.
- AI suggestions can be listed.
- Approved suggestions create tasks.
- Ask DAN can find saved note context.
