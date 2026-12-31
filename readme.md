# Com: Student Life Dashboard Tracker

A student productivity dashboard built with **React 19**, **TypeScript**, **Vite 8**, **Tailwind CSS v4**, and **Supabase** (`@supabase/supabase-js`). The web application lives in the `app/` directory.

## Implemented Features

- **Authentication & Route Guards:** Email/password login and registration (`LoginPage`, `RegisterPage`) backed by Supabase Auth (`AuthProvider`, `useAuth`), protected by `RequireAuth` (`/`) and `GuestOnlyRoute` (`/login`, `/register`).
- **Modular 3-Column Dashboard (`DashboardPage` + `DashboardLayout`):**
  - **Subjects (`SubjectsPanel` + `useSubjects`):** Create, list, inline-edit, and delete subjects in Supabase (`subjects` table).
  - **Notes (`NotesPanel` + `useNotes`):** Subject-linked notes CRUD (`notes` table).
  - **Assignments (`AssignmentsPanel` + `useAssignments`):** Track coursework and deadlines linked to subjects (`assignments` table).
  - **Calendar (`CalendarPanel` + `useEvents`):** Date-based schedule/event management and daily assignment overview (`events` table).

## Directory Layout

```text
Com/
├── .env.example                # Root env template (copy into app/.env for Vite)
├── readme.md
└── app/                        # Vite + React + TypeScript application root
    ├── package.json            # Dependencies & npm scripts
    ├── vite.config.ts
    └── src/
        ├── App.tsx             # Route definitions (/, /login, /register)
        ├── database.types.ts   # Generated Supabase Database TypeScript definitions
        ├── lib/supabase.ts     # Supabase client reading VITE_SUPABASE_URL & VITE_SUPABASE_ANON_KEY
        ├── context/            # AuthContext, AuthProvider
        ├── hooks/              # useAuth, useSubjects, useNotes, useAssignments, useEvents
        ├── components/         # RequireAuth, GuestOnlyRoute, dashboard/*Panel
        └── pages/              # DashboardPage, LoginPage, RegisterPage
```

## Prerequisites & Setup

- **Node.js** (LTS recommended) and `npm`.
- A **Supabase** project with Auth enabled and tables matching `app/src/database.types.ts` (`subjects`, `notes`, `assignments`, `events`).

1. Configure environment variables for Vite inside `app/.env` (based on `.env.example`):

```env
VITE_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR_ANON_KEY
```

*(Note: `.env.example` also lists `VITE_SUPABASE_PUBLISHABLE_KEY`, though `app/src/lib/supabase.ts` reads `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`.)*

2. Install dependencies and start the dev server from `app/`:

```bash
cd app
npm install
npm run dev
```

## Scripts (`app/`)

```bash
npm run dev       # Start Vite development server
npm run build     # Bundle production app into app/dist/
npm run preview   # Preview production bundle locally
npm run lint      # Run ESLint across app/
```

## Security Notes

- Keep `.env` files with live Supabase keys out of version control and ensure Row Level Security (RLS) policies are enabled on `subjects`, `notes`, `assignments`, and `events` in Supabase.
