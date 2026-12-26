# Queue Cure AI — Development Roadmap

Each phase is built, tested, documented, committed, and pushed to GitHub before starting the next phase.

| Phase | Title | Branch | Commit Message | Status |
|---|---|---|---|---|
| 0 | Planning and Repository Setup | `main` | `chore: initialize Queue Cure AI project` | In Progress (local ready; push pending repo creation) |
| 1 | Landing Website (Plum Pulse) | `feat/phase-1-landing` | `feat: build Plum Pulse landing website` | Pending |
| 2 | Chatbot Frontend | `feat/phase-2-chatbot-ui` | `feat: build Queue Cure AI chatbot interface` | Pending |
| 3 | Backend and Database | `feat/phase-3-backend-db` | `feat: implement FastAPI backend and database` | Pending |
| 4 | Gemini AI Integration | `feat/phase-4-gemini-ai` | `feat: integrate Gemini AI with queue-aware chatbot` | Pending |
| 5 | Real-Time Queue Updates | `feat/phase-5-realtime` | `feat: add real-time queue tracking and notifications` | Pending |
| 6 | Multilingual Support (EN/TA/HI) | `feat/phase-6-multilingual` | `feat: add multilingual conversational support` | Pending |
| 7 | Security and Testing | `test/phase-7-security-qa` | `test: complete security validation and application testing` | Pending |
| 8 | Production Deployment | `deploy/phase-8-production` | `deploy: publish Queue Cure AI application` | Pending |
| 9 | Connect Landing to Deployed Chatbot | `feat/phase-9-connect-cta` | `feat: connect landing website to deployed chatbot` | Pending |
| 10 | Final Documentation and Release | `docs/phase-10-release` | `docs: finalize Queue Cure AI documentation and release` | Pending |

---

## Key Milestones & Verification Gates

- **Phase 0:** Environment verified, directory layout created, docs/env templates/gitignore in place, local commit created, GitHub remote configured and pushed.
- **Phase 1:** All 11 landing sections complete with Plum Pulse styling, responsive checks, zero console errors, functional CTAs.
- **Phase 2:** Full chatbot UI with sidebar, welcome screen, prompt cards, language selector, history UI, typing/error/loading states (clearly labelled mock mode until Phase 4).
- **Phase 3:** FastAPI + SQLAlchemy + SQLite/Postgres schema, seeded Queue Cure Demo Clinic (tokens A21–A26 across General Medicine, Pediatrics, Dermatology), verified wait-time/position calculations, Swagger docs.
- **Phase 4:** Server-side Gemini integration with intent detection, context memory, grounding validation, safety guardrails, and graceful fallback handling.
- **Phase 5:** Real-time Socket.IO/WebSocket queue events (`queue_updated`, `token_called`, `token_completed`, `token_skipped`, `wait_time_updated`, `priority_updated`) + protected demo simulator.
- **Phase 6:** English, Tamil, Hindi + Tamil-English transliteration with localized UI strings and quick replies.
- **Phase 7:** Unit, API, integration, WebSocket, safety, prompt-injection, mobile responsiveness, and security checks passing.
- **Phase 8:** Live public URLs deployed (Vercel + Render + Managed PostgreSQL) and verified in a clean browser.
- **Phase 9:** Every landing CTA uses `VITE_CHATBOT_URL` pointing to the real deployed chatbot URL and passes manual verification.
- **Phase 10:** Finalized README, CHANGELOG, screenshots, and verified release links.
