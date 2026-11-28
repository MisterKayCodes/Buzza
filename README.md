# Buzza

**A real-time multiplayer trivia & buzzer game built with FastAPI WebSockets, Async SQLAlchemy, and React (Vite).**

---

## Overview

**Buzza** is a low-latency multiplayer game where players join live rooms, buzz in to answer questions in real time, and compete on synchronized room state. It demonstrates bi-directional WebSocket communication, server-side timer & lock management, and responsive React UI updates.

---

## Architecture

```text
┌──────────────────────┐       WebSockets (JSON)       ┌───────────────────────────┐
│   React Frontend     │◀─────────────────────────────▶│   FastAPI Backend         │
│   (frontend/ - Vite) │       REST API (Setup)        │   (backend/app/)          │
└──────────────────────┘                               └─────────────┬─────────────┘
                                                                     │
                                                                     ▼
                                                       ┌───────────────────────────┐
                                                       │   SQLite (aiosqlite)      │
                                                       │   SQLAlchemy 2.0 + Alembic│
                                                       └───────────────────────────┘
```

### Tech Stack
* **Backend:** Python, FastAPI, Uvicorn, WebSockets (`websockets`), Async SQLAlchemy 2.0 (`aiosqlite`), Alembic, Pydantic
* **Frontend:** React, Vite (`frontend/`)
* **Database:** SQLite (`buzza.db`) with Alembic migrations

---

## Key Engineering Highlights

* **Real-Time Room Synchronization:** Broadcasts player joins, buzz events, timers, and answer outcomes across all connected clients in a room.
* **Server-Side Concurrency & State:** Handles buzz-in race conditions, timer cancellation, and round transitions on the backend.
* **Async Database Layer:** Uses `aiosqlite` and SQLAlchemy 2.0 async sessions so database reads/writes never block WebSocket event loops.

---

## Local Setup

### 1. Backend
```bash
git clone https://github.com/MisterKayCodes/Buzza.git
cd Buzza/backend

python -m venv venv
# Windows: venv\Scripts\activate
# Linux/macOS: source venv/bin/activate

pip install -r requirements.txt
uvicorn app.main:app --reload
```

### 2. Frontend
```bash
cd Buzza/frontend
npm install
npm run dev
```

---

## License

MIT License
