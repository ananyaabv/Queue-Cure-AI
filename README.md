# Queue Cure AI

**Tagline:** *Your Wait, Made Smarter.*

A multilingual, AI-powered clinic queue assistant combining a polished public landing website (**Plum Pulse** brand identity) with a real-time conversational chatbot backed by **FastAPI**, **PostgreSQL/SQLite**, **Socket.IO / WebSockets**, and the **Google Gemini API**.

> **Disclaimer:** Initial demonstrations use clearly labelled **simulated clinic data** (*Queue Cure Demo Clinic*). Queue Cure AI is **not** connected to a real hospital and does **not** provide medical diagnoses, prescriptions, or emergency medical advice.

---

## Project Status

- **Current Phase:** `Phase 0 — Planning and Repository Setup` (Completed locally; awaiting GitHub repository creation/push)
- **Next Phase:** `Phase 1 — Plum Pulse Landing Website`

---

## Core Principle

**Gemini handles natural-language conversation. The backend handles actual queue records, waiting-time calculations, permissions, and operational actions.** The AI assistant must never invent or fabricate queue data.

---

## Planned Architecture

- **Public Landing Website (`/`)** — Introduces Queue Cure AI, showcases problem/solution, features, live-style conversation preview, trust/accessibility details, FAQ, and redirects visitors directly to the chatbot.
- **Conversational Chatbot (`/chat`)** — Real-time, multilingual (English, Tamil, Hindi + Tamil-English transliteration) queue assistant with context retention, missed-token guidance, clinic information lookup, and live turn notifications.
- **Backend API (`/api/*`)** — FastAPI REST & WebSocket/Socket.IO service handling token tracking, waiting-time estimation, clinic info, conversation storage, Gemini orchestration, and a protected demo queue simulator.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) and [docs/ROADMAP.md](docs/ROADMAP.md) for full details.

---

## Plum Pulse Design System

| Role | Colour | Hex |
|---|---|---|
| Primary Brand | Midnight Plum | `#21152F` |
| Primary Accent / CTA | Electric Lilac | `#B99AFF` |
| Secondary Accent | Soft Peach | `#FFBFA3` |
| Main Background | Lavender Mist | `#F7F2FA` |
| Success Status | Fresh Mint | `#A8E6CF` |
| Surface | Pure White | `#FFFFFF` |
| Primary Text | Deep Ink | `#30263B` |
| Secondary Text | Muted Mauve | `#8E829A` |

Typography: **Plus Jakarta Sans** (headings) & **Inter** (body/UI).

---

## Folder Structure

```text
queue-cure-ai/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── styles/
│   ├── public/
│   └── .env.example
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── services/
│   │   └── database/
│   ├── tests/
│   └── .env.example
├── docs/
│   ├── ARCHITECTURE.md
│   └── ROADMAP.md
├── .env.example
├── .gitignore
├── CHANGELOG.md
└── README.md
```

---

## Technology Stack

- **Frontend:** React.js, Vite, JavaScript, Tailwind CSS, React Router, Lucide React, Socket.IO Client
- **Backend:** Python 3.11+, FastAPI, Pydantic, SQLAlchemy, Google Gemini API, Socket.IO / WebSockets, JWT auth where required
- **Database:** SQLite (local development) / Managed PostgreSQL (production)
- **Target Hosting:** Vercel (frontend), Render (backend), Managed PostgreSQL (database)

---

## Local Setup (Preview — Services Added in Phases 1–3)

1. Clone the repository once pushed to GitHub.
2. Copy environment variable templates:
   - `frontend/.env.example` → `frontend/.env`
   - `backend/.env.example` → `backend/.env`
3. Fill in `GEMINI_API_KEY` and `JWT_SECRET_KEY` in `backend/.env` (never commit `.env`).
4. Detailed frontend/backend run commands will be documented as Phases 1 and 3 are implemented.

---

## License & Demo Notice

Built as a full-stack demonstration project using fictional clinic data. Do not deploy with real patient records without appropriate healthcare compliance reviews.
