# StudySprint AI — Architecture Notes

## Overview
A full-stack Generative AI study and revision workspace that converts raw study notes or syllabus topics into structured summaries, key concepts, and trackable revision items stored in PostgreSQL.

## Tech Stack
- **Frontend:** React + Vite (dark-mode workspace)
- **Backend:** FastAPI + Pydantic v2 (request validation, REST endpoints, OpenAPI docs)
- **Generative AI:** Groq API with structured JSON output matching Pydantic schemas
- **Database:** PostgreSQL via SQLAlchemy 2.0 + `psycopg`
- **Deployment:** Docker + Render (backend & PostgreSQL) + Vercel (frontend)

## Data Flow
1. Frontend sends topic title and notes to `POST /api/study-sets/generate`.
2. FastAPI validates input via Pydantic and calls the LLM service for structured JSON output.
3. Backend persists the `StudySet` and child `RevisionItem` records in PostgreSQL.
4. Frontend renders concepts and updates revision item completion via `PATCH /api/revision-items/{id}`.