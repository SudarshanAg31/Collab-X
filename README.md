# Collab-X 📋

A collaborative project management backend where developers create, join, and manage projects — with deep GitHub integration for repo syncing, collaborator invites, and OAuth-based secure access.

---

## 📖 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Prerequisites](#-prerequisites)
- [Installation](#️-installation)
- [Environment Variables](#-environment-variables)
- [Running the App](#-running-the-app)
- [API Reference](#-api-reference)
- [Core Workflows](#-core-workflows)
- [Data Models](#-data-models)
- [Security Model](#-security-model)
- [GitHub Integration](#-github-integration)
- [Utilities & Scripts](#-utilities--scripts)
- [License](#-license)
- [Contributing](#-contributing)

---

## 🧭 Overview

Collab-X is a RESTful backend built with **Node.js + Express 5 + MongoDB**, designed to power a collaborative platform for developers. It manages:

- User authentication (JWT) with profile completeness gating
- Project creation with a 2-active-project limit enforced via transactions
- Team membership, applications, and leave requests
- Project workspaces (announcements, meetings, notices)
- GitHub OAuth with AES-256-GCM encrypted token storage
- Automatic collaborator invitations and full repo browsing (tree, README, commits)

Every write operation is protected by role-based middleware, and every Git operation uses the project owner's encrypted GitHub token.

---

## ✨ Key Features

### 🔐 Authentication & Profiles

- Register/login via username or email
- JWT-based sessions
- Backend-computed `isProfileComplete` flag (full name, experience level, category, at least 1 skill)
- `requireCompleteProfile` gate on all project actions

### 📁 Projects

- Create projects with category, tech stack, experience level, required members, and GitHub repo URL
- **Max 2 active projects per user** — serialized via `projectGuardVersion` to prevent race conditions
- Filters: `category`, `experienceLevel`, `status`, `q` (search title/summary)
- **Smart matching** — scores projects by tech overlap (60%), skill overlap (30%), and category match (10%)
- **Lifecycle cascade** — setting status to `archived`/`completed` deactivates all memberships, freeing slots

### 🤝 Team Management

- **Applications** — one pending per applicant per project (partial unique index)
- **Approvals / rejections** — only the project owner
- **Leave Requests** — member requests with reason; owner approves → transactionally deactivates membership
- **Membership tracking** — active/inactive, role (owner/member), GitHub invite lifecycle

### 🏢 Workspace

- Dashboard aggregates: members, pending applications, and counts for announcements/meetings/notices
- **Announcements** — read-only for members, write for owner
- **Offline meetings** — date, time, venue, agenda
- **Notice board** — persistent notices

### 🐙 GitHub Integration

- OAuth 2.0 with single-use, 10-minute TTL state tokens
- Tokens encrypted at rest with AES-256-GCM (never exposed via API)
- Fetch repository, full file tree (with truncation handling), README, and paginated commits
- Auto-invite members as collaborators (push permission) with lifecycle tracking
- Bulk retry of failed/pending invites
- Graceful error mapping for rate limits, permissions, 404s, and outages

---

## 🛠 Tech Stack

| Layer      | Tech                                         |
| ---------- | -------------------------------------------- |
| Runtime    | Node.js (≥ 18, uses native `fetch`)          |
| Framework  | Express 5                                    |
| Database   | MongoDB + Mongoose 9                         |
| Auth       | `jsonwebtoken`, `bcrypt` (cost 12)           |
| Validation | `express-validator`                          |
| Logging    | `morgan`                                     |
| Crypto     | Node.js `crypto` (AES-256-GCM, 32-byte key)  |
| Dev        | `nodemon`                                    |

---

## 📂 Project Structure

```text
backend/
├── server.js                          # Bootstraps DB + Express
├── package.json
├── scripts/
│   └── backfillOwnerInviteStatus.js   # Idempotent owner-invite migration
└── src/
    ├── app.js                         # Express app, CORS, route mounting
    ├── config/
    │   ├── constants.js               # All enums (single source of truth)
    │   └── db.js                      # Mongo connect with custom DNS
    ├── controllers/
    │   ├── announcementController.js
    │   ├── applicationController.js
    │   ├── authController.js
    │   ├── githubAuthController.js
    │   ├── githubController.js
    │   ├── leaveRequestController.js
    │   ├── meetingController.js
    │   ├── membershipController.js
    │   ├── noticeController.js
    │   ├── projectController.js
    │   ├── userController.js
    │   └── workspaceController.js
    ├── middleware/
    │   ├── adminOrReadOnly.js         # Reads = anyone in workspace, writes = owner
    │   ├── authenticateUser.js        # JWT verification
    │   ├── canAccessWorkspace.js      # Owner OR active member
    │   ├── errorHandler.js
    │   ├── isProjectAdmin.js          # Owner only
    │   ├── isProjectMember.js         # Active member only
    │   ├── notFound.js
    │   ├── requireCompleteProfile.js
    │   └── requireProjectOwnerGithub.js
    ├── models/
    │   ├── Announcement.js
    │   ├── Application.js
    │   ├── LeaveRequest.js
    │   ├── Membership.js
    │   ├── Notice.js
    │   ├── OAuthState.js              # TTL-indexed OAuth state store
    │   ├── OfflineMeeting.js
    │   ├── Project.js
    │   └── User.js
    ├── routes/
    │   ├── application.routes.js
    │   ├── auth.routes.js
    │   ├── github.routes.js
    │   ├── githubAuth.routes.js
    │   ├── leaveRequest.routes.js
    │   ├── membership.routes.js
    │   ├── project.routes.js
    │   └── user.routes.js
    ├── services/
    │   ├── crypto.service.js          # AES-256-GCM + OAuth state generator
    │   ├── github.service.js          # GitHub API wrapper (safe, no token leaks)
    │   ├── githubInvite.service.js    # Invite lifecycle + bulk retry
    │   ├── githubOAuth.service.js     # State issue/consume + token exchange
    │   └── matching.service.js        # Project recommendation scoring
    └── utils/
        ├── ApiError.js
        ├── asyncHandler.js
        ├── githubUrlParser.js
        └── jwt.js
```

---

## ✅ Prerequisites

- Node.js ≥ 18
- MongoDB (local or Atlas)
- GitHub OAuth App (for repo + collaborator features)

---

## ⚙️ Installation

```bash
git clone <your-repo-url>
cd Collab-X/backend
npm install
```

---

## 🔑 Environment Variables

Create `backend/.env`:

```env
# Server
PORT=5000
NODE_ENV=development

# Database
MONGO_URI=mongodb+srv://<user>:<pass>@cluster.mongodb.net/collabx

# Auth
JWT_SECRET=your_long_random_jwt_secret

# Frontend (for CORS + OAuth redirects)
FRONTEND_URL=http://localhost:5173

# GitHub OAuth
GITHUB_CLIENT_ID=your_github_client_id
GITHUB_CLIENT_SECRET=your_github_client_secret
GITHUB_OAUTH_CALLBACK=http://localhost:5000/api/v1/auth/github/callback

# Token encryption — 32 bytes = 64 hex chars
# Generate with:
#   node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
GITHUB_TOKEN_ENC_KEY=your_64_hex_char_key_here
```

> ⚠️ **Never commit `.env`.** `GITHUB_TOKEN_ENC_KEY` must be exactly 64 hex chars — the server refuses to encrypt/decrypt otherwise.

---

## 🚀 Running the App

```bash
# Development (hot reload)
npm run dev

# Production
npm start
```

Server boots at `http://localhost:5000`.

Health check:

```bash
curl http://localhost:5000/api/v1/health
```

---

## 📡 API Reference

All routes are prefixed with `/api/v1`.

### Authentication

| Method | Endpoint               | Access         | Description                                         |
| ------ | ---------------------- | -------------- | --------------------------------------------------- |
| POST   | `/auth/register`       | Public         | Register (username/email/password/githubUsername)   |
| POST   | `/auth/login`          | Public         | Login (identifier + password)                       |
| GET    | `/auth/github/url`     | Auth + Profile | Get GitHub authorize URL                            |
| GET    | `/auth/github/callback`| Public         | OAuth callback (browser redirect)                   |
| GET    | `/auth/github/status`  | Auth           | Current GitHub connection status                    |

### Users

| Method | Endpoint          | Access | Description                  |
| ------ | ----------------- | ------ | ---------------------------- |
| GET    | `/users/me`       | Auth   | Current user                 |
| GET    | `/users/profile`  | Auth   | Profile + completeness       |
| PATCH  | `/users/profile`  | Auth   | Update profile fields        |

### Projects

| Method | Endpoint                        | Access          | Description                       |
| ------ | ------------------------------- | --------------- | --------------------------------- |
| POST   | `/projects`                     | Auth + Profile  | Create project (max 2 active)     |
| GET    | `/projects`                     | Auth + Profile  | List with filters                 |
| GET    | `/projects/match/me`            | Auth + Profile  | Skill-based recommendations       |
| GET    | `/projects/:id`                 | Auth + Profile  | Project + team                    |
| PATCH  | `/projects/:id`                 | Owner           | Update                            |
| DELETE | `/projects/:id`                 | Owner           | Delete (cascade membership removal) |
| GET    | `/projects/:id/workspace`       | Owner or Member | Workspace dashboard               |
| GET    | `/projects/:id/members`         | Active member   | List active members               |
| GET    | `/projects/:id/applications`    | Owner           | List applications                 |

### Applications

| Method | Endpoint                     | Description                    |
| ------ | ---------------------------- | ------------------------------ |
| POST   | `/applications`              | Submit (`projectId` required)  |
| GET    | `/applications/my`           | Current user's applications    |
| POST   | `/applications/:id/approve`  | Approve (owner)                |
| POST   | `/applications/:id/reject`   | Reject (owner)                 |

### Memberships

| Method | Endpoint           | Description            |
| ------ | ------------------ | ---------------------- |
| GET    | `/memberships/my`  | My active memberships  |

### Workspace Content

| Method     | Endpoint                                      | Access                        |
| ---------- | --------------------------------------------- | ----------------------------- |
| GET / POST | `/projects/:id/announcements`                 | Read: workspace, Write: owner |
| PATCH / DELETE | `/projects/:id/announcements/:announcementId` | Owner                     |
| GET / POST | `/projects/:id/meetings`                      | Read: workspace, Write: owner |
| PATCH / DELETE | `/projects/:id/meetings/:meetingId`       | Owner                         |
| GET / POST | `/projects/:id/notices`                       | Read: workspace, Write: owner |
| PATCH / DELETE | `/projects/:id/notices/:noticeId`         | Owner                         |

### Leave Requests

| Method | Endpoint                                          | Access                      |
| ------ | ------------------------------------------------- | --------------------------- |
| POST   | `/projects/:id/leave-requests`                    | Active member (non-owner)   |
| GET    | `/projects/:id/leave-requests`                    | Owner                       |
| POST   | `/projects/:id/leave-requests/:requestId/approve` | Owner                       |
| POST   | `/projects/:id/leave-requests/:requestId/reject`  | Owner                       |
| GET    | `/leave-requests/my`                              | Auth                        |

### GitHub

| Method | Endpoint                             | Access    | Description                      |
| ------ | ------------------------------------ | --------- | -------------------------------- |
| GET    | `/projects/:id/github/repository`    | Workspace | Repo metadata                    |
| GET    | `/projects/:id/github/tree`          | Workspace | Full file tree                   |
| GET    | `/projects/:id/github/readme`        | Workspace | README content                   |
| GET    | `/projects/:id/github/commits`       | Workspace | Paginated commits                |
| POST   | `/projects/:id/github/invite`        | Owner     | Invite member (body: `membershipId`) |
| POST   | `/projects/:id/github/invite/retry`  | Owner     | Retry failed/pending invites     |

---

## 🔄 Core Workflows

### 1. Project Creation — Concurrency-Safe 2-Slot Limit

```text
Transaction begins
  ├─ users.findOneAndUpdate({ _id }, { $inc: { projectGuardVersion: 1 } })
  ├─ Membership.countDocuments({ user, status: 'active' })  ← inside txn
  ├─ if count >= 2 → throw PROJECT_LIMIT_REACHED
  ├─ Project.create(...)
  └─ Membership.create({ role: 'owner', githubInviteStatus: 'not_applicable' })
Transaction commits
```

The `projectGuardVersion` increment serializes parallel requests from the same user, preventing the classic race where two simultaneous creations both see `count = 1`.

### 2. Application → Membership

1. Applicant `POST /applications` → partial unique index guarantees only one pending per `(project, applicant)`
2. Owner `POST /applications/:id/approve` → creates `Membership({ role: 'member', status: 'active' })`
3. Owner can trigger `POST /projects/:id/github/invite` with the new `membershipId`

### 3. Leave Request — Transactional Deactivation

```text
Transaction begins
  ├─ leaveRequest.status = 'approved', reviewedBy, reviewedAt
  └─ Membership.updateOne({ user, project }, { $set: { status: 'inactive' } })
Transaction commits
```

Slot frees instantly. Rejects simply mark the request `rejected`.

### 4. Project Lifecycle Cascade

On `PATCH /projects/:id` with status transitioning into `archived` or `completed`, all active memberships become `inactive` — freeing every member's slot.

### 5. GitHub OAuth

```text
Client → GET /auth/github/url
  └─ Server generates 64-hex state, stores with expiresAt (10 min)
  └─ Returns authorize URL (scope=repo)

User → GitHub → callback
  └─ Server consumes state atomically (findOneAndUpdate with consumedAt: null)
  └─ Exchanges code for token
  └─ Validates token via /user endpoint
  └─ Encrypts with AES-256-GCM → persists to user.githubOAuth
  └─ Redirects to FRONTEND_URL/?github=connected
```

Every subsequent GitHub API call uses the owner's decrypted token for that specific project.

### 6. Invite Lifecycle

```text
pending → (attempt) → retrying → sent   (201 or 204)
                              → failed  (any error)
owner role → not_applicable (immediately)
```

Failures never throw — they persist on the membership with `githubInviteLastError` so the owner can `/invite/retry` later without spamming GitHub on repeat.

---

## 🗄 Data Models

### User

- `username`, `email`, `password` (bcrypt), `githubUsername`, `isActive`, `isProfileComplete`
- `profile`: `{ fullName, bio, experienceLevel, category, skills[], linkedinUrl, portfolioUrl }`
- `githubOAuth`: `{ accessTokenEnc, iv, authTag, scopes[], githubLogin, obtainedAt }` (`select: false`)
- `githubVerified`: `{ status, checkedAt }`
- `projectGuardVersion` — transaction serialization guard

### Project

`title`, `description`, `summary`, `category`, `techStack[]`, `githubRepoUrl`, `requiredMembers`, `experienceLevel`, `status`, `owner`

### Membership

- `user`, `project`, `role` (`owner` / `member`), `status` (`active` / `inactive`)
- `githubInviteStatus`: `pending` | `sent` | `failed` | `retrying` | `not_applicable`
- `githubInviteAttempts`, `githubInviteLastError`, `githubInviteUpdatedAt`
- Unique `(user, project)`

### Application

- `project`, `applicant`, `requestedRole`, `message`, `status`, `reviewedBy`, `reviewedAt`
- Partial unique index — one pending per `(project, applicant)`

### LeaveRequest

- `project`, `user`, `reason`, `status`, `reviewedBy`, `reviewedAt`
- Partial unique index — one pending per `(project, user)`

### OAuthState

- `state` (64-hex), `userId`, `purpose`, `consumedAt`, `expiresAt`
- TTL index — auto-deletes after `expiresAt`

### Announcement / Notice / OfflineMeeting

Each carries `project`, `createdBy`, and content fields. Indexed by project + timestamp.

---

## 🛡 Security Model

### Middleware Chain

| Middleware                  | Purpose                                         |
| --------------------------- | ----------------------------------------------- |
| `authenticateUser`          | Verify JWT → load `req.user`                    |
| `requireCompleteProfile`    | Reject incomplete profiles                      |
| `isProjectAdmin`            | Owner-only, loads `req.project`                 |
| `isProjectMember`           | Active member, loads `req.project` + `req.membership` |
| `canAccessWorkspace`        | Owner OR active member                          |
| `adminOrReadOnly`           | Read = any workspace user, Write = owner       |
| `requireProjectOwnerGithub` | Owner must have connected GitHub                |

### Hardening Details

- Passwords hashed with bcrypt cost 12
- GitHub tokens encrypted with AES-256-GCM (iv + authTag per token) — key from env
- `User.toSafeJSON()` never includes `githubOAuth` — enforced by `select: false` on the schema
- OAuth state is 32 random bytes → 64 hex chars; single-use via atomic `findOneAndUpdate`
- Ownership checks always query MongoDB — never trust body/query params
- Error handler sanitizes token leaks — GitHub errors surface as generic codes (`GITHUB_TOKEN_INVALID`, etc.)
- CORS restricted to `http://localhost:5173` / `http://127.0.0.1:5173`

---

## 🐙 GitHub Integration

### Scopes Requested

- `repo` — private repo access + collaborator invitations

### Invite Endpoint Contract

`POST /projects/:id/github/invite` with body `{ membershipId }`:

```text
201 (invite created)  → githubInviteStatus = 'sent'
204 (already collab)  → githubInviteStatus = 'sent'
any other / error     → githubInviteStatus = 'failed', error stored
```

### Error Mapping

| GitHub Status | API Code                  | Meaning                           |
| ------------- | ------------------------- | --------------------------------- |
| 401           | `GITHUB_TOKEN_INVALID`    | Owner must reconnect              |
| 403 + rate=0  | `GITHUB_RATE_LIMITED`     | Rate limit hit (includes reset time) |
| 403           | `GITHUB_PERMISSION_DENIED`| Owner lacks admin on repo         |
| 404           | `GITHUB_NOT_FOUND`        | Repo/user/resource missing        |
| 5xx           | `GITHUB_UNAVAILABLE`      | Retry later                       |
| network       | `GITHUB_UNAVAILABLE`      | DNS/timeout                       |

### Tree Fetching with Truncation Workaround

`getFullTree()` fetches `?recursive=1`. If GitHub truncates the response (large repos), the service:

1. Walks top-level directories by SHA
2. If a sub-tree is truncated, walks its immediate children
3. Merges results into a flat path map
4. Marks `truncated: true` only if a fetch ultimately failed

---

## 🔧 Utilities & Scripts

### Backfill Owner Invite Status

Owners never need GitHub invites. This idempotent migration corrects legacy memberships:

```bash
node scripts/backfillOwnerInviteStatus.js
```

Sets `githubInviteStatus: 'not_applicable'` for every `role: 'owner'` membership that doesn't already have it.

---

## 📄 License

ISC

---

## 🤝 Contributing

1. Fork the repo
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit changes (`git commit -m 'Add your feature'`)
4. Push (`git push origin feature/your-feature`)
5. Open a Pull Request

---

**Collab-X — Ship together. Ship faster. 🚀**
