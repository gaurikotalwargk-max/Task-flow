# Quick Drop — Architecture

Quick Drop is a real-time cross-device text-sharing application. One account, one private
workspace, many devices. Text, links, notes and code snippets dropped on one device appear on
every other connected device of the same account or room.

---

## 1. Technology stack

| Layer | Choice | Why |
| --- | --- | --- |
| Frontend | Plain HTML / CSS / JavaScript (no framework) | Fast, easy to debug, no build step for the UI |
| Backend | C++ with the [Crow](https://crowcpp.org) framework (v1.3.5) | Header-only, fast, has WebSockets built in |
| Database | MySQL 8.x | Persistent storage for users, rooms, items, history |
| Real-time | WebSockets (Crow `crow::websocket::connection`) | Instant two-way sync, no polling |
| Authentication | Session cookies (HttpOnly, SameSite) + MySQL-backed sessions | Server-side authority, revocable per device |
| Password hashing | `SHA256` is **not** used — bcrypt-style hashing via OpenSSL `EVP_PBE_scrypt` or `crypt` | Never store plain or reversible passwords |
| Build | CMake + vcpkg manifest (`vcpkg.json`) | Reproducible dependency install on Windows and Linux |
| Deployment | AWS EC2 (Ubuntu) + Nginx reverse proxy + MySQL | The target production environment |

---

## 2. High-level architecture

```
 Browser (laptop)  ─┐
 Browser (phone)   ─┤   HTTPS / WSS          ┌──────────────────────────┐
 Browser (tablet)  ─┼───────────────────────▶│  Crow C++ server         │
                    │                        │  ─ routes (REST API)     │
                    │                        │  ─ WebSocket hub         │
                    │                        │  ─ static file server    │
                    │                        │  ─ session middleware    │
                    │                        │  ─ MySQL connection pool │
                    │                        └────────────┬─────────────┘
                    │                                     │ MySQL protocol
                    │                        ┌────────────▼─────────────┐
                    │                        │  MySQL 8 — quickdrop DB  │
                    └──────────────────────── └──────────────────────────┘
```

### Request flow (Phase 2 and later)

1. The browser sends `POST /api/auth/login` with `username` + `password`.
2. Crow routes the request to the handler in `server/routes/auth.cpp`.
3. The handler validates **every** field on the server (never trusts the browser).
4. The password is verified against `users.password_hash` (constant-time compare).
5. A random 32-byte token is generated; only its SHA-256 hash is stored in `sessions`.
6. The token is returned as an `HttpOnly; SameSite=Strict` cookie.
7. Every later request goes through middleware that reads the cookie, hashes it, and loads the
   session + user from MySQL. If the row is missing, expired or revoked → `401`.
8. The handler then checks `user_id` ownership of the specific resource. **Authentication and
   authorization are always decided on the server.**

### Real-time flow (Phase 4 and later)

```
Device A --WS--> server --validate session--> MySQL
                     │
                     ├── persist item (items table)
                     └── broadcast to every OTHER WebSocket of the same user/room
                                  │
Device B <──WS──── broadcast ──────┘
```

* Each WebSocket connection is authenticated during the upgrade request by checking the session
  cookie. A socket without a valid session is closed immediately (`4001`).
* Each connection is tagged with a `device_id`, so the server knows which devices are online and
  can send "device disconnected" events to the rest of the workspace.
* Messages are JSON: `{ "type": "item.created", "payload": { ... } }`.

---

## 3. Security rules (apply to every phase)

1. **Server is the authority.** The frontend hides things with CSS; the server *enforces* them.
2. **Parameterized SQL only** (`mysql_stmt_*` / prepared statements). No string concatenation of
   user input into SQL.
3. **Validate everything**: length, type, charset, format — on the backend, before any query.
4. **Sessions**: 32 random bytes from `RAND_bytes`, stored only as a SHA-256 hash, HttpOnly +
   SameSite cookie, absolute expiry, revocable (logout / disconnect device).
5. **Passwords**: salted slow hash, never logged, never returned, never sent back to the client.
6. **Authorization**: every query that reads or writes a row includes the current `user_id`
   (or checks room membership). `WHERE id = ? AND user_id = ?`, never `WHERE id = ?`.
7. **Rate limiting** on auth endpoints (Phase 2) to slow brute force.
8. **No secrets in the repo**: `config/app.env` is machine-local; production uses environment
   variables on EC2.

---

## 4. Folder and file structure

```
D:\Quick drop\
│
├── ARCHITECTURE.md              ← this file
├── README.md                    ← how to install, build, run, test
├── CMakeLists.txt               ← CMake build script
├── vcpkg.json                   ← vcpkg dependency manifest (crow, libmysql)
├── .gitignore
│
├── config/
│   ├── app.env                  ← local settings (port, db credentials) — you edit this
│   └── app.env.example          ← template for the server / production
│
├── database/
│   └── schema.sql               ← every table Quick Drop needs (all phases)
│
├── server/                      ← ALL C++ code
│   ├── main.cpp                 ← entry point: builds the Crow app and starts it
│   ├── config.hpp / config.cpp  ← reads config/app.env + environment variables
│   ├── db.hpp / db.cpp          ← MySQL connection + thread-safe connection pool
│   ├── static_files.hpp/.cpp    ← serves files from public/ safely (no path traversal)
│   └── routes.hpp / routes.cpp  ← API endpoints (/api/health in Phase 1)
│
├── public/                      ← everything the browser downloads
│   ├── index.html               ← landing page
│   ├── login.html               ← sign-in page (form wired in Phase 2)
│   ├── signup.html              ← registration page (form wired in Phase 2)
│   ├── 404.html                 ← not-found page
│   ├── css/
│   │   ├── quickdrop.css        ← design system: tokens, base, buttons, forms, nav
│   │   └── landing.css          ← landing-page sections
│   ├── js/
│   │   ├── common.js            ← shared helpers (nav, toasts, api wrapper)
│   │   ├── landing.js           ← hero live-demo animation
│   │   └── auth.js              ← client-side form validation (Phase 2 sends the request)
│   └── favicon.svg
│
├── scripts/
│   ├── dev-server.js            ← zero-dependency Node static server (UI preview only)
│   └── apply-schema.ps1         ← runs database/schema.sql
│
├── .vscode/
│   ├── tasks.json               ← build / run / schema tasks
│   └── launch.json              ← F5 debugging
│
└── build/                       ← CMake output (created by the build, never edited)
```

---

## 5. Database model (created in Phase 1, used by every later phase)

| Table | Purpose | Key columns |
| --- | --- | --- |
| `users` | Accounts | `id`, `username`, `email`, `password_hash` |
| `sessions` | Server-side sessions | `id` (sha256 of cookie), `user_id`, `expires_at`, `revoked_at` |
| `devices` | Every connected laptop/phone/tablet | `id`, `user_id`, `device_label`, `last_seen_at`, `disconnected_at` |
| `rooms` | Sharing rooms | `id`, `code` (6 chars), `name`, `owner_id` |
| `room_members` | Who may enter a room | `room_id`, `user_id`, `role` |
| `items` | The shared content itself (text / link / code / note) | `id`, `room_id`, `author_id`, `kind`, `content`, `is_deleted` |
| `item_events` | Sharing history / audit trail | `item_id`, `actor_id`, `action`, `created_at` |

Design notes:

* `items.room_id IS NULL` means "private workspace drop" (only this user's devices).
* `items.is_deleted = 1` is a soft delete, so history survives and other devices get a
  `item.deleted` event instead of a mystery.
* Every table is `InnoDB` + `utf8mb4` so emoji and non-Latin text in shared snippets work.
* Foreign keys use `ON DELETE CASCADE` where the child is meaningless without the parent.

---

## 6. Phase plan

| Phase | Deliverable | Depends on |
| --- | --- | --- |
| **1** | Foundation: folder layout, MySQL schema, config loader, DB pool, Crow server with static serving + `/api/health`, design system, landing + auth page shells | — |
| **2** | Authentication: register, login, logout, session middleware, private dashboard | 1 |
| **3** | Workspaces & rooms: personal workspace, create/join room, members, room codes | 2 |
| **4** | WebSockets: live sync, device registration/heartbeat, connected-device list, disconnect | 3 |
| **5** | Content operations: create / edit / delete / copy / history, full server-side validation | 4 |
| **6** | Hardening + deployment: rate limits, HTTPS, Nginx, EC2, monitoring | 5 |

Each phase keeps every previously working feature working. Nothing is rewritten unless a phase
says so explicitly.

---

## 7. API surface (grows each phase)

| Method | Path | Phase | Auth | Purpose |
| --- | --- | --- | --- | --- |
| GET | `/api/health` | 1 | no | Server + database status |
| POST | `/api/auth/register` | 2 | no | Create account |
| POST | `/api/auth/login` | 2 | no | Start session |
| POST | `/api/auth/logout` | 2 | yes | Revoke session |
| GET | `/api/me` | 2 | yes | Current user + workspace info |
| GET/POST | `/api/rooms` | 3 | yes | List / create rooms |
| POST | `/api/rooms/join` | 3 | yes | Join by 6-character code |
| GET | `/api/items` | 5 | yes | Workspace or room history |
| POST | `/api/items` | 5 | yes | Create a drop |
| PATCH | `/api/items/:id` | 5 | yes | Edit (owner only) |
| DELETE | `/api/items/:id` | 5 | yes | Soft delete (owner only) |
| WS | `/ws` | 4 | cookie | Real-time sync channel |
