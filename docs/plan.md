# BlogCraft — Detailed Implementation Plan

> **Status:** Planning finalized after `/grill-me` review (Q1–Q8). No application code created or modified yet.  
> **Source Docs Analyzed:** `project-brief.md`, `docs/week2_planning.md`, `docs/api-plan.md`, `docs/blogcraft-erd/erd.png`, `docs/Wireframes/*.drawio.png`, `.agent/rules.md`, `.env.example`, `.gitignore`, `client/`, and `server/`.

---

## 1. Existing Documentation & Project Structure Analysis

### 1.1 What Is Already Done

| Area | Current State | Location |
|---|---|---|
| Project Brief | Defines topic (tech, programming, education), roles (writers & readers), core features, and search/category filtering. | `project-brief.md` |
| Page Documentation | Lists 5 pages: Home, Blog View, Create/Edit Blog, User Dashboard (My Blogs), User Authentication. | `docs/week2_planning.md` |
| UI Wireframes | 3 wireframes exist: Home, Post Details, and Editor Page. | `docs/Wireframes/` |
| Database ERD | 4 entities modeled: `USER`, `POST`, `TAG`, `POST_TAG` (many-to-many). | `docs/blogcraft-erd/erd.png` |
| API Plan | Updated with all Q1–Q8 rules: REST endpoints, envelopes, Zod `.strict()`, permissions, status code matrix. | `docs/api-plan.md` |
| Workspace Rules | Mandates small steps, REST conventions, Zod validation, `.env` security, separation of frontend/backend, reusable components, and proper error handling. | `.agent/rules.md` |
| Frontend Scaffold | React 19.3.1 + Vite 8.4.5 with `/api` dev proxy to `http://localhost:5000`, `Navbar.jsx` health-check badge, and starter `App.jsx`. | `client/` |
| Backend Scaffold | Express 5.3.0 + `cors` + `dotenv`, exposing `GET /api/health`. | `server/` |
| Environment & Git Hygiene | `.gitignore` excludes `node_modules/`, `.env`, `*.db`, and `dist/`. `.env.example` contains `PORT=5000`. | `.gitignore`, `.env.example` |

### 1.2 Technical Issues & Gaps Found

1. **ESM vs. CommonJS Mismatch (Blocker):** `server/package.json` specifies `"type": "module"`, while `server/src/index.js` uses `require(...)`. Starting the server will fail until `server/src/index.js` is switched to ES module `import` syntax.
2. **Missing Required Dependencies:**
   - **Backend (`server/`):** Missing `zod` (required by `.agent/rules.md`), `better-sqlite3`, `bcryptjs`, `jsonwebtoken`, `cookie-parser`, and dev dependencies `vitest` + `supertest`.
   - **Frontend (`client/`):** Missing `react-router-dom` and a safe Markdown renderer (e.g., `react-markdown`).
3. **Express 5 Compatibility:** `server/` uses Express `^5.3.0`. Async route errors forward automatically to error middleware, and wildcard 404 handlers should use `app.use((req, res) => ...)` instead of `app.get("*", ...)`.
4. **Incomplete `.env.example`:** Currently only lists `PORT=5000`. Add `NODE_ENV`, `DB_PATH`, `JWT_SECRET`, `JWT_EXPIRES_IN`, and `CLIENT_URL`.
5. **Missing Wireframes & Minor Naming Notes:**
   - Wireframes exist for Home, Post Details, and Editor. **Dashboard (My Blogs)** and **Auth (Login/Register)** need layouts during frontend development.
   - Wireframes display `"Blockcraft"` — standardize all UI text to **"BlogCraft"**.
   - Actual planning filename is `docs/week2_planning.md` (with underscore).
6. **Starter CSS Cleanup:** Replace Vite starter styles in `client/src/index.css` (`text-align: center`, fixed `1126px` `#root`) with BlogCraft layout styles.

---

## 2. Finalized Design Decisions (`/grill-me` Q1–Q8)

| # | Topic | Final Decision |
|---|---|---|
| 1 | **Draft visibility** | Drafts are strictly private to their author (admins excluded). `GET /api/posts` serves published, non-deleted posts only (rejects `?status=draft` with `400`). `GET /api/posts/:id` returns `404` for drafts to everyone except the author. Tag counts and pagination totals exclude drafts and soft-deleted posts. |
| 2 | **Author-only editing** | Ownership comes strictly from the verified JWT. `PUT /api/posts/:id` uses Zod `.strict()`, allows only `title`, `content`, `excerpt`, `imageUrl`, and optional `tagIds`, and rejects `user_id`, `writer_details`, `status`, `publication_date`, `created_at`, and `deleted_at`. Status codes: `401` (anon), `403` (non-author on published), `404` (non-author on draft or deleted), `200` (author). |
| 3 | **Duplicate tags** | Normalize whitespace/case + tech-aware slugs (`c++` → `cpp`, `c#` → `csharp`, `node.js` → `node-js`). Reject empty normalized tags (`400`). Enforce `UNIQUE COLLATE NOCASE` on `name` and `UNIQUE` on `slug` inside SQLite `CREATE TABLE` (not `ALTER TABLE ... ADD CONSTRAINT`). `POST /api/tags` is find-or-create (`201` new, `200` existing, handling race conditions via re-`SELECT`). `PUT /api/tags/:id` returns `409` on duplicate. |
| 4 | **Authentication** | `bcryptjs` hash + Zod password `.min(8).max(72)` + server-side `confirmPassword` match. Email normalized (`trim().toLowerCase()`) with `UNIQUE COLLATE NOCASE`; duplicate returns `409`. JWT in HttpOnly cookie (`httpOnly: true`, `sameSite: "lax"`, `secure: env.NODE_ENV === "production"`, `path: "/"`). `res.clearCookie` uses matching options. MVP: short expiry + optional `token_version` column on `users` for instant revocation; Production: short access token + revocable refresh tokens. |
| 5 | **Post deletion** | **Soft deletion** via `deleted_at` column. `PRAGMA foreign_keys = ON` on every connection. All post queries filter `deleted_at IS NULL`. `post_tags` rows stay intact during soft delete for recovery (no orphan tag auto-deletion). Repeat delete returns `404`. `PATCH /api/posts/:id/restore` is planned as optional recovery support. |
| 6 | **Publishing permissions** | **Draft-first workflow:** `POST /api/posts` always creates `status = 'draft'` (rejects `status` in body). Editor **Publish Blog** validates first, creates draft if new (immediately capturing returned `id` to avoid duplicate drafts on retry), then calls `PATCH /api/posts/:id/publish`. Draft validation allows empty `content`; publish validation (and `PUT` on already-published posts) requires non-empty `title` & `content`. Double-publish returns `409` (preserves original `publication_date`). Add `PATCH /api/posts/:id/unpublish` (`published` → `draft`; re-publish sets new `publication_date`). |
| 7 | **Tag relationships** | Validate all `tagIds` exist (`400` if missing). Deduplicate/reject duplicate IDs consistently. Limits: min `0` to publish, max `10` per post (`400` if >10). Atomic replacement inside a DB transaction (`[1, 2]` replaces, `[]` clears, omitted preserves). `post_tags.tag_id` uses **`ON DELETE RESTRICT`**; `DELETE /api/tags/:id` returns `409 Conflict` when in use (no draft count leaks). Multi-tag filter `?tag=react,nodejs` uses **OR logic** with `WHERE EXISTS` / `DISTINCT`. |
| 8 | **Access to other users' posts** | Public author payload exposes only `{ id, full_name }` (never `email`, `password`, `role`, tokens). Tag payload returns `[{ id, name, slug }]`. `GET /api/posts/mine?userId=1` is rejected with `400 Bad Request` (`.strict()`). Public `?authorId=1` returns only published, non-deleted posts. Hide Edit/Delete/Unpublish from non-authors; refreshing an unpublished post shows neutral **"Post not found"** with **Back to Home**. |

---

## 3. Required Features, MVP vs. Stretch

### MVP (Core Complete Application)
- ESM backend foundation, Zod-validated `.env`, standardized `{ ok, data }` / `{ ok, error }` envelopes.
- SQLite schema (`users`, `posts`, `tags`, `post_tags`) with `UNIQUE`, `CHECK`, `ON DELETE RESTRICT` (`tag_id`), `ON DELETE CASCADE` (`post_id`), soft delete (`deleted_at`), indexes, and seed script.
- Auth APIs (`register`, `login`, `logout`, `me`) with `bcryptjs` + HttpOnly cookie JWT + `token_version` revocation support.
- Post APIs (`GET /`, `GET /mine`, `GET /:id`, `POST /` draft-only, `PUT /:id` conditional validation + transaction, `PATCH /:id/publish`, `PATCH /:id/unpublish`, `DELETE /:id` soft delete).
- Tag APIs (`GET /`, `POST /` find-or-create, admin `PUT /:id`, admin `DELETE /:id` with `409` if in use).
- All 5 React pages with React Router, `AuthContext`, protected routes, loading/error/empty states, and responsive CSS:
  - Home Page (published cards, search bar, multi-tag OR filter chips, pagination)
  - Blog View Page (safe content rendering, cover image, author name, publication date, tags, Back to Home, neutral 404 screen)
  - Create / Edit Blog Page (title, cover image URL, tag picker 0–10 + inline create, formatting toolbar, live preview, Save as Draft, draft-first Publish Blog)
  - User Dashboard / My Blogs (Drafts vs. Published, View, Edit, Publish/Unpublish, Soft Delete with confirmation)
  - Auth Page (Login & Register with inline Zod error mapping)
- Automated backend tests (Vitest + Supertest), frontend `oxlint` + `vite build`, and manual E2E QA checklist.

### Stretch (After MVP)
- `PATCH /api/posts/:id/restore` + Trash tab in Dashboard (user-facing recovery for soft-deleted posts).
- Password recovery flow (reset tokens + email service + Forgot Password UI).
- Cover image file uploads (Multer + storage) instead of URL input.
- WYSIWYG rich-text editor (e.g., TipTap).
- Refresh-token rotation table for production multi-device sessions.
- Admin Tag Management UI page & Author Profile page (`/authors/:id`).
- Static footer pages (About Us, Contact Us, Privacy Policy).
- `helmet`, `express-rate-limit`, CSRF tokens if deploying cross-domain, and PostgreSQL migration path.

---

## 4. Detailed Architecture & Implementation Plan

### Area 1 — Database Design & Implementation

**Recommended Choice (MVP):** **SQLite** via `better-sqlite3` (matches `*.db` in `.gitignore`, zero external server). Isolate SQL inside `server/src/db/` so migrating to PostgreSQL later stays clean.

**Critical Connection Rule:** Execute `db.pragma("foreign_keys = ON")` on **every** database connection (SQLite disables foreign keys by default).

**Normalized Schema (Refined from `erd.png` + Q1–Q8):**

```sql
PRAGMA foreign_keys = ON;

CREATE TABLE IF NOT EXISTS users (
  id            INTEGER PRIMARY KEY AUTOINCREMENT,
  full_name     TEXT    NOT NULL,
  email         TEXT    NOT NULL UNIQUE COLLATE NOCASE,
  password      TEXT    NOT NULL, -- bcrypt hash only
  role          TEXT    NOT NULL DEFAULT 'user' CHECK (role IN ('user', 'admin')),
  token_version INTEGER NOT NULL DEFAULT 0,
  created_at    TEXT    NOT NULL DEFAULT (datetime('now')),
  updated_at    TEXT    NOT NULL DEFAULT (datetime('now'))
);

CREATE TABLE IF NOT EXISTS posts (
  id               INTEGER PRIMARY KEY AUTOINCREMENT,
  user_id          INTEGER NOT NULL,
  title            TEXT    NOT NULL,
  excerpt          TEXT    NOT NULL DEFAULT '',
  content          TEXT    NOT NULL DEFAULT '', -- may be empty while draft
  image_url        TEXT,
  status           TEXT    NOT NULL DEFAULT 'draft' CHECK (status IN ('draft', 'published')),
  publication_date TEXT,   -- NULL while draft; set on publish / re-publish
  deleted_at       TEXT,   -- NULL while active; ISO timestamp when soft-deleted
  created_at       TEXT    NOT NULL DEFAULT (datetime('now')),
  updated_at       TEXT    NOT NULL DEFAULT (datetime('now')),
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE TABLE IF NOT EXISTS tags (
  id         INTEGER PRIMARY KEY AUTOINCREMENT,
  name       TEXT    NOT NULL UNIQUE COLLATE NOCASE,
  slug       TEXT    NOT NULL UNIQUE,
  created_at TEXT    NOT NULL DEFAULT (datetime('now'))
);

CREATE TABLE IF NOT EXISTS post_tags (
  post_id INTEGER NOT NULL,
  tag_id  INTEGER NOT NULL,
  PRIMARY KEY (post_id, tag_id),
  FOREIGN KEY (post_id) REFERENCES posts(id) ON DELETE CASCADE,
  FOREIGN KEY (tag_id)  REFERENCES tags(id)  ON DELETE RESTRICT
);

CREATE INDEX IF NOT EXISTS idx_posts_public ON posts(status, deleted_at, publication_date DESC);
CREATE INDEX IF NOT EXISTS idx_posts_user_active ON posts(user_id, deleted_at, updated_at DESC);
CREATE INDEX IF NOT EXISTS idx_post_tags_tag_id ON post_tags(tag_id);
```

**Schema Notes:**
- Author info (`id`, `full_name`) is fetched via `JOIN users ON posts.user_id = users.id` (no stale `writer_details` column).
- `UNIQUE` constraints are declared directly in `CREATE TABLE` because SQLite does not support `ALTER TABLE ... ADD CONSTRAINT`.
- `post_tags.tag_id` uses **`ON DELETE RESTRICT`** so deleting an in-use tag is blocked at both DB and API layers (`409 Conflict`).
- `post_tags.post_id` uses **`ON DELETE CASCADE`** for future hard-delete/purge operations; soft delete (`UPDATE posts SET deleted_at = ...`) intentionally keeps `post_tags` intact for recovery.
- Provide `server/src/db/seed.js` with sample users (standard + admin), normalized tags (including tech tags like `C++`, `Node.js`, `React`), and sample published + draft posts.

---

### Area 2 — Backend Development (Node.js & Express)

```text
server/
  src/
    config/env.js             # Zod-validated .env loader
    db/
      connection.js           # better-sqlite3 instance + PRAGMA foreign_keys = ON
      schema.js               # Idempotent tables & indexes
      seed.js                 # Dev seed script
    middleware/
      auth.js                 # requireAuth (checks token_version), optionalAuth, requireRole
      validate.js             # Reusable Zod (.strict()) validator for body/params/query
      errorHandler.js         # Central error mapper (Zod, SQLite constraints, HttpError) + 404
    validators/
      auth.schema.js          # register (8–72 password + confirm), login
      post.schema.js          # draftCreate, draftUpdate, publishedUpdate, listQuery, mineQuery, idParam
      tag.schema.js           # createTag, updateTag, listQuery, idParam
    routes/
      health.routes.js
      auth.routes.js
      post.routes.js
      tag.routes.js
    controllers/
      auth.controller.js
      post.controller.js
      tag.controller.js
    utils/
      jwt.js                  # signToken, verifyToken, getCookieOptions (shared by set/clear)
      slug.js                 # normalizeTagName + toTagSlug (c++ -> cpp, c# -> csharp, etc.)
      excerpt.js              # Auto-derive excerpt when omitted
      httpError.js            # HttpError(status, code, message, details)
    app.js                    # Express app exported for Supertest
    index.js                  # DB init + HTTP server start
```

- Standardized response envelopes `{ ok: true, data, message?, pagination? }` and `{ ok: false, error: { code, message, details? } }`.
- CORS allows only `env.CLIENT_URL` with `credentials: true`.
- Update `.env.example` with `PORT`, `NODE_ENV`, `DB_PATH`, `JWT_SECRET`, `JWT_EXPIRES_IN`, `CLIENT_URL`.

---

### Area 3 — User Registration & Login (Auth)

- **Registration (`POST /api/auth/register`):** Normalize email (`trim().toLowerCase()`), validate `password` (8–72 chars) and `confirmPassword` match via Zod `.strict()`, hash with `bcryptjs`, insert with `role = 'user'`, handle duplicate email with `409 Conflict`, set HttpOnly cookie, return `201`.
- **Login (`POST /api/auth/login`):** Verify hash; return generic `401` (`"Invalid email or password"`) on failure; set HttpOnly cookie with `{ sub: user.id, role: user.role, ver: user.token_version }`.
- **Logout (`POST /api/auth/logout`):** Clear cookie with matching options (and optionally increment `token_version` when authenticated to invalidate stolen tokens immediately).
- **Me (`GET /api/auth/me`):** Return `{ id, full_name, email, role }`; verify `token_version` matches DB so revoked tokens are rejected with `401`.
- **Cookie options:** `httpOnly: true`, `sameSite: "lax"`, `secure: env.NODE_ENV === "production"`, `path: "/"`.

---

### Area 4 — Blog Post CRUD Operations

- **List published (`GET /api/posts`):** Filters `status = 'published' AND deleted_at IS NULL`. Supports `?search=`, `?tag=react,nodejs` (OR via `WHERE EXISTS` so posts never duplicate and pagination `total` stays accurate), `?authorId=`, `?page=`, `?limit=`. Rejects `?status=` or unknown params (`400`).
- **List mine (`GET /api/posts/mine`):** Authenticated; filters `user_id = req.user.id AND deleted_at IS NULL`; supports `?status=all|draft|published`. Rejects `?userId=` with `400` (`.strict()`). Mounted **before** `/:id`.
- **Get one (`GET /api/posts/:id`):** Filters `deleted_at IS NULL`. Published: public, returns `author: { id, full_name }` and `tags: [{ id, name, slug }]`. Draft: author-only; everyone else (including admins) gets `404`.
- **Create (`POST /api/posts`):** Auth required; always creates `status = 'draft'`; rejects protected fields (`status`, `user_id`, etc.) via `.strict()`; relaxed draft validation (empty `content` allowed); validates `tagIds` (0–10 valid IDs) and writes post + `post_tags` inside a `db.transaction()`.
- **Update (`PUT /api/posts/:id`):** Auth + owner required (`401` anon, `403` non-author on published, `404` non-author on draft or any deleted post). Uses Zod `.strict()` to reject protected fields. Applies **draft schema** if `post.status === 'draft'`, or **publish schema** (non-empty `title` & `content`) if `post.status === 'published'`. Replaces `post_tags` atomically when provided (`[]` clears; omitted keeps existing).
- **Delete (`DELETE /api/posts/:id`):** Auth + owner required. Soft-deletes via `UPDATE posts SET deleted_at = datetime('now'), updated_at = datetime('now')`. Repeat delete returns `404`. Preserves `post_tags` rows.

---

### Area 5 — Draft, Publish & Unpublish Functionality

- **Create → Publish Workflow:** Client clicks **Publish Blog** → validates publish rules in UI → if new post, sends `POST /api/posts` (creates draft), immediately saves returned `id` & switches Editor URL to `/edit/:id` (prevents duplicate drafts on retry!) → sends `PATCH /api/posts/:id/publish`.
- **`PATCH /api/posts/:id/publish`:** Author only; rejects deleted/missing/other-user drafts with `404`, other-user published with `403`, already published with `409 Conflict` (protects original `publication_date`), incomplete draft (`!title.trim()` or `!content.trim()`) with `400`. Sets `status = 'published'`, `publication_date = datetime('now')`.
- **`PATCH /api/posts/:id/unpublish`:** Author only; rejects already draft with `409`, non-author published with `403`, draft/deleted with `404`. Sets `status = 'draft'`; immediately hides from public endpoints. Re-publishing later updates `publication_date` to the new publication timestamp.

---

### Area 6 — Tag Management

- **Normalization & Slug Policy:** Trim, collapse whitespace, lowercase comparison. Tech-aware slugifier preserves distinct programming tags (`C++` → `cpp`, `C#` → `csharp`, `Node.js` → `node-js`, `Next.js` → `next-js`). Reject empty normalized output (`400`).
- **`GET /api/tags`:** Public; alphabetical list with `postCount` counting only `p.status = 'published' AND p.deleted_at IS NULL`.
- **`POST /api/tags`:** Logged-in; find-or-create (`201` if created, `200` if existing). On SQLite `UNIQUE` constraint error from concurrent requests, re-`SELECT` and return the existing tag (`200`).
- **`PUT /api/tags/:id`:** Admin role only; regenerates `slug`; returns `409 Conflict` on duplicate name/slug.
- **`DELETE /api/tags/:id`:** Admin role only; enforces `ON DELETE RESTRICT` + explicit check returning `409 Conflict` (`"Cannot delete this tag because it is used by existing posts"`) without exposing private draft counts.

---

### Area 7 — Frontend Development (React + Vite)

```text
client/src/
  api/
    client.js             # Fetch wrapper (credentials: "include", envelope error parser)
    auth.api.js           # register, login, logout, getMe
    posts.api.js          # list, listMine, getById, create, update, publish, unpublish, remove
    tags.api.js           # list, create, update, remove
  context/
    AuthContext.jsx       # user, loading, login, register, logout
  components/
    Navbar.jsx            # BlogCraft nav + user menu + dev API status indicator
    Footer.jsx            # ©2026 | About Us | Contact Us | Privacy Policy
    ProtectedRoute.jsx    # Waits for auth hydration, redirects to /login
    PostCard.jsx          # Cover image, title, author.full_name, excerpt, tags, Read Blog
    TagChip.jsx           # Reusable display / OR-filter pill
    TagSelector.jsx       # Multi-select (max 10) + inline find-or-create tag input
    EditorToolbar.jsx     # Formatting controls (B, I, U, lists, link, image URL)
    BlogPreview.jsx       # Safe Markdown preview (no unsanitized raw HTML)
    ConfirmModal.jsx      # Delete / Unpublish confirmation modal
    StatusBadge.jsx       # Draft / Published badge
    StateFeedback.jsx     # Loading, error, and empty states
  pages/
    HomePage.jsx          # Search, multi-tag OR filter (URL-synced), published grid, pagination
    PostDetailPage.jsx    # Full article, author-only actions, neutral "Post not found" 404
    EditorPage.jsx        # /write & /edit/:id (draft-first publish, safe id capture)
    DashboardPage.jsx     # Drafts & Published tabs, View/Edit/Publish/Unpublish/Delete
    AuthPage.jsx          # Login & Register with inline validation feedback
    NotFoundPage.jsx      # Clean 404 page
  utils/formatDate.js
  styles/global.css
  App.jsx
  main.jsx
```

**Frontend Authorization & UX Rules:**
- Never show Edit, Delete, or Unpublish buttons when `user?.id !== post.author.id`.
- On `/edit/:id`, fetch post first; if `404` or `post.author.id !== user.id`, show neutral access-denied / not-found state instead of the editor form.
- When a reader refreshes an unpublished post URL (`/posts/10`), display a neutral **"Post not found"** message with **Back to Home** (never `"This draft is private"`).
- Render post content with a safe Markdown renderer (`react-markdown`) — no unsanitized `dangerouslySetInnerHTML`.

---

### Area 8 — Frontend & Backend API Integration

- Use existing Vite `/api` proxy (`client/vite.config.js`) for same-origin cookies in dev.
- `api/client.js` sends `credentials: "include"` and converts `{ ok: false, error }` responses into typed errors exposing `status`, `code`, `message`, and Zod `details`.
- `AuthProvider` hydrates session via `GET /api/auth/me` once on mount.
- Sync Home `search`, `tag` (comma-separated OR slugs), and `page` in URL query params (`useSearchParams`).
- Map Zod `details` directly beneath matching inputs on Auth, Editor, and Tag forms.
- Update UI lists only after server confirmation (`200`/`201`).

---

### Area 9 — Testing & Validation

**Automated Backend Tests (Vitest + Supertest with isolated `:memory:` SQLite DB):**
- **Schema / Constraints:** `PRAGMA foreign_keys = ON`, `UNIQUE` email/tag/slug, `ON DELETE RESTRICT` blocking in-use tag delete, `ON DELETE CASCADE` on `post_tags.post_id`.
- **Zod Validators:** `.strict()` rejects extra keys (`user_id`, `status`, `publication_date`, `?userId=`, `?status=draft` on public `/api/posts`), password min 8 / max 72, `confirmPassword` mismatch, empty normalized tags, `tagIds` > 10, `javascript:` URLs.
- **Auth:** Register (`201` / `409`), Login (`200` / `401` generic), `/me` (`200` / `401`), Logout cookie clear with matching flags + `token_version` invalidation.
- **Posts & Draft/Publish:**
  - Public `GET /api/posts` excludes drafts & soft-deleted posts; `?tag=react,nodejs` returns unique posts (OR logic, accurate `total`).
  - `GET /api/posts/mine` returns only JWT user's posts; rejects `?userId=` with `400`.
  - Draft visibility: `404` for anon, non-author, and admin on `GET`, `PUT`, `PATCH`, `DELETE`.
  - Published post ownership: `403` for non-author on `PUT`, `PATCH .../publish`, `PATCH .../unpublish`, `DELETE`.
  - Draft-first `POST` rejects `status: "published"` (`400`); incomplete publish returns `400`; double-publish returns `409` preserving `publication_date`; unpublish → re-publish updates `publication_date`.
  - Editing an already-published post with empty `content` returns `400`.
  - Soft delete returns `200`, then `404` on repeat delete, and preserves `post_tags`.
- **Tags:** Tech slugs (`C++`, `C#`, `Node.js`), concurrent/duplicate `POST /api/tags` returns `200` existing (no `500`), `PUT /api/tags/:id` duplicate returns `409`, admin-only `PUT`/`DELETE` (`403` for normal users), `DELETE` in-use tag returns `409` with no draft count leak.

**Frontend & Security Verification:**
- `client`: `npm run lint` (`oxlint`) and `npm run build` pass cleanly.
- Manual E2E flow: browse public Home → Register → Login + refresh → create WIP draft → save → retry publish (no duplicate drafts) → publish → filter by multi-tag OR → switch to User B (verify no Edit/Delete/Unpublish, `404` on draft, `403` on published API write) → Unpublish as User A → refresh as User B (neutral `"Post not found"`) → Soft delete + verify repeat delete `404`.
- Confirm `.env` and `*.db` are untracked and no secrets/hashes appear in responses or logs.

---

## 5. Development Tasks & Recommended Implementation Order

```mermaid
flowchart TD
    P0["1. Setup: ESM, Env, Deps"]
    P1["2. Database Schema, Constraints & Seed"]
    P2["3. Validation, Error Middleware & Utils"]
    P3["4. Auth APIs & Middleware"]
    P4["5. Post Creation & Draft Management"]
    P5["6. Post Editing & Soft Deletion"]
    P6["7. Publish & Unpublish Lifecycle"]
    P7["8. Tag Management (Unique, RESTRICT, OR Filter)"]
    P8["9. Backend Test Suite"]
    P9["10. Frontend Shell, Auth, Reading & Author UI"]
    P10["11. E2E QA, Lint, Build & Docs Sync"]
    PS["Stretch: Restore/Trash, Password Reset, Uploads"]

    P0 --> P1
    P0 --> P2
    P1 --> P3
    P2 --> P3
    P3 --> P4
    P4 --> P5
    P5 --> P6
    P3 --> P7
    P4 --> P7
    P6 --> P8
    P7 --> P8
    P8 --> P9
    P9 --> P10
    P10 --> PS
```

| Order | Task ID | Task | Depends On | Priority |
|---|---|---|---|---|
| 1 | **T0.1–T0.4** | Convert server to ESM (`app.js`/`index.js`), install BE/FE deps, update `.env.example` & `config/env.js` | — | MVP |
| 2 | **T1.1–T1.2** | Create SQLite schema (`PRAGMA foreign_keys = ON`, `deleted_at`, `token_version`, `UNIQUE`, `ON DELETE RESTRICT`) & `seed.js` | T0.3 | MVP |
| 3 | **T2.1–T2.2** | Build `httpError.js`, `errorHandler.js`, Zod `.strict()` `validate.js`, `jwt.js`, `slug.js` (tech-aware), `excerpt.js` | T0.2–T0.3 | MVP |
| 4 | **T3.1–T3.2** | Implement Auth APIs (`register`, `login`, `logout`, `me`) + `requireAuth` (`token_version`), `optionalAuth`, `requireRole` | T1.1, T2.1–T2.2 | MVP |
| 5 | **T4.1–T4.2** | Implement draft-first `POST /api/posts`, `GET /api/posts/mine` (`.strict()`), `GET /api/posts`, `GET /api/posts/:id` (draft `404`) | T3.2 | MVP |
| 6 | **T5.1–T5.2** | Implement `PUT /api/posts/:id` (conditional draft/publish validation + tx) & `DELETE /api/posts/:id` (soft delete) | T4.2 | MVP |
| 7 | **T6.1–T6.2** | Implement `PATCH /api/posts/:id/publish` (`409` on repeat) & `PATCH /api/posts/:id/unpublish` | T5.2 | MVP |
| 8 | **T7.1–T7.2** | Implement Tag APIs (`GET`, find-or-create `POST`, admin `PUT`/`DELETE` with `409`) & OR multi-tag filter (`WHERE EXISTS`) | T3.2, T4.2 | MVP |
| 9 | **T8.1** | Write Vitest + Supertest integration & validation suite covering Q1–Q8 rules | T6.2, T7.2 | MVP |
| 10 | **T9.1–T9.4** | Build React layout, `api/client.js`, `AuthContext`, `AuthPage`, `HomePage`, `PostDetailPage`, `EditorPage` (safe ID capture), `DashboardPage` | T0.4, T8.1 | MVP |
| 11 | **T10.1–T10.2** | Run tests, `oxlint`, `vite build`, manual E2E QA checklist, and sync `README.md` | T9.4 | MVP |
| 12 | **S1–S5** | Stretch: `PATCH /api/posts/:id/restore` + Trash UI, password recovery, file uploads, admin tag UI, `helmet` + rate limiting | T10.2 | Stretch |
