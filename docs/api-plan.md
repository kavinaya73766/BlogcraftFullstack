# BlogCraft - API Planning

> **Updated after `/grill-me` design review (Q1–Q8).** This document is the source of truth for REST endpoints, validation, authorization, status codes, and response formats.

## 1. Introduction

API (Application Programming Interface) allows the React frontend to communicate with the Node.js and Express backend.

BlogCraft uses REST APIs (JSON) to manage users, blog posts, and tags.

### Standard Response Envelopes

All endpoints use one consistent response format:

- **Success:**
  ```json
  {
    "ok": true,
    "data": {},
    "message": "Optional message",
    "pagination": {
      "page": 1,
      "limit": 9,
      "total": 42,
      "totalPages": 5
    }
  }
  ```
- **Error:**
  ```json
  {
    "ok": false,
    "error": {
      "code": "VALIDATION_ERROR",
      "message": "Clear human-readable message",
      "details": [
        { "field": "email", "message": "Invalid email address" }
      ]
    }
  }
  ```

### Standard Public Data Shapes

- **Author (public):** Only `{ "id": 1, "full_name": "Author Name" }`. Never expose `password`, `email`, `role`, or tokens on public post responses.
- **Tag:** `{ "id": 1, "name": "React", "slug": "react" }` (plus `postCount` on `GET /api/tags`, counting only **published, non-deleted** posts).

---

## 2. Authentication APIs

Authentication uses JWT stored in an **HttpOnly cookie** (`httpOnly: true`, `sameSite: "lax"`, `secure: NODE_ENV === "production"`, `path: "/"`). Always pass the **exact same cookie options** to `res.clearCookie()` on logout.

| Method | Endpoint | Access | Validation (Zod `.strict()`) | Success / Key Errors |
|--------|----------|--------|------------------------------|----------------------|
| POST | `/api/auth/register` | Public | `fullName` (2–100 chars), `email` (trimmed, lowercased, valid email), `password` (8–72 chars), `confirmPassword` (must match `password`) | `201` creates user (`role: "user"`), hashes password (`bcryptjs`), sets auth cookie. `409` if normalized email exists. `400` on validation error. |
| POST | `/api/auth/login` | Public | `email` (trimmed, lowercased), `password` (non-empty, max 72 chars) | `200` sets auth cookie, returns safe current user (`id`, `full_name`, `email`, `role`). `401` generic `"Invalid email or password"`. |
| POST | `/api/auth/logout` | Public / Auth | — | `200` clears auth cookie with matching cookie options. (MVP: short JWT expiry + optional `token_version` bump; Production: revoke refresh token.) |
| GET | `/api/auth/me` | Logged-in | — | `200` returns authenticated user (`id`, `full_name`, `email`, `role`). `401` if unauthenticated or token expired/invalid. |

> **Security Notes:**
> - Passwords are capped at 72 chars because `bcryptjs` silently truncates inputs longer than 72 bytes.
> - Only deploy `sameSite: "none"` if frontend and backend are truly cross-origin in production, paired with explicit CSRF protection and an allowlisted CORS `origin` with `credentials: true`.

---

## 3. Blog Post APIs

All post queries exclude **soft-deleted** posts (`deleted_at IS NULL`).

| Method | Endpoint | Access | Purpose & Rules |
|--------|----------|--------|-----------------|
| GET | `/api/posts` | Everyone | List **published, non-deleted posts only**. Supports `?search=`, `?tag=react,nodejs` (**OR** logic using `WHERE EXISTS` / `DISTINCT` so posts never duplicate), `?authorId=`, `?page=`, `?limit=`. Rejects unknown params such as `?status=draft` with `400`. |
| GET | `/api/posts/mine` | Logged-in | List the authenticated user's own non-deleted posts (identified strictly from verified JWT). Supports `?status=all\|draft\|published`, `?page=`, `?limit=`. Rejects client-supplied `?userId=` with `400` (`.strict()`). Registered **before** `/:id`. |
| GET | `/api/posts/:id` | Public / Author | View a single non-deleted post. Published post: visible to everyone (returns safe `author: { id, full_name }` and `tags: [{ id, name, slug }]`). Draft post: visible **only to its author**; anonymous, non-author, and admin requests receive `404 Not Found` (`"Post not found"`). |
| POST | `/api/posts` | Logged-in | **Always creates a draft (`status: "draft"`).** Rejects `status`, `user_id`, `writer_details`, `publication_date`, `created_at`, `updated_at`, `deleted_at` (`.strict()`). Draft validation allows empty `content`, optional `imageUrl` (`http`/`https`), and `tagIds` (0–10 unique valid IDs). Runs inside a DB transaction. Returns `201`. |
| PUT | `/api/posts/:id` | Post author only | Update editable fields (`title`, `content`, `excerpt`, `imageUrl`, optional `tagIds`). Rejects protected/unknown fields (`.strict()`), including `user_id`, `writer_details`, `status`, `publication_date`, `created_at`, `deleted_at`. Server sets `updated_at`. Applies **draft validation** if currently `draft`, or **publish validation** (non-empty `title` & `content`) if currently `published`. Replaces `post_tags` atomically in a transaction when `tagIds` is provided (`[]` clears all; omitted keeps existing). |
| PATCH | `/api/posts/:id/publish` | Post author only | Transition `draft` → `published`. Requires non-empty `title` & `content` (`400` if missing). Sets `publication_date` to current timestamp on first publish / re-publish after unpublish. Returns `200`. Already published returns `409 Conflict` (preserves original `publication_date`). |
| PATCH | `/api/posts/:id/unpublish` | Post author only | Transition `published` → `draft`. Immediately hides post from public endpoints (visitors refreshing receive `404`). Already draft returns `409 Conflict`. Returns `200`. |
| DELETE | `/api/posts/:id` | Post author only | **Soft delete:** sets `deleted_at = datetime('now')` while preserving `post_tags` rows for recovery. Never auto-deletes tags. Returns `200` on first delete and `404` on repeat delete. |
| PATCH | `/api/posts/:id/restore` *(Stretch / Optional)* | Post author only | Clears `deleted_at` on the author's own soft-deleted post (restores post and its preserved `post_tags` as a `draft`). |

### Post Status Code Matrix

| Action / Scenario | Anonymous | Non-author (Published) | Non-author (Draft / Deleted) | Author (Own) |
|---|---|---|---|---|
| `GET /api/posts` | `200` (published only) | `200` (published only) | `200` (published only) | `200` (published only) |
| `GET /api/posts/mine` | `401` | — | — | `200` (own non-deleted; `400` if `?userId=`) |
| `GET /api/posts/:id` | `200` (pub) / `404` (draft/del) | `200` (pub) | `404` | `200` (active) / `404` (deleted) |
| `POST /api/posts` | `401` | — | — | `201` (always draft) |
| `PUT /api/posts/:id` | `401` | `403` | `404` | `200` (`400` on validation/strict error) |
| `PATCH /api/posts/:id/publish` | `401` | `403` | `404` | `200` (`400` incomplete / `409` already published) |
| `PATCH /api/posts/:id/unpublish` | `401` | `403` | `404` | `200` (`409` already draft) |
| `DELETE /api/posts/:id` | `401` | `403` | `404` | `200` (`404` if already deleted) |

---

## 4. Tag APIs

Tag names are normalized (trim, collapse extra spaces, lowercase comparison). Slug generation preserves programming terms (`c++` → `cpp`, `c#` → `csharp`, `node.js` → `node-js`) and rejects names that normalize to empty (`400`).

| Method | Endpoint | Access | Purpose & Rules |
|--------|----------|--------|-----------------|
| GET | `/api/tags` | Everyone | View all tags sorted alphabetically, with `postCount` counting **only published, non-deleted posts**. Supports optional `?search=`. |
| POST | `/api/tags` | Logged-in | **Find-or-create:** creates a new unique tag (`201 Created`) or returns the existing matching tag (`200 OK`, including on `UNIQUE` constraint race conditions). Never returns `500` on duplicate. |
| PUT | `/api/tags/:id` | Admin role only | Rename a tag (`name` & regenerated `slug`). Returns `409 Conflict` if the new name/slug duplicates another tag. |
| DELETE | `/api/tags/:id` | Admin role only | Delete an unused tag. Returns **`409 Conflict`** if still referenced by existing posts (`ON DELETE RESTRICT`). Error message must **not** leak private draft counts. |

---

## 5. API Permissions Summary

| Action | Permission |
|--------|------------|
| View published, non-deleted posts | Everyone |
| View draft posts | Post author only (admins excluded; others get `404`) |
| View own dashboard posts (`/api/posts/mine`) | Logged-in user (own posts only via JWT) |
| Create posts (as draft) | Logged-in users |
| Edit posts | Post author only |
| Delete posts (soft delete) | Post author only |
| Publish / Unpublish posts | Post author only |
| View tags | Everyone |
| Create tags | Logged-in users |
| Edit tags | Admin role only |
| Delete tags (when unused) | Admin role only |

---

## 6. Important Rules

1. Only registered, authenticated users can create blog posts.
2. Users can edit only their own non-deleted posts; ownership is verified from the JWT, never from the request body.
3. Users can delete only their own posts (soft delete via `deleted_at`; `404` on repeat delete).
4. Draft posts must not be visible to other users, anonymous visitors, or admins (`404 Not Found` on single-post endpoints; excluded from public lists, search, pagination totals, and tag counts).
5. Published, non-deleted posts can be viewed by everyone with safe public author fields (`id`, `full_name`) only.
6. Duplicate tags must be prevented via normalization + database-level `UNIQUE` constraints (`COLLATE NOCASE` name and unique `slug`).
7. All API requests must validate `body`, `params`, and `query` using Zod `.strict()` and return standardized JSON errors.
8. Protected APIs must check authentication (`401`) and authorization (`403` for non-author on published posts; `404` for drafts/deleted posts).
9. `POST /api/posts` always creates a draft; publishing requires non-empty `title` and `content` via `PATCH /api/posts/:id/publish`.
10. Post creation/update + `post_tags` updates must execute inside a single database transaction (0–10 tags per post).

---

## 7. Technology Used

- **Frontend:** React.js (Vite, React Router)
- **Backend:** Node.js, Express.js (ES modules)
- **Database:** SQLite (`better-sqlite3`, `PRAGMA foreign_keys = ON`)
- **Validation:** Zod (`.strict()` on body/params/query)
- **Authentication:** `bcryptjs` + JWT in HttpOnly cookie
- **API Style:** REST API
- **Data Format:** JSON
