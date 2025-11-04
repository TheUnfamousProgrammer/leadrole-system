# 🧠 LeadRole System

**LeadRole System** is the backend orchestration engine powering the LeadRole AI filmmaking ecosystem.  
It handles **persona management**, **AI video generation**, **voice synthesis**, **face swapping**, **lip-syncing**, and **render delivery** — all coordinated through a distributed queue system.

---

## 🧭 Overview

LeadRole System is a **NextJS 14 App Router backend** with a **NextJS + Firestore + Redis** architecture.  
It exposes REST-style routes under `/app/api/*` for frontend (React Native / Flutter) clients and offloads heavy media generation to background workers.

> 🧩 Worker queues and vendors run asynchronously using **Redis**, **BullMQ**, and **Railway**.  
> 🧠 The system communicates with AI vendors including **Luma**, **Replicate**, **ElevenLabs**, and **Cloudinary**.

---

## ⚙️ Core Stack

| Layer         | Technologies                              |
| ------------- | ----------------------------------------- |
| Framework     | **NextJS 14 (App Router)**                |
| Language      | **TypeScript**                            |
| Database      | **Google Firestore (Firebase Admin SDK)** |
| Queue System  | **Redis (BullMQ)**                        |
| Job Runner    | **Railway / Node Worker**                 |
| Cloud Storage | **Cloudinary**                            |
| AI Vendors    | **Luma**, **Replicate**, **ElevenLabs**   |
| Auth          | **JWT‑based**                             |
| Deployment    | **Local or Dockerized**                   |
| License       | **MIT License © 2025 LeadRole**           |

---

## 🧩 Architecture

```text
Frontend (React Native / Flutter)
        │
        ▼
 ┌────────────────────────────┐
 │        LeadRole API        │
 │ (NextJS App Router /api/*)│
 └────────────────────────────┘
        │
        ▼
 ┌────────────────────────────┐
 │    Redis Job Queue (BullMQ)│
 └────────────────────────────┘
        │
        ▼
 ┌────────────────────────────┐
 │     Worker (Railway / Node)│
 │  Handles: Luma → Roop → TTS│
 │  → LipSync → Watermark     │
 └────────────────────────────┘
        │
        ▼
 ┌────────────────────────────┐
 │      Firestore Database    │
 │  Stores users, personas,   │
 │  and job state snapshots   │
 └────────────────────────────┘
```

---

## 🗂️ Project Structure

```
system/
 ├── app/
 │   ├── api/                     # All REST API routes
 │   │   ├── auth/                # Login / Signup
 │   │   ├── jobs/                # Job creation, list, resume
 │   │   ├── persona/             # Persona get / put
 │   │   ├── prompt/              # Prompt testing (internal)
 │   │   ├── redis/               # Redis health route
 │   │   ├── user/                # User retrieval
 │   │   └── watermark/           # Image watermark endpoint
 │   ├── globals.css
 │   ├── layout.tsx
 │   └── page.tsx
 │
 ├── src/
 │   ├── config/                  # Vendor configuration
 │   │   └── el_voicesJSon
 │   ├── lib/                     # Core logic (auth, JWT, firestore, redis)
 │   │   ├── auth.ts
 │   │   ├── authGuard.ts
 │   │   ├── firestore.ts
 │   │   ├── jwt.ts
 │   │   ├── narration.ts
 │   │   ├── promptBuilder.ts
 │   │   ├── redis.ts
 │   │   └── z.ts
 │   ├── middleware/              # Request middleware (idempotency, etc.)
 │   │   └── idempotency.ts
 │   └── services/                # External AI service adapters
 │       ├── cloudinary.ts
 │       ├── elevenlabs.ts
 │       ├── luma.ts
 │       ├── replicate.ts
 │       └── storage/
 │           ├── cloudinary-adapter.ts
 │           ├── index.ts
 │           └── types.ts
 │
 ├── worker/                      # Asynchronous job orchestrator
 │   └── src/
 │       ├── lib/
 │       │   ├── firestore.ts
 │       │   └── vendors.ts
 │       └── pipeline/
 │           └── steps/           # Each AI pipeline stage (Luma, Roop, etc.)
 │
 ├── scripts/                     # Utility scripts (Redis tests, etc.)
 │   └── test-redis.ts
 │
 ├── public/
 ├── packageJSon
 ├── .env.example
 ├── tsconfigJSon
 └── README.md
```

---

## 🔐 Authentication

- **Signup:** `/api/auth/signup`
- **Login:** `/api/auth/login`
- JWTs are issued and verified using `/src/lib/jwt.ts`
- Firestore stores user profiles and personas
- `authGuard.ts` protects sensitive API routes

---

## 🧠 Job Lifecycle

| Stage                | Description                              | External Service      |
| -------------------- | ---------------------------------------- | --------------------- |
| 🎬 `base_generation` | Luma generates initial cinematic video   | Luma API              |
| 🎭 `faceswap`        | Swaps persona face into video            | Replicate (Roop)      |
| 🎙️ `tts_generation`  | Creates AI voiceover                     | ElevenLabs            |
| 🔊 `lipsync`         | Syncs lips and expressions               | Replicate (LipSync‑2) |
| ✨ `watermarking`    | Applies watermark and branding           | Cloudinary            |
| ✅ `done`            | Final MP4 uploaded & job marked complete | Firestore             |

Each stage emits status updates persisted in Firestore and streamed to clients via polling.

---

## 📡 API Reference

| Endpoint                    | Method | Description                    |
| --------------------------- | ------ | ------------------------------ |
| `/api/auth/signup`          | POST   | Create new user                |
| `/api/auth/login`           | POST   | Authenticate user & issue JWT  |
| `/api/persona/get/[userId]` | GET    | Retrieve persona by user ID    |
| `/api/persona/put`          | POST   | Update or create persona       |
| `/api/jobs/create`          | POST   | Create a new production job    |
| `/api/jobs/list/[userId]`   | GET    | List user’s jobs               |
| `/api/jobs/[jobId]`         | GET    | Get job details                |
| `/api/jobs/resume`          | POST   | Resume interrupted job         |
| `/api/prompt/test`          | POST   | Test Luma prompt templates     |
| `/api/redis`                | GET    | Redis connection health check  |
| `/api/watermark`            | POST   | Apply watermark to image/video |
| `/api/health`               | GET    | Simple API health check        |

---

## ⚙️ Environment Variables

Example `.env` configuration:

```bash
REDIS_URL=redis://...
GOOGLE_APPLICATION_CREDENTIALS=/Users/Apple/...
FIREBASE_PROJECT_ID=...

LUMA_API_KEY=luma-...
MAX_LUMA_WAIT_MS=600000       # 10 minutes
LUMA_POLL_INTERVAL=15000      # 15 seconds

REPLICATE_API_TOKEN=r8_...
REPLICATE_WAIT_TIMEOUT_MS=900000  # 15 minutes
REPLICATE_VERIFY_POLLS=5
REPLICATE_VERIFY_INTERVAL_MS=2500 # 3 seconds

ELEVENLABS_API_KEY=sk_...

CLOUDINARY_CLOUD_NAME=...
CLOUDINARY_API_KEY=...
CLOUDINARY_API_SECRET=...
CLOUDINARY_UPLOAD_PRESET=lr...

NARRATION_STRICT_LIMIT=true

WATERMARK_ASSET_URL=https://imagedelivery.net/example
WATERMARK_SCALE=0.5
WATERMARK_PAD=32
WATERMARK_MIN_PX=96
WATERMARK_MAX_PX=320

JWT_SECRET=.....
```

---

## 🚀 Running Locally

```bash
# Install dependencies
npm install

# Run API server
npm run dev

# Run worker (job pipeline executor)
npm run worker:dev
```

> The API serves routes under `http://localhost:3000/api/*`  
> Worker listens to Redis for queued jobs and updates Firestore.

---

## 🤝 Linked Repositories

| Repo                                                                                    | Description                         |
| --------------------------------------------------------------------------------------- | ----------------------------------- |
| [LeadRole React Native](https://github.com/TheUnfamousProgrammer/leadrole-react-native) | Expo‑based mobile client            |
| [LeadRole Flutter](https://github.com/TheUnfamousProgrammer/leadrole-flutter)           | Flutter mobile client               |
| **LeadRole System** (this)                                                              | NextJS backend and job orchestrator |

---

## 🧑‍💻 Contributor

**Mouhib Amin** — [@TheUnfamousProgrammer](https://github.com/TheUnfamousProgrammer)

---

## 🪄 License

**MIT License © 2025 LeadRole**
