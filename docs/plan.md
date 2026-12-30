# BlogCraft — Detailed Implementation Plan

> **Status:** Planning only (no application code created or modified yet).  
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
| API Plan | REST endpoints for Auth, Posts, and Tags, plus permissions and 8 core rules. | `docs/api-plan.md` |
| Workspace Rules | Mandates small steps, REST conventions, Zod validation, `.env` security, separation of frontend/backend, reusable components, and proper error handling. | `.agent/rules.md` |
| Frontend Scaffold | React 19.3.1 + Vite 8.4.5 with `/api` dev proxy to `http://localhost:5000`, `Navbar.jsx` health-check badge, and starter `App.jsx`. | `client/` |
| Backend Scaffold | Express 5.3.0 + `cors` + `dotenv`, exposing `GET /api/health`. | `server/` |
| Environment & Git Hygiene | `.gitignore` excludes `node_modules/`, `.env`, `*.db`, and `dist/`. `.env.example` contains `PORT=5000`. | `.gitignore`, `.env.example` |

### 1.2 Technical Issues & Gaps Found

These items should be resolved early because they will otherwise block development or cause inconsistencies:

1. **ESM vs. CommonJS Mismatch (Blocker):** `server/package.json` specifies `"type": "module"`, while `server/src/index.js` uses `require(...)`. Starting the server will fail until `server/src/index.js` is switched to ES module `import` syntax (recommended, to match the frontend and modern Node.js).
2. **Missing Required Dependencies:**
   - **Backend (`server/`):** Missing `zod` (required by `.agent/rules.md`), database driver (e.g., `better-sqlite3`), password hashing (`bcryptjs`), auth (`jsonwebtoken`, `cookie-parser`), and optionally `helmet` / `express-rate-limit` / `vitest` + `supertest`.
   - **Frontend (`client/`):** Missing `react-router-dom` (for multi-page routing). Optional: a Markdown renderer or safe HTML sanitizer if supporting rich text formatting.
3. **Express 5 Compatibility:** `server/` uses Express `^5.3.0`. Async route errors forward automatically to error middleware without wrappers, and wildcard catch-all routes must use Express 5 syntax (e.g., `app.use((req, res) => ...)` instead of `app.get("*", ...)`).
4. **Incomplete `.env.example`:** Currently only defines `PORT=5000`. Needs documented keys for `DB_PATH`, `JWT_SECRET`, `JWT_EXPIRES_IN`, `CLIENT_URL`, and `NODE_ENV`.
5. **ERD Refinements Needed:**
   - `USER` needs `created_at`, `updated_at`, `role` (`'user' | 'admin'`, default `'user'`), and a `UNIQUE` constraint on `email`.
   - `POST` stores `writer_details` as a string; better to derive author info (`full_name`, `id`) by joining `USER` so names never go stale. Add `excerpt` (for the Home card brief intro in `week2_planning.md`), constrain `status` to `'draft' | 'published'`, and keep `publication_date` nullable until published.
   - `TAG` needs a `UNIQUE` constraint (case-insensitive) and optional `slug` to enforce Rule #6 ("Duplicate tags should not be created").
   - `POST_TAG` needs a composite primary key `(post_id, tag_id)` and `ON DELETE CASCADE` foreign keys.
   - Use concrete SQL types instead of generic `string` labels from the diagram.
6. **API Plan Gaps to Close:**
   - Add `GET /api/auth/me` so the React frontend can restore session state on reload.
   - Add `GET /api/posts/mine` (supporting `?status=draft|published`) so the Dashboard can load the logged-in user's drafts and published posts.
   - Define query parameters on `GET /api/posts` (`?search=`, `?tag=`, `?page=`, `?limit=`) to support search and topic filtering from `project-brief.md` and `week2_planning.md`.
   - Add `PATCH /api/posts/:id/unpublish` (or allow reverting to draft in stretch/MVP) for better Dashboard control.
   - Clarify permissions for `DELETE /api/tags/:id` (listed as an endpoint, missing in the permissions table) and define "Authorized users" for `PUT /api/tags/:id` (recommend: `admin` role or creator check for MVP).
7. **Missing Wireframes & Minor Naming Notes:**
   - Wireframes exist for Home, Post Details, and Editor. **Dashboard (My Blogs)** and **Auth (Login/Register)** do not have wireframes yet.
   - Wireframes display `"Blockcraft"` in the navbar header — standardize all UI text to **"BlogCraft"**.
   - Prompt refers to `week2-planning.md`; the actual file in the repo is `docs/week2_planning.md`.
8. **Starter CSS Cleanup:** `client/src/index.css` contains default Vite centering (`text-align: center`, fixed `1126px` `#root` container) and dark/light defaults that should be replaced with BlogCraft layout styles when building the UI.

---

## 2. Required Features Mapping

| Feature | Source Doc | Notes |
|---|---|---|
| User registration (Full Name, Email, Password, Confirm Password) | `week2_planning.md`, `api-plan.md` | Validate password match client-side & server-side with Zod; hash password before storing. |
| User login & logout | `week2_planning.md`, `api-plan.md` | JWT session via HttpOnly cookie (recommended) or Bearer token; clear cookie on logout. |
| Session persistence (`GET /api/auth/me`) | Needed for React Auth | Restores authenticated user state on refresh. |
| Home Page blog listing | `week2_planning.md`, Home wireframe | Shows published posts only: cover image, title, author, brief intro/excerpt, tags, Read Blog button. |
| Blog Search & Tag Filtering | `project-brief.md`, `week2_planning.md`, Home wireframe | Search by title/content keyword and filter by tag. |
| Blog View Page (Post Details) | `week2_planning.md`, Post Details wireframe | Heading, cover image, author name, publication date, tags, full content, Back to Home link. |
| Create & Edit Blog Page | `week2_planning.md`, Editor wireframe | Title, cover image URL, tag selection/creation, content editor, formatting toolbar, live preview, Save as Draft, Publish Blog. |
| Draft & Publish Workflow | `api-plan.md`, `week2_planning.md` | Drafts visible to author only; published posts visible to everyone; `PATCH /api/posts/:id/publish`. |
| User Dashboard (My Blogs) | `week2_planning.md` | Shows user's own posts separated into Drafts and Published, with View, Edit, Publish/Unpublish, and Delete actions. |
| Tag Management | `api-plan.md`, `project-brief.md` | View all tags, create unique tags, edit/delete (authorized users), attach/detach tags on posts. |
| Shared Navbar & Footer | Wireframes, `Navbar.jsx` | Links: Brand (`BlogCraft`), Home, My Blogs, Write Blog, Login/Logout; keep/move API status indicator for dev mode; footer with `©2026`, About, Contact, Privacy placeholders. |
| Password Recovery | `week2_planning.md` | Listed on Login page; deferred to Stretch (needs email service or token reset flow). |

---

## 3. MVP vs. Stretch Features

### MVP (Must-Have for Complete Working App)
- Fix backend ESM setup, `.env.example`, and structured Express architecture.
- SQLite database schema (`users`, `posts`, `tags`, `post_tags`) with constraints, foreign keys, indexes, and seed script.
- Zod validation middleware for request `body`, `params`, and `query` with standardized JSON errors.
- Auth APIs: `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/auth/me` using `bcryptjs` + JWT in HttpOnly cookie.
- Post APIs: `GET /api/posts` (published + `?search=` + `?tag=` + pagination), `GET /api/posts/mine`, `GET /api/posts/:id` (draft access restricted to author), `POST /api/posts`, `PUT /api/posts/:id`, `DELETE /api/posts/:id`, `PATCH /api/posts/:id/publish`.
- Tag APIs: `GET /api/tags`, `POST /api/tags` (logged-in, case-insensitive uniqueness), `PUT /api/tags/:id` & `DELETE /api/tags/:id` (authorized/admin role check).
- All 5 React pages with React Router, `AuthContext`, protected routes, loading/error/empty states, and responsive CSS:
  - Home Page (grid of cards, search bar, tag filter chips)
  - Blog View Page
  - Create / Edit Blog Page (title, cover image URL, tag picker, content editor with basic Markdown toolbar + live preview, Save as Draft, Publish)
  - User Dashboard / My Blogs (Drafts vs. Published tabs/sections, edit/delete/publish actions with confirmation)
  - Auth Page (Login & Register tabs/routes with inline validation)
- Automated API integration tests + Zod unit tests + manual end-to-end UI checklist.

### Stretch (Nice-to-Have After MVP Is Solid)
- Password recovery flow (forgot-password token generation, reset page, and email adapter).
- Direct image file uploads (e.g., Multer + local/cloud storage) instead of cover image URLs.
- Rich-text WYSIWYG editor (e.g., TipTap) replacing basic Markdown formatting toolbar.
- Unpublish action (`PATCH /api/posts/:id/unpublish`) to move published posts back to draft.
- Author profile page (bio, avatar, list of published posts by author).
- Admin tag management UI page (for renaming/deleting tags and moderating duplicate topics).
- Static footer pages (About Us, Contact Us, Privacy Policy) instead of simple modal/placeholder text.
- Pagination / infinite scroll polish, reading time estimate, and dark/light theme toggle.
- Rate limiting (`express-rate-limit`), security headers (`helmet`), and CI test workflow.
- Database migration path from SQLite to PostgreSQL (e.g., via Drizzle/Prisma/Knex) for production deployment.

---

## 4. Detailed Architecture & Implementation Plan by Area

### Area 1 — Database Design & Implementation

**Recommended Choice (MVP):** **SQLite** via `better-sqlite3` (fast, zero-server local setup, already aligned with `*.db` in `.gitignore`). Keep SQL standard and isolated inside `server/src/db/` and repository/service modules so migrating to PostgreSQL later stays straightforward.

**Normalized Schema (Refined from `docs/blogcraft-erd/erd.png`):**

```sql
PRAGMA foreign_keys = ON;

CREATE TABLE IF NOT EXISTS users (
  id          INTEGER PRIMARY KEY AUTOINCREMENT,
  full_name   TEXT    NOT NULL,
  email       TEXT    NOT NULL UNIQUE COLLATE NOCASE,
  password    TEXT    NOT NULL, -- bcrypt hash only
  role        TEXT    NOT NULL DEFAULT 'user' CHECK (role IN ('user', 'admin')),
  created_at  TEXT    NOT NULL DEFAULT (datetime('now')),
  updated_at  TEXT    NOT NULL DEFAULT (datetime('now'))
);

CREATE TABLE IF NOT EXISTS posts (
  id               INTEGER PRIMARY KEY AUTOINCREMENT,
  user_id          INTEGER NOT NULL,
  title            TEXT    NOT NULL,
  excerpt          TEXT    NOT NULL DEFAULT '',
  content          TEXT    NOT NULL,
  image_url        TEXT,
  status           TEXT    NOT NULL DEFAULT 'draft' CHECK (status IN ('draft', 'published')),
  publication_date TEXT,   -- NULL while draft; ISO timestamp set when published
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
  FOREIGN KEY (tag_id)  REFERENCES tags(id)  ON DELETE CASCADE
);

CREATE INDEX IF NOT EXISTS idx_posts_status_pubdate ON posts(status, publication_date DESC);
CREATE INDEX IF NOT EXISTS idx_posts_user_id ON posts(user_id);
CREATE INDEX IF NOT EXISTS idx_post_tags_tag_id ON post_tags(tag_id);
```

**Design Notes:**
- Author details (`id`, `full_name`) are retrieved via `JOIN users ON posts.user_id = users.id` — never expose `users.email` publicly (unless intentionally shown) and never expose `users.password`.
- `COLLATE NOCASE` + normalized lowercase `slug` prevent duplicate tags like `"React"` vs. `"react"`.
- Provide a repeatable `server/src/db/seed.js` script with sample users (one `user`, one `admin` with documented dev credentials), tags (Technology, Programming, Education, Web Dev), and a mix of published + draft posts.
- Wrap post creation/update + `post_tags` replacement in a SQLite transaction to keep relations atomic.

---

### Area 2 — Backend Development (Node.js & Express)

**Proposed Folder Structure:**

```text
server/
  src/
    config/
      env.js              # Loads & validates .env variables with Zod
    db/
      connection.js       # SQLite initialization & foreign_keys pragma
      schema.js           # Creates tables & indexes idempotently
      seed.js             # Sample dev data script
    middleware/
      auth.js             # requireAuth, optionalAuth, requireRole
      validate.js         # Reusable Zod validator for body/params/query
      errorHandler.js     # Central error formatter & 404 handler
    validators/
      auth.schema.js      # register, login schemas
      post.schema.js      # createPost, updatePost, listPostsQuery, idParam
      tag.schema.js       # createTag, updateTag, idParam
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
      jwt.js              # signToken, verifyToken, cookie options
      slug.js             # toSlug helper for tags
      excerpt.js          # Auto-generate excerpt if omitted
      httpError.js        # Custom HttpError(status, code, message)
    app.js                # Builds Express app (exported for Supertest)
    index.js              # Calls db init & starts HTTP listener
```

**Standardized API Conventions:**
- **Success:** `{ ok: true, data: ... }` (or `{ ok: true, data: [...], pagination: { page, limit, total, totalPages } }` for list endpoints).
- **Error:** `{ ok: false, error: { code: "VALIDATION_ERROR", message: "...", details: [...] } }`.
- **CORS:** Configure `origin: env.CLIENT_URL` with `credentials: true` (required for HttpOnly cookies).
- **Environment:** Update `.env.example` with `PORT`, `NODE_ENV`, `DB_PATH`, `JWT_SECRET`, `JWT_EXPIRES_IN`, and `CLIENT_URL`. Keep `.env` untracked.
- **Keep `/api/health` working** and optionally report DB connectivity status.
- Separating `app.js` from `index.js` makes automated API testing with Supertest clean without binding a live port.

---

### Area 3 — User Registration & Login (Auth)

**Approach:** `bcryptjs` (salt rounds `10`–`12`) + JWT stored in an **HttpOnly, SameSite=Lax** cookie (`Secure` in production). This avoids exposing tokens to XSS via `localStorage` and works smoothly through the Vite `/api` proxy.

| Endpoint | Access | Validation (Zod) | Behavior |
|---|---|---|---|
| `POST /api/auth/register` | Public | `fullName` (2–100 chars), `email` (valid email, trimmed/lowercased), `password` (min 8 chars), `confirmPassword` (matches `password`) | Rejects duplicate email with `409 Conflict`. Hashes password, inserts user (`role = 'user'`), sets auth cookie, returns `201` with safe user object (`id`, `fullName`, `email`, `role`). |
| `POST /api/auth/login` | Public | `email`, `password` (non-empty) | Looks up user; uses generic `"Invalid email or password"` (`401`) on failure to prevent account enumeration. Sets auth cookie, returns `200` with safe user object. |
| `POST /api/auth/logout` | Public/Auth | — | Clears auth cookie, returns `200`. |
| `GET /api/auth/me` | Auth | — | Uses `requireAuth`. Returns current safe user object (`200`) or `401`. |

**Middleware:**
- `requireAuth`: Reads & verifies JWT cookie; attaches `req.user = { id, role, fullName, email }`; returns `401` if missing/invalid/expired.
- `optionalAuth`: Attaches `req.user` if a valid cookie is present, otherwise leaves it `null` (used by `GET /api/posts/:id` so an author can view their own draft while anonymous users get blocked).
- `requireRole("admin")`: Returns `403 Forbidden` if user lacks required role.

---

### Area 4 — Blog Post CRUD Operations

| Endpoint | Access | Validation (Zod) | Behavior |
|---|---|---|---|
| `GET /api/posts` | Public | Query: `search` (optional), `tag` (slug or id, optional), `page` (default `1`), `limit` (default `9`, max `50`) | Returns **published posts only**, newest `publication_date` first, with author summary, excerpt, image URL, and tags array. |
| `GET /api/posts/mine` | Auth | Query: `status` (`all` \| `draft` \| `published`, optional) | Returns all posts belonging to `req.user.id`, sorted by `updated_at DESC`. Registered **before** `/:id` route so `"mine"` isn't parsed as an ID. |
| `GET /api/posts/:id` | Public / Author | Param: positive integer `id` | Returns post with author details & tags. If `status === 'draft'`, only allow when `req.user?.id === post.user_id`; otherwise return `404` (avoids leaking draft existence). |
| `POST /api/posts` | Auth | Body: `title` (3–150 chars), `content` (non-empty), `excerpt` (optional, max 300), `imageUrl` (optional valid `http/https` URL), `status` (`'draft'` \| `'published'`, default `'draft'`), `tagIds` (optional array of unique positive ints) | Validates all `tagIds` exist. Sets `publication_date` only if created as `'published'`. Runs inside transaction with `post_tags`. Returns `201`. |
| `PUT /api/posts/:id` | Author only | Param `id` + Body fields (same validation as create, or allow partial update) | Verifies ownership (`post.user_id === req.user.id`; else `403`). Updates post fields, replaces `post_tags` atomically, updates `updated_at`. If status changes from `'draft'` to `'published'`, sets `publication_date`. |
| `DELETE /api/posts/:id` | Author only | Param `id` | Verifies ownership (`403` if not author, `404` if missing). Deletes post (cascades `post_tags`). Returns `200`. |

**Security Checks:**
- Never trust `user_id` sent in request body; always take `req.user.id` from the verified JWT.
- Validate `imageUrl` scheme (`http:` or `https:` only) to block `javascript:` URLs.
- Use parameterized SQL queries exclusively to prevent SQL injection.

---

### Area 5 — Draft & Publish Functionality

- **Status Lifecycle:**
  - `draft` (default): Editable and viewable **only by the post author**. Excluded from `GET /api/posts` and hidden from other users on `GET /api/posts/:id`.
  - `published`: Viewable by **everyone** on Home and Blog View pages; has a non-null `publication_date`.
- **Dedicated Publish Endpoint:**
  - `PATCH /api/posts/:id/publish` (`requireAuth`, author only):
    - If post doesn't exist → `404`.
    - If `post.user_id !== req.user.id` → `403`.
    - Sets `status = 'published'`, `publication_date = COALESCE(publication_date, datetime('now'))`, `updated_at = datetime('now')`.
    - Returns `200` with updated post. (Idempotent if already published.)
- **Optional Stretch Endpoint:**
  - `PATCH /api/posts/:id/unpublish` (`requireAuth`, author only): Reverts `status` back to `'draft'`.
- **UI Touchpoints:**
  - **Editor Page:** Two explicit submit buttons matching the wireframe: **Save as Draft** (`status: "draft"`) and **Publish Blog** (`status: "published"`), plus live **Blog Preview** panel.
  - **Dashboard (My Blogs):** Separate sections/tabs for **Drafts** and **Published** posts with status badge, quick **Publish** button on drafts, **Edit**, **View**, and **Delete** buttons.

---

### Area 6 — Tag Management

| Endpoint | Access | Validation (Zod) | Behavior |
|---|---|---|---|
| `GET /api/tags` | Public | Optional `?search=` | Returns all tags sorted alphabetically, optionally including published post count (`postCount`). |
| `POST /api/tags` | Auth | `name` (2–40 chars, trimmed) | Generates normalized `slug`. Rejects duplicates (case-insensitive name or slug) with `409 Conflict`. Returns `201`. |
| `PUT /api/tags/:id` | Authorized (`admin` role) | Param `id`, `name` (2–40 chars) | Rejects duplicate names (`409`), updates `name` & `slug`. Returns `200`. |
| `DELETE /api/tags/:id` | Authorized (`admin` role) | Param `id` | Deletes tag (cascades `post_tags` join rows, leaves posts intact). Returns `200`. |

> **Permission Note:** `api-plan.md` specifies "Authorized users" for editing tags and omits `DELETE /api/tags/:id` from the permissions table. Standardizing both `PUT` and `DELETE` to `admin` role in MVP prevents one user from renaming or deleting tags used by other authors' posts. Any logged-in user can still **create** new tags and **assign** tags to their own posts.

---

### Area 7 — Frontend Development (React + Vite)

**Proposed Folder Structure:**

```text
client/src/
  api/
    client.js             # Fetch wrapper (credentials: "include", JSON parsing, error mapping)
    auth.api.js           # register, login, logout, getMe
    posts.api.js          # list, getById, listMine, create, update, remove, publish
    tags.api.js           # list, create, update, remove
  context/
    AuthContext.jsx       # Current user, loading state, login/register/logout actions
  components/
    Navbar.jsx            # BlogCraft nav (Home, My Blogs, Write Blog, Login/User menu) + dev API badge
    Footer.jsx            # ©2026 | About Us | Contact Us | Privacy Policy
    ProtectedRoute.jsx    # Redirects unauthenticated users to /login (preserves target path)
    PostCard.jsx          # Cover image, title, author, excerpt, tags, Read Blog link
    TagChip.jsx           # Reusable tag display / filter pill
    TagSelector.jsx       # Multi-select + inline "create tag" input for Editor
    EditorToolbar.jsx     # Formatting controls (B, I, U, lists, link, image URL) matching wireframe
    BlogPreview.jsx       # Safe rendered preview panel (no unsafe raw HTML injection)
    ConfirmModal.jsx      # Reusable delete confirmation dialog
    StatusBadge.jsx       # Draft / Published pill for Dashboard
    StateFeedback.jsx     # Loading spinner, error alert, empty state components
  pages/
    HomePage.jsx          # Search bar, tag filters, responsive post card grid, pagination
    PostDetailPage.jsx    # Full article view, cover image, author, publication date, tags, Back to Home
    EditorPage.jsx        # Create (/write) & Edit (/edit/:id) reusing one form component
    DashboardPage.jsx     # My Blogs with Drafts & Published sections and management actions
    AuthPage.jsx          # Login (/login) & Register (/register) forms with inline validation
    NotFoundPage.jsx      # Clean 404 fallback page
  utils/
    formatDate.js         # Readable date formatting (e.g., 28 Dec 2026)
  styles/
    global.css            # Design tokens, typography, responsive layout reset
  App.jsx                 # BrowserRouter & route definitions
  main.jsx                # Root wrapped in AuthProvider
```

**Routes:**
- `/` → `HomePage` (public)
- `/posts/:id` → `PostDetailPage` (public for published; author-only for drafts)
- `/login` → `AuthPage` (login mode)
- `/register` → `AuthPage` (register mode)
- `/dashboard` → `DashboardPage` (protected)
- `/write` → `EditorPage` (create mode, protected)
- `/edit/:id` → `EditorPage` (edit mode, protected; verifies author match)
- `*` → `NotFoundPage`

**Content Safety & Rendering:**
- Render user-written post content safely (Markdown renderer with HTML disabled or strict sanitization) instead of unsanitized `dangerouslySetInnerHTML`, preventing XSS while supporting the toolbar actions (Bold, Italic, Lists, Links, Images) from `Editor Page.drawio.png`.

---

### Area 8 — Frontend & Backend API Integration

1. **Same-Origin Dev Proxy:** Leverage existing `client/vite.config.js` proxy (`/api` → `http://localhost:5000`) so HttpOnly cookies work seamlessly without cross-origin cookie issues in development.
2. **Centralized API Client (`client/src/api/client.js`):**
   - Sends `credentials: "include"` on every request.
   - Automatically parses JSON responses and throws structured errors carrying `status`, `code`, `message`, and field-level `details` from Zod.
   - Maps `401` on protected calls cleanly (redirects/prompts login).
3. **Auth Hydration:** `AuthProvider` calls `GET /api/auth/me` once on app mount; `ProtectedRoute` waits for `loading === false` before redirecting so logged-in users don't flicker to `/login` on refresh.
4. **Search & Filter Sync:** Store Home page `search`, `tag`, and `page` in URL query parameters (`useSearchParams`) so filtered views are shareable and survive page reloads.
5. **UX States:** Every API-backed page handles **loading**, **error** (with retry button or inline validation messages), and **empty** states (e.g., "No posts match your search", "No drafts yet — write your first blog").
6. **Optimistic vs. Safe Mutations:** Refetch or update local state only after server confirms success (e.g., delete removes row after `200 OK`; publish moves post from Drafts to Published with updated `publication_date`).
7. **Server Errors → Form Feedback:** Map Zod `details` array (`field`, `message`) directly beneath matching inputs on Auth, Editor, and Tag creation forms.

---

### Area 9 — Testing & Validation

**Automated Tests (Backend — Vitest or Node test runner + Supertest):**
- **Schema / Validator Unit Tests:** Verify Zod schemas reject invalid emails, short/mismatched passwords, empty titles, bad URLs (`javascript:`), invalid statuses, non-numeric `:id` params, and invalid pagination queries.
- **Auth Integration Tests:**
  - Register succeeds (`201`), sets cookie, never returns `password`.
  - Duplicate email returns `409`.
  - Login succeeds (`200`) / fails with wrong password (`401`, generic message).
  - `/api/auth/me` returns user when authenticated, `401` when logged out.
  - Logout clears cookie.
- **Posts & Draft/Publish Integration Tests:**
  - Anonymous `GET /api/posts` returns only published posts (never drafts).
  - `?search=` and `?tag=` filter accurately.
  - `GET /api/posts/:draftId` returns `404` for anonymous and other users, `200` for author.
  - Creating/editing/deleting/publishing requires auth (`401`).
  - Editing/deleting/publishing another user's post returns `403`.
  - `PATCH /api/posts/:id/publish` flips status to `'published'` and sets `publication_date`.
  - `GET /api/posts/mine` returns only the logged-in user's posts and supports `?status=`.
- **Tag Integration Tests:**
  - `GET /api/tags` works publicly.
  - `POST /api/tags` requires auth (`401`), creates unique tag (`201`), rejects case-insensitive duplicates (`409`).
  - `PUT` / `DELETE /api/tags/:id` reject non-admin users (`403`) and allow admin (`200`).
  - Deleting a tag cascades `post_tags` without deleting associated posts.
- Use a temporary in-memory (`:memory:`) or isolated test `.db` file so tests never corrupt dev data.

**Frontend Verification & Checks:**
- `npm run lint` (`oxlint`) passes with zero errors in `client/`.
- `npm run build` succeeds cleanly in `client/`.
- Manual end-to-end UI checklist across desktop & mobile widths:
  1. Visit Home while logged out → only published posts visible; search & tag filter work.
  2. Register a new account → redirected/logged in; refresh preserves session.
  3. Create a draft with tags and preview → appears only in My Blogs → Drafts, hidden from Home & other users.
  4. Edit the draft → changes persist; try invalid inputs → clear inline validation errors shown.
  5. Publish the draft → moves to Published tab, appears on Home & Blog View with author and date.
  6. Log in as a second user → cannot see first user's drafts or edit/delete first user's published posts.
  7. Delete a post from Dashboard → confirmation modal appears; removed after confirmation.
  8. Logout → protected routes redirect to `/login`.

**Security & Rule Compliance Checklist (`.agent/rules.md`):**
- No secrets, passwords, or `.db` files committed to Git (`git status` check).
- Password hashes never appear in API responses or logs.
- All endpoints validate `body`, `params`, and `query` with Zod.
- All SQL queries use bound parameters.
- REST HTTP verbs and status codes follow conventions (`200`, `201`, `400`, `401`, `403`, `404`, `409`).

---

## 5. Development Tasks, Order of Implementation & Dependencies

### Phased Dependency Graph

```mermaid
flowchart TD
    P0["Phase 0: Fix Server ESM, Config & Deps"]
    P1["Phase 1: Database Schema & Seed"]
    P2["Phase 2: Validation & Error Middleware"]
    P3["Phase 3: Auth Backend (Register/Login/Me)"]
    P4["Phase 4: Tag Backend (CRUD & Uniqueness)"]
    P5["Phase 5: Post Backend (CRUD, Draft/Publish, Search)"]
    P6["Phase 6: Backend API Integration Tests"]
    P7["Phase 7: Frontend Shell, Router, API Client & Auth UI"]
    P8["Phase 8: Public UI (Home, Search/Filter, Blog View)"]
    P9["Phase 9: Author UI (Editor, Preview, Tags, Dashboard)"]
    P10["Phase 10: End-to-End QA, Lint, Build & Docs Sync"]
    PS["Stretch Phase: Uploads, Password Reset, Admin Tags, Unpublish"]

    P0 --> P1
    P0 --> P2
    P1 --> P3
    P2 --> P3
    P3 --> P4
    P3 --> P5
    P4 --> P5
    P5 --> P6
    P0 --> P7
    P3 --> P7
    P5 --> P8
    P7 --> P8
    P4 --> P9
    P5 --> P9
    P7 --> P9
    P8 --> P9
    P6 --> P10
    P9 --> P10
    P10 --> PS
```

### Detailed Task Breakdown & Dependency Table

| Task ID | Phase | Task | Key Deliverables | Depends On | Priority |
|---|---|---|---|---|---|
| **T0.1** | Setup | Convert `server/src/index.js` to ESM & split `app.js` / `index.js` | Working `npm run dev` on port 5000 with `/api/health` | — | MVP |
| **T0.2** | Setup | Install backend dependencies (`zod`, `better-sqlite3`, `bcryptjs`, `jsonwebtoken`, `cookie-parser`, dev: `vitest`, `supertest`) | Updated `server/package.json` | T0.1 | MVP |
| **T0.3** | Setup | Update `.env.example` & create `server/src/config/env.js` (Zod-validated) | Safe env loading with clear startup errors | T0.2 | MVP |
| **T0.4** | Setup | Install frontend dependencies (`react-router-dom`, safe Markdown renderer e.g. `react-markdown`) | Updated `client/package.json` | — | MVP |
| **T1.1** | DB | Create `connection.js` & `schema.js` (`users`, `posts`, `tags`, `post_tags`, indexes, constraints) | Auto-initialized SQLite DB (ignored by `.gitignore`) | T0.3 | MVP |
| **T1.2** | DB | Create `server/src/db/seed.js` & npm script `seed` | Repeatable dev seed data (users, admin, tags, posts) | T1.1 | MVP |
| **T2.1** | Core BE | Build `httpError.js`, `errorHandler.js` (including Express 5 404 handler), and `validate.js` (Zod middleware) | Uniform `{ ok, error }` response format | T0.2 | MVP |
| **T2.2** | Core BE | Build `utils/jwt.js`, `utils/slug.js`, `utils/excerpt.js` | Reusable helpers for tokens, slugs, excerpts | T0.3 | MVP |
| **T3.1** | Auth BE | Implement `auth.schema.js`, `auth.middleware.js` (`requireAuth`, `optionalAuth`, `requireRole`) | Auth & RBAC guards ready | T1.1, T2.1, T2.2 | MVP |
| **T3.2** | Auth BE | Implement `auth.controller.js` & `auth.routes.js` (`register`, `login`, `logout`, `me`) | Complete Auth REST API with HttpOnly cookie JWT | T3.1 | MVP |
| **T4.1** | Tags BE | Implement `tag.schema.js`, `tag.controller.js`, `tag.routes.js` | Public `GET`, auth `POST` (unique), admin `PUT`/`DELETE` | T3.1 | MVP |
| **T5.1** | Posts BE | Implement `post.schema.js`, `post.controller.js`, `post.routes.js` (`GET /`, `GET /mine`, `GET /:id`, `POST`, `PUT`, `DELETE`) | Full CRUD with transactions, author checks, search, tag filter, pagination | T3.1, T4.1 | MVP |
| **T5.2** | Posts BE | Implement `PATCH /api/posts/:id/publish` & draft visibility rules | Complete draft/publish lifecycle | T5.1 | MVP |
| **T6.1** | BE Tests | Write Vitest + Supertest suite covering Auth, Tags, Posts, Draft/Publish, ownership, and Zod errors | Green automated backend test run (`npm test`) | T3.2, T4.1, T5.2 | MVP |
| **T7.1** | FE Shell | Reset starter CSS in `styles/global.css`, create `Footer.jsx`, `StateFeedback.jsx`, `ConfirmModal.jsx`, `StatusBadge.jsx`, `TagChip.jsx` | Clean design system & reusable primitives | T0.4 | MVP |
| **T7.2** | FE Shell | Build `api/client.js`, `auth.api.js`, `posts.api.js`, `tags.api.js` | Centralized API layer with credentials & error parsing | T0.4, T3.2 | MVP |
| **T7.3** | FE Shell | Implement `AuthContext.jsx`, `ProtectedRoute.jsx`, updated `Navbar.jsx` (fix `"BlogCraft"` name + links + user menu), and `App.jsx` routes | Navigation & session hydration working | T7.1, T7.2 | MVP |
| **T7.4** | FE Auth | Build `AuthPage.jsx` (`/login` & `/register`) with client/server validation feedback | Users can register, login, stay signed in, and logout | T7.3 | MVP |
| **T8.1** | FE Public | Build `PostCard.jsx` & `HomePage.jsx` (search bar, tag filter chips, URL-synced query params, pagination) | Visitors browse/search/filter published blogs | T5.1, T7.3 | MVP |
| **T8.2** | FE Public | Build `PostDetailPage.jsx` (safe content rendering, cover image, author, date, tags, Back to Home) | Visitors read full articles; authors view own drafts | T5.2, T8.1 | MVP |
| **T9.1** | FE Author | Build `EditorToolbar.jsx`, `BlogPreview.jsx`, `TagSelector.jsx` (multi-select + create new tag) | Reusable editor widgets matching wireframe | T4.1, T7.1 | MVP |
| **T9.2** | FE Author | Build `EditorPage.jsx` for `/write` (create) and `/edit/:id` (update) with Save as Draft & Publish buttons | Authors create/edit/preview/publish posts | T5.2, T9.1, T7.4 | MVP |
| **T9.3** | FE Author | Build `DashboardPage.jsx` (`/dashboard` — Drafts & Published sections, View/Edit/Publish/Delete) | Authors organize and control their blogs | T5.2, T7.4, T9.2 | MVP |
| **T10.1** | QA | Run full backend test suite, `client` `oxlint` + `vite build`, manual E2E checklist, and security check | Production-ready MVP with zero known blockers | T6.1, T8.2, T9.3 | MVP |
| **T10.2** | Docs | Update `docs/api-plan.md` & `README.md` with final endpoints, setup steps, env vars, and seed credentials | Accurate documentation matching implementation | T10.1 | MVP |
| **S1** | Stretch | Add `PATCH /api/posts/:id/unpublish` + Dashboard button | Revert published post to draft | T10.1 | Stretch |
| **S2** | Stretch | Image file upload endpoint (Multer) + Editor upload UI | Direct cover image uploads | T10.1 | Stretch |
| **S3** | Stretch | Password recovery flow (token reset + Login UI link) | Forgot/reset password feature | T10.1 | Stretch |
| **S4** | Stretch | Admin Tag Management page & static About/Contact/Privacy pages | Complete admin & footer UX | T10.1 | Stretch |
| **S5** | Stretch | Add `helmet`, `express-rate-limit`, and PostgreSQL migration guide | Production hardening & scaling | T10.1 | Stretch |

---

## 6. Recommended Execution Strategy (Small Steps)

Following `.agent/rules.md` (*"Work in small steps. Make small and focused changes"*):

1. **Milestone 1 — Working Backend Foundation (`T0.1`–`T2.2`):** Server boots cleanly with ESM, SQLite tables initialize, seed script populates data, and Zod/error middleware are tested.
2. **Milestone 2 — Auth & Core APIs (`T3.1`–`T6.1`):** All endpoints from `docs/api-plan.md` (plus `/auth/me` and `/posts/mine`) work and pass automated integration tests before building complex UI.
3. **Milestone 3 — Frontend Shell & Auth (`T7.1`–`T7.4`):** Clean layout, routing, Navbar/Footer, and working login/register flow end-to-end.
4. **Milestone 4 — Reading & Writing Flows (`T8.1`–`T9.3`):** Home search/filter, Post Detail, Editor with preview & tags, and My Blogs Dashboard.
5. **Milestone 5 — Polish & Verification (`T10.1`–`T10.2`):** Full QA pass, lint/build verification, security check, and documentation sync.
6. **Milestone 6 — Stretch Enhancements (`S1`–`S5`):** Pick individually after MVP is demo-ready.

---

## 7. Quick Decisions to Confirm Before Coding

1. **Database:** Confirm **SQLite (`better-sqlite3`)** for local MVP (matches `*.db` in `.gitignore`) vs. PostgreSQL or MongoDB.
2. **Auth Token Storage:** Confirm **JWT in HttpOnly cookies** (recommended) vs. `Authorization: Bearer` header.
3. **Tag Edit/Delete Permissions:** Confirm restricting `PUT /api/tags/:id` and `DELETE /api/tags/:id` to **`admin` role** while letting any logged-in user create tags.
4. **Cover Images in MVP:** Confirm **image URL input** for MVP (file upload as Stretch).
5. **Password Recovery:** Confirm keeping password recovery as a **Stretch** feature rather than blocking MVP.
