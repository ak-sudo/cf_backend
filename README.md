# CivicFlow

Civic issue reporting platform. Citizens report problems (potholes, garbage, leaks…), AI classifies them, a Super Admin routes uncertain reports to a department, department admins assign field workers, workers resolve with photo proof, and citizens earn EcoCoins.

| Part | Path | Stack |
|------|------|-------|
| Backend API | [backend/](backend/) | Node 24, Express, MongoDB, Redis/BullMQ, Firebase Admin, Cloudinary |
| AI service | [backend/ai-service/](backend/ai-service/) | Python (image analysis) |
| Frontend | [frontend/](frontend/) | React + Vite, Firebase Auth, axios |

---

## 1. Running locally

```bash
# Backend
cd backend
cp .env.example .env        # fill in values (see §2)
npm install
npm run dev                 # API on http://localhost:8080
npm run worker              # separate process: AI report-analysis queue worker
npm test

# Frontend
cd frontend
cp .env.example .env
npm install
npm run dev                 # http://localhost:5173
```

## 2. Environment variables

**Backend** (`backend/.env`): `NODE_ENV`, `PORT`, `MONGODB_URI`, `REDIS_URL`, `CORS_ORIGIN` (comma-separated list of allowed frontend origins), `RATE_LIMIT_*`, `CLOUDINARY_*`, `AI_SERVICE_URL`, `GEMMA_*`, `FIREBASE_PROJECT_ID` (must be the **same Firebase project the frontend signs in with**) and optionally `FIREBASE_SERVICE_ACCOUNT_JSON`. Set `NODE_ENV=production` on hosted deployments (e.g. Render).

**Frontend** (`frontend/.env`): `VITE_API_BASE_URL` (the backend origin, **without** `/api/v1`), `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_AUTH_DOMAIN`, `VITE_FIREBASE_PROJECT_ID`, `VITE_FIREBASE_APP_ID`.

If you deploy the backend, add the frontend's URL to `CORS_ORIGIN`, otherwise browsers will block calls in production.

---

## 3. Integrating an app/client with the API

Base URL: `{BACKEND_ORIGIN}/api/v1` (e.g. `http://localhost:8080/api/v1`). Interactive docs may be available at `/api-docs`.

### 3.1 Authentication: what every request must send

There are no API keys, cookies or custom login endpoints. Identity is a **Firebase ID token**.

1. Sign the user in with the Firebase client SDK (email/password, Google, …) using the same Firebase project as the backend.
2. Get a fresh ID token: `await firebaseUser.getIdToken()`. The SDK caches it and refreshes it near expiry, so call it **before every request** rather than storing it yourself. Tokens last ~1 hour.
3. Send it on every request except `/health`:

```
Authorization: Bearer <firebase-id-token>
Content-Type: application/json      (for requests with a JSON body)
```

Reference implementation: the axios interceptor in [frontend/src/lib/api.js](frontend/src/lib/api.js):

```js
api.interceptors.request.use(async (config) => {
  const user = getAuth().currentUser;
  if (user) config.headers.Authorization = `Bearer ${await user.getIdToken()}`;
  return config;
});
```

Rules:
- **Never** send credentials, user IDs, roles or the Firebase User object in the body. The backend derives the user from the token, and the **role comes from the backend database** (not the token).
- After the first sign-in, call `POST /auth/sync` (no body). It returns the backend profile including `role` and `department`. Use that role to decide which screens to show. This is only for UX; the backend enforces permissions itself.
- First-ever login auto-creates a `CITIZEN` account. Admin/worker roles are granted by an admin via `PATCH /users/:id/role`.
- Deactivated accounts get `403`.

### 3.2 Response and error format

Success:
```json
{ "success": true, "message": "…", "data": { … }, "meta": { "page": 1, "limit": 20, "total": 57, "totalPages": 3 } }
```
`meta` is present only on paginated lists. The payload is under `data` (e.g. `data.reports`, `data.user`, `data.tasks`).

Error:
```json
{ "success": false, "message": "Human readable reason", "requestId": "…" }
```

| Status | Meaning | What to do |
|--------|---------|-----------|
| 400 | Bad ID / bad business request | Show `message` |
| 401 | Missing, invalid or expired token | Refresh token with `getIdToken(true)` and retry once, else send user to login |
| 403 | Wrong role, wrong department, or deactivated account | Show `message` |
| 404 | Resource or route not found | |
| 409 | Duplicate record | |
| 422 | Validation failed (Zod) | Fix the fields in the request |
| 429 | Rate limited | Back off |

Mongo documents come back with `id` (some `.lean()` queries may still return `_id`). Handle both, as `normalizeIds` in `api.js` does.

Rate limits: global (default 100 requests / 15 min per client), `POST /auth/sync` stricter (20 / 15 min), `POST /rewards/redeem` 5 / min per user. Request body limit is 1 MB.

### 3.3 Roles

| Role | Can do |
|------|--------|
| `CITIZEN` | Submit/view own reports, rewards, notifications |
| `WORKER` | See and work tasks assigned to them (`/worker/*`) |
| `ADMIN` | Department admin: sees/manages **only their own department** |
| `SUPER_ADMIN` | Everything, across all departments |

Departments: `SANITATION, ROADS, ELECTRICITY, WATER_SUPPLY, PUBLIC_WORKS, TRAFFIC_INFRASTRUCTURE, GENERAL`.

### 3.4 Report lifecycle

```
SUBMITTED → ANALYZING (AI) ─┬─ high confidence ──→ SUBMITTED ──(dept admin assigns worker)──→ ASSIGNED → IN_PROGRESS → RESOLVED
                            └─ low confidence ───→ PENDING_REVIEW ─(Super Admin routes to a department)─→ SUBMITTED ─┘
                                                                                       REJECTED (admin)
```

- A report in `PENDING_REVIEW` is visible **only** to `SUPER_ADMIN`. Department admins get an empty result / `403` until it is routed.
- Routing a report to a department sets its status back to `SUBMITTED`; the department's admins can then assign a worker from that department.
- Resolving a report awards EcoCoins to the citizen.

Statuses: `SUBMITTED, ANALYZING, PENDING_REVIEW, ASSIGNED, IN_PROGRESS, RESOLVED, REJECTED`.
Categories: `GARBAGE, POTHOLE, BROKEN_INFRASTRUCTURE, ANIMAL_CARCASS, GRAFFITI, DAMAGED_SIGNBOARD, WATER_LEAKAGE, OTHER`.
Severity: `LOW, MEDIUM, HIGH, CRITICAL`.

---

## 4. Endpoint reference

All paths are relative to `/api/v1`. **All** endpoints below need the `Authorization: Bearer` header. "Body" = JSON body, "Query" = URL query string, IDs are 24-char Mongo ObjectIds.

### 4.1 Health
| Method | Path | Auth | Notes |
|--------|------|------|-------|
| GET | `/health` | none | Liveness/readiness check |

### 4.2 Auth & profile (any signed-in user)
| Method | Path | Send | Returns |
|--------|------|------|---------|
| POST | `/auth/sync` | token only, **no body** | `data.user` (creates user on first login, updates `lastLoginAt`) |
| GET | `/auth/me` | token only | `data.user` |
| PATCH | `/auth/me` | Body (all optional): `displayName` (2–100), `phoneNumber` (≤20), `photoURL` (URL) | updated `data.user` |

### 4.3 Users (ADMIN, SUPER_ADMIN)
ADMINs are restricted to their own department's users.

| Method | Path | Send |
|--------|------|------|
| GET | `/users` | Query: `page`, `limit` (≤100), `role`, `department`, `isActive` (`true`/`false`), `search` (≤50) |
| GET | `/users/:id` | – |
| PATCH | `/users/:id/role` | Body: `role` (`CITIZEN\|ADMIN\|WORKER\|SUPER_ADMIN`), `department` (**required** for `ADMIN` and `WORKER`). Dept ADMINs can only create workers in their own department. You can't change your own role. |
| PATCH | `/users/:id/status` | Body: `isActive` (boolean) |

### 4.4 Reports

| Method | Path | Roles | Send |
|--------|------|-------|------|
| POST | `/reports/upload-signature` | any | no body. Returns Cloudinary signed-upload params (see §5) |
| POST | `/reports` | any (citizens) | Body, see below |
| GET | `/reports` | any, scoped by role | Query, see below |
| GET | `/reports/:id` | any, scoped by role | – |
| PATCH | `/reports/:id/department` | **SUPER_ADMIN** | Body: `{ "department": "ROADS" }`. Only valid while status is `PENDING_REVIEW`; sets status to `SUBMITTED` |
| PATCH | `/reports/:id/assign` | ADMIN (own dept), SUPER_ADMIN | Body: `{ "workerId": "<user id>" }`. Worker must have role `WORKER` and be in the report's department. Sets status `ASSIGNED`. Dept ADMINs cannot assign `PENDING_REVIEW` reports. |
| PATCH | `/reports/:id/status` | WORKER (own task), ADMIN (own dept), SUPER_ADMIN | Body: `status`, optional `notes` (≤1000), optional `resolutionImages` (≤5 https URLs) |

**`POST /reports` body**
```json
{
  "title": "Large pothole on MG Road",          // 5–150 chars
  "description": "Deep pothole near the signal…", // 10–2000 chars
  "category": "POTHOLE",                          // optional, default OTHER
  "coordinates": [77.5946, 12.9716],              // [longitude, latitude]
  "address": "", "landmark": "", "city": "", "postalCode": "",   // optional strings
  "images": [ { "url": "https://res.cloudinary.com/…", "publicId": "civicflow/reports/abc" } ]  // 1–5, https only
}
```
Upload the photos to Cloudinary first (§5), then pass the resulting `secure_url`/`public_id` here. Returns `201` and the report; AI analysis runs in the background.

**`GET /reports` query**: `page`, `limit` (≤100, default 20), `status`, `category`, `department`, `severity`, `assignedWorkerId`, `citizenId`, and geo search `longitude` + `latitude` (+ `radiusMeters`, 100–50000, default 5000).
Scoping: CITIZEN → own reports; ADMIN → own department (never `PENDING_REVIEW`); WORKER → own department / own assignments; SUPER_ADMIN → all.

### 4.5 Worker (WORKER only)
| Method | Path | Send |
|--------|------|------|
| GET | `/worker/tasks` | Query: `page`, `limit`, `status` (`ASSIGNED\|IN_PROGRESS\|RESOLVED`), `severity` |
| GET | `/worker/stats` | – |
| GET | `/worker/tasks/:id` | – |
| PATCH | `/worker/tasks/:id/start` | – (marks `IN_PROGRESS`) |
| PATCH | `/worker/tasks/:id/resolve` | Body: `resolutionImages` (1–5 https URLs, **required**), `notes` (5–1000 chars, **required**), `workerCoordinates` `[lng, lat]` (optional) |

### 4.6 Rewards (EcoCoins)
| Method | Path | Roles | Send |
|--------|------|-------|------|
| GET | `/rewards/catalog` | any | – |
| GET | `/rewards/wallet` | any | – |
| GET | `/rewards/history` | any | Query: `page`, `limit` (≤100), `type` |
| POST | `/rewards/redeem` | CITIZEN | Body: `{ "rewardItemId": "<id>", "idempotencyKey": "<8-64 chars [A-Za-z0-9_-]>" }`. Unknown fields are rejected. If you also send an `Idempotency-Key` header it must equal the body key. Generate one key per user action and **reuse it on retries** so a retry can't double-spend. |
| GET | `/rewards/admin/items` | SUPER_ADMIN | Query: `includeInactive` (`true\|false`) |
| POST | `/rewards/admin/items` | SUPER_ADMIN | Body: `title`, `description`, `costCoins`, `category`, `partnerName` (required); `imageUrl` (https), `stock` (-1 = unlimited), `terms`, `isActive` (optional) |
| PATCH | `/rewards/admin/items/:id` | SUPER_ADMIN | Any subset of the fields above (≥1) |
| POST | `/rewards/admin/seed` | SUPER_ADMIN | – inserts missing dummy items |
| GET | `/citizen/dashboard` | any | – citizen summary (reports, coins) |

### 4.7 Notifications (any signed-in user, own data only)
| Method | Path | Send |
|--------|------|------|
| GET | `/notifications` | Query: `page`, `limit` (≤50), `isRead` (`true\|false`), `type` |
| GET | `/notifications/stream` | Query: `limit` (activity feed) |
| PATCH | `/notifications/read-all` | – |
| PATCH | `/notifications/:id/read` | – |

### 4.8 Analytics (ADMIN, SUPER_ADMIN)
ADMINs only see their own department.

| Method | Path | Query |
|--------|------|-------|
| GET | `/analytics/overview` | `department`, `timeRange` (`7d\|30d\|90d\|year\|all`, default `30d`), `startDate`, `endDate` (ISO datetimes) |
| GET | `/analytics/by-category` | same as overview |
| GET | `/analytics/workers` | same as overview |
| GET | `/analytics/heatmap` | `department`, `status`, `category`, `longitude`, `latitude`, `radiusMeters` (500–100000), `limit` (10–1000) |

### 4.9 Audit (SUPER_ADMIN)
| Method | Path | Notes |
|--------|------|-------|
| GET | `/audit` | Immutable log of privileged actions (role changes, department routing, reward-catalog edits) |

---

## 5. Uploading photos (report and resolution images)

Images go **directly from the client to Cloudinary**; the API only receives the resulting URLs.

1. `POST /reports/upload-signature` (with Bearer token) → `{ signature, timestamp, apiKey, cloudName, folder, tags }` (inside `data`).
2. `POST https://api.cloudinary.com/v1_1/{cloudName}/image/upload` as `multipart/form-data` with fields: `file`, `api_key`, `timestamp`, `signature`, `folder`, `tags` (use exactly the values returned; they are part of the signature).
3. Take `secure_url` and `public_id` from Cloudinary's response and put them in `images` (`POST /reports`) or `resolutionImages` (worker resolve / status update). **URLs must be `https://`.**

Signatures are short-lived, so request a new one per upload batch.

---

## 6. Typical flows

**Citizen**: sign in → `POST /auth/sync` → get signature + upload photos → `POST /reports` → `GET /reports` / `GET /reports/:id` to track → `GET /notifications` → `GET /rewards/wallet`, `POST /rewards/redeem`.

**Super Admin**: `GET /reports?status=PENDING_REVIEW` → `PATCH /reports/:id/department` `{department}`.

**Department Admin**: `GET /reports?status=SUBMITTED` → `GET /users?role=WORKER` (auto-filtered to own department) → `PATCH /reports/:id/assign` `{workerId}`.

**Worker**: `GET /worker/tasks` → `PATCH /worker/tasks/:id/start` → upload proof photos → `PATCH /worker/tasks/:id/resolve`.

## 7. Checklist for a new client

- [ ] Same Firebase project as the backend (`FIREBASE_PROJECT_ID`)
- [ ] `Authorization: Bearer <fresh ID token>` on every call, obtained via `getIdToken()` per request
- [ ] Call `POST /auth/sync` after login; read `role`/`department` from the response
- [ ] Unwrap `response.data.data`; handle both `id` and `_id`
- [ ] Handle `401` (refresh token), `403`, `422` and `429`
- [ ] Your origin is listed in the backend `CORS_ORIGIN`
- [ ] `VITE_API_BASE_URL` points to the deployed backend (not localhost) in production builds
