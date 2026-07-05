# Project 2 — Notes App with Authentication

A modern, portfolio-quality note-taking application with Markdown editing, live preview, pin/archive, autosave, and search. No database — all notes are stored in a local JSON file via Node.js `fs/promises`.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 15 (App Router), TypeScript |
| Styling | TailwindCSS, shadcn/ui |
| Authentication | Clerk |
| Markdown Editor | CodeMirror (`@uiw/react-codemirror` + `@codemirror/lang-markdown`) |
| Markdown Preview | `react-markdown` + `remark-gfm` |
| Forms & Validation | React Hook Form + Zod |
| Storage | Local JSON file (`data/notes.json`) via `fs/promises` |
| Toasts | sonner |

---

## Features

- Sign up / Login / Logout via Clerk
- Create, edit, delete notes
- Archive & restore notes
- Pin notes (pinned float to the top)
- Search by title and content (real-time, client-side)
- Sort: pinned first, then by last updated
- Markdown editor with syntax highlighting (CodeMirror)
- Live Markdown preview (split pane, full GFM support)
- Autosave — debounced 1.5s after every keystroke
- Toast notifications for all actions
- Loading skeletons

---

## Prerequisites

- Node.js 20+
- [Clerk account](https://clerk.com) — free tier works

---

## Setup & Run

### 1. Install dependencies

```powershell
cd C:\Users\harinv\notes-app
npm install
```

### 2. Configure environment

```powershell
copy .env.example .env
```

Fill in `.env`:

```env
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/notes
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/notes

NOTES_FILE_PATH=./data/notes.json
```

### 3. Data file (already present in the repo)

```powershell
# If data/notes.json is missing, create it:
mkdir data
echo {} > data\notes.json
```

### 4. Run

```powershell
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

---

## How It Works

```
Data flow (all mutations):
  Client component → Server Action (note.actions.ts)
                   → Zod validation
                   → store.ts (async mutex → read JSON → mutate → write JSON)
                   → revalidatePath("/notes")

Autosave flow:
  NoteEditor (title/content change)
  → useAutosave hook (debounce 1500ms)
  → updateNoteAction Server Action
  → store.ts write
  → "Saved" toast
```

### JSON storage format (`data/notes.json`)

```json
{
  "user_clerk123": [
    {
      "id": "uuid",
      "userId": "user_clerk123",
      "title": "My Note",
      "content": "# Markdown here",
      "isPinned": false,
      "isArchived": false,
      "createdAt": "2026-06-29T10:00:00.000Z",
      "updatedAt": "2026-06-29T10:01:00.000Z"
    }
  ]
}
```

One array per Clerk userId. Easy to migrate — replace `src/lib/store.ts` with any DB client using the same function signatures.

---

## Project Structure

```
src/
  app/
    layout.tsx, page.tsx         Root layout + landing page
    sign-in/, sign-up/           Clerk auth pages
    notes/
      layout.tsx                 Sidebar + Navbar shell
      page.tsx                   All notes grid
      archived/page.tsx          Archived notes grid
      [noteId]/page.tsx          Editor + preview page
  components/
    ui/                          shadcn/ui primitives
    layout/                      Navbar, Sidebar, SearchBar
    notes/                       NoteCard, NotesList, NoteEditor, CreateNoteDialog
    providers.tsx                Tooltip + Toast providers
  lib/
    store.ts                     JSON file CRUD with async in-memory mutex
    validators.ts                Zod schemas + Note type definition
    utils.ts                     cn, formatRelativeTime, stripMarkdown, ActionResult
  actions/
    note.actions.ts              All Server Actions (create, update, delete, archive, restore, pin, unpin)
  hooks/
    use-autosave.ts              Debounced autosave hook
    use-search.ts                Client-side search/filter hook
middleware.ts                    Clerk route protection
data/
  notes.json                     JSON storage file (gitignored)
```

---

## Note Data Model

```typescript
interface Note {
  id: string;          // UUID
  userId: string;      // Clerk userId
  title: string;
  content: string;     // Markdown
  isPinned: boolean;
  isArchived: boolean;
  createdAt: string;   // ISO date string
  updatedAt: string;   // ISO date string
}
```

---

## Available Scripts

| Script | Description |
|---|---|
| `npm run dev` | Start dev server |
| `npm run build` | Production build |
| `npm run start` | Start production server |
| `npm run lint` | Run ESLint |

---

## Docker

```powershell
docker build -t notes-app .
docker run -p 3000:3000 `
  -e NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY="pk_live_..." `
  -e CLERK_SECRET_KEY="sk_live_..." `
  -e NEXT_PUBLIC_CLERK_SIGN_IN_URL="/sign-in" `
  -e NEXT_PUBLIC_CLERK_SIGN_UP_URL="/sign-up" `
  -e NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL="/notes" `
  -e NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL="/notes" `
  -e NOTES_FILE_PATH="/app/data/notes.json" `
  -v C:\your\host\data:/app/data `
  notes-app
```

> **Hosting note:** `notes.json` lives on the local filesystem. Vercel is not suitable. Use Railway, Render, Fly.io, or any VPS with a persistent volume mounted at `/app/data`.

---

## Migrating to a Database

The entire storage layer is isolated in `src/lib/store.ts`. To migrate to Prisma + SQLite or PostgreSQL:

1. Replace `src/lib/store.ts` with a Prisma client that exposes the same exports: `getUserNotes`, `getNote`, `createNote`, `updateNote`, `deleteNote`, `sortNotes`.
2. Add `prisma/schema.prisma` with a `Note` model matching the interface above.
3. Run `npx prisma migrate dev`.

No other files need to change.
