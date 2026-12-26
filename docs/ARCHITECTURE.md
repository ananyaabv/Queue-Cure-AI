# Queue Cure AI — System Architecture

## 1. High-Level Overview

Queue Cure AI consists of two connected web experiences powered by a unified backend API and real-time event layer:

1. **Public Landing Website (`/`)** — Built with React + Vite + Tailwind CSS using the **Plum Pulse** design system. Introduces the platform and directs visitors to the chatbot using a single configurable variable (`VITE_CHATBOT_URL`).
2. **Queue Cure AI Chatbot (`/chat`)** — Publicly accessible conversational interface supporting English, Tamil, Hindi, and simple Tamil-English transliteration, backed by Gemini via FastAPI.
3. **FastAPI Backend & Real-Time Layer** — Manages authoritative clinic/token records, queue position and waiting-time calculations, conversation history, Gemini orchestration, and Socket.IO/WebSocket queue notifications.
4. **Persistent Database** — SQLite for local development, Managed PostgreSQL for production.

```text
Patient Browser (Chrome / Edge / Firefox / Mobile)
    │
    ├──► Landing Website (/) ──[VITE_CHATBOT_URL]──► Chatbot UI (/chat)
    │                                                   │
    │                                     REST (HTTPS)  │  WebSocket (Socket.IO)
    │                                                   ▼
    └──────────────────────────────────────────► FastAPI Backend
                                                   ├── Intent & Entity Extraction
                                                   ├── Queue Engine (authoritative)
                                                   ├── Safety & Privacy Guardrails
                                                   ├── Google Gemini API (server-side)
                                                   ├── Socket.IO / WS Event Emitter
                                                   └── SQLAlchemy ORM
                                                            ▼
                                                 PostgreSQL / SQLite DB
```

---

## 2. Core Architectural Principles

1. **Source of Truth:** Queue statuses, positions, waiting-time estimates, and clinic policies come exclusively from backend database records.
2. **AI Grounding:** Gemini is invoked strictly server-side with trusted backend context. It formats natural, empathetic, multilingual responses and never fabricates queue numbers, statuses, or medical advice.
3. **Medical Safety:** Queue Cure AI explicitly refuses medical diagnoses and medication recommendations, and directs apparent emergencies to clinic staff or emergency services immediately.
4. **Security by Default:**
   - `GEMINI_API_KEY` and `JWT_SECRET_KEY` live exclusively in backend environment variables.
   - Public chatbot loading requires no login; private patient details are never exposed for another patient's token.
   - Demo queue simulator endpoints require a protected simulator key / dev-only guard.
   - Restricted CORS origins, Pydantic input validation, and API rate limiting.

---

## 3. Data Model (Planned for Phase 3)

| Table | Purpose | Key Columns |
|---|---|---|
| `clinics` | Clinic metadata & policies | `id`, `name`, `code`, `address`, `timings_json`, `missed_token_policy`, `contact_placeholder`, `is_demo` |
| `departments` | Clinic departments | `id`, `clinic_id`, `name`, `code`, `avg_consult_minutes`, `is_active` |
| `doctors` | Doctor availability | `id`, `department_id`, `name`, `specialization`, `schedule_json`, `is_available` |
| `users` | Optional patient/staff accounts | `id`, `display_name`, `role`, `phone_hash`, `created_at` |
| `tokens` | Live patient tokens | `id`, `token_number`, `clinic_id`, `department_id`, `doctor_id`, `status`, `priority_level`, `issued_at`, `called_at`, `completed_at`, `updated_at` |
| `queue_events` | Audit trail for queue changes | `id`, `token_id`, `event_type`, `previous_status`, `new_status`, `payload_json`, `created_at` |
| `consultation_durations` | Historical duration samples | `id`, `department_id`, `doctor_id`, `duration_minutes`, `recorded_at` |
| `conversations` | Saved chat sessions | `id`, `session_owner_token`, `active_token_id`, `clinic_id`, `language`, `title`, `created_at`, `updated_at` |
| `messages` | Individual chat messages | `id`, `conversation_id`, `sender`, `content`, `intent`, `metadata_json`, `created_at` |
| `notification_preferences` | Per-session alert prefs | `id`, `conversation_id`, `token_id`, `alerts_enabled`, `preferred_language`, `updated_at` |

### Waiting-Time Calculation Formula
```text
patients_ahead = count(tokens in same clinic & department
                       with status in ('Waiting', 'Approaching')
                       and priority/sequence ahead of target token)

avg_duration = weighted average of recent consultation_durations
               (fallback: department.avg_consult_minutes)

if an active 'In Consultation' token exists:
    in_progress_adjustment = 0.5 * avg_duration
else:
    in_progress_adjustment = 0

estimated_minutes = patients_ahead * avg_duration + in_progress_adjustment
display_range = [floor_5(estimated_minutes * 0.85), ceil_5(estimated_minutes * 1.15)]
```

---

## 4. Gemini AI Processing Pipeline (Phase 4)

1. Receive `POST /api/chat` with `message`, `conversation_id`, and optional `language`.
2. Validate input and apply rate limit.
3. Run fast emergency / medical-safety / prompt-injection pre-checks.
4. Detect intent (`TOKEN_STATUS`, `WAIT_TIME`, `QUEUE_POSITION`, `MISSED_TOKEN`, `CLINIC_INFORMATION`, `LANGUAGE_CHANGE`, `GREETING`, `GENERAL_HELP`, `HUMAN_SUPPORT`, `OUT_OF_SCOPE`) and extract entities (`token_number`, `clinic_id`, language hints including Tamil-English transliteration).
5. Resolve missing context from the stored `conversation.active_token_id`.
6. Query authoritative backend services (DB records + waiting-time engine).
7. Build grounded system + context prompt for Gemini (`google-genai` / REST API).
8. Generate natural-language response in the requested language (`en`, `ta`, `hi`).
9. Validate response (ensure no invented token status/number; safe fallback on API error).
10. Persist user & assistant messages, return structured payload (`reply`, `token_summary`, `quick_replies`, `intent`, `timestamp`).

---

## 5. Real-Time Events (Phase 5)

Socket.IO / WebSocket events broadcast to subscribed token/department rooms:
- `queue_updated`
- `token_called`
- `token_completed`
- `token_skipped`
- `wait_time_updated`
- `priority_updated`

---

## 6. Deployment Topology (Phase 8)

- **Frontend (Landing + `/chat`):** Vercel (SPA rewrite rules so `/chat` resolves cleanly in any browser).
  - `VITE_API_BASE_URL` → Render backend URL
  - `VITE_SOCKET_URL` → Render WebSocket URL
  - `VITE_CHATBOT_URL` → Deployed public `/chat` URL
- **Backend:** Render Web Service (FastAPI + Uvicorn + Socket.IO ASGI).
  - `GEMINI_API_KEY`, `DATABASE_URL`, `JWT_SECRET_KEY`, `FRONTEND_ORIGIN`, `SIMULATOR_API_KEY`
- **Database:** Managed PostgreSQL (persistent storage).

---

## 7. API Surface Overview

- `GET /api/health`
- `POST /api/chat`
- `GET /api/chat/history/{conversation_id}`
- `DELETE /api/chat/history/{conversation_id}`
- `GET /api/tokens/{token_id}`
- `GET /api/tokens/{token_id}/position`
- `GET /api/tokens/{token_id}/wait-time`
- `GET /api/clinics`
- `GET /api/clinics/{clinic_id}`
- `GET /api/clinics/{clinic_id}/departments`
- `GET /api/clinics/{clinic_id}/information`
- `GET /api/notifications/preferences`
- `PUT /api/notifications/preferences`
- Protected simulator endpoints (`/api/simulator/*`) gated by `SIMULATOR_API_KEY` and disabled or restricted in public access.
