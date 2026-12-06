# Flowboard

Flowboard is a collaborative whiteboard. Teams sign in, pick an organization, and draw on shared boards in real time — cursors, selection, and undo included.

Board metadata (titles, favorites, search) lives in Convex. The canvas itself is a Liveblocks room, so everyone in the same organization sees the same strokes as they happen.

## Features

- **Organizations.** Boards belong to a Clerk organization. Switching orgs switches the board list.
- **Board library.** Create, rename, delete, and search boards. Star boards to keep a personal favorites list.
- **Live canvas.** Select, text, sticky notes, rectangles, ellipses, and freehand drawing, plus color, resize, multi-select, undo, and redo.
- **Presence.** Other people on the board show up as colored cursors with their name and avatar.
- **Access check.** Joining a room requires a signed-in user whose current organization owns that board.

## Stack

| | |
|---|---|
| App | [Next.js 15](https://nextjs.org) (App Router), React 18, TypeScript |
| Auth and orgs | [Clerk](https://clerk.com) |
| Board data | [Convex](https://www.convex.dev) |
| Realtime canvas | [Liveblocks](https://liveblocks.io) |
| UI | Tailwind CSS, Radix UI, Lucide, Sonner |

## How it fits together

```
Browser
  │
  ├─ Clerk          sign-in, session, active organization
  ├─ Convex         boards, favorites, search
  └─ Liveblocks     layers, cursors, history
        ▲
        └── /api/liveblocks-auth
              checks the board's org against the Clerk session,
              then issues a room token
```

A board’s Liveblocks room id is its Convex document id. Opening `/board/[boardid]` loads the board, then joins that room.

## Project layout

```
app/
  (dashboard)/          organization home: sidebar, search, board grid
  board/[boardid]/      canvas and drawing tools
  api/liveblocks-auth/  room authorization
  room.tsx              Liveblocks provider
convex/
  schema.ts             boards, userFavorites, layers
  board.ts              create, rename, favorite, delete
  boards.ts             list and search
  auth.config.js        Clerk issuer trusted by Convex
components/             shared UI and modals
middleware.ts           Clerk route protection
```

## Prerequisites

- Node.js 20
- A [Clerk](https://dashboard.clerk.com) application with **Organizations** enabled
- A [Convex](https://dashboard.convex.dev) project
- A [Liveblocks](https://liveblocks.io/dashboard) project (secret key)

## Setup

**1. Install**

```bash
npm install
```

**2. Environment**

Create `.env.local` in the project root:

```bash
NEXT_PUBLIC_CONVEX_URL=https://<deployment>.convex.cloud
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
LIVEBLOCKS_SECRET_KEY=sk_...
```

| Variable | Source |
|---|---|
| `NEXT_PUBLIC_CONVEX_URL` | Convex dashboard, or written for you by `npx convex dev` |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Clerk → API keys |
| `CLERK_SECRET_KEY` | Clerk → API keys. Used by middleware and the Liveblocks auth route. |
| `LIVEBLOCKS_SECRET_KEY` | Liveblocks → API keys. Server-only. Do not prefix it with `NEXT_PUBLIC_`. |

**3. Connect Clerk to Convex**

Convex only accepts sessions from the Clerk instance named in `convex/auth.config.js`. Replace the `domain` there with your Clerk Frontend API URL (Clerk → Configure → Domains), for example `https://your-app.clerk.accounts.dev`.

In the Clerk dashboard, create a JWT template named `convex` using Convex’s Clerk integration. The Convex client sends that token on every request.

**4. Start Convex and the app**

In one terminal, push the schema and functions (leave this running while you develop):

```bash
npx convex dev
```

In another:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Sign in, create or select an organization, then create a board. Open the same board in a second browser to see both cursors.

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Next.js dev server |
| `npm run build` | Production build |
| `npm run start` | Serve the production build |
| `npm run lint` | ESLint |
| `npm run type-check` | `tsc --noEmit` |
| `npm run format` | Prettier write |

`npm install` installs a Husky pre-commit hook that runs ESLint and Prettier on staged files.

## Production

```bash
npm run build
npm run start
```

Set the same four environment variables in the host. CI (`.github/workflows/ci.yml`) expects them as GitHub Actions secrets when it builds.
