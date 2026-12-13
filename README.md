**English** | [Bahasa Indonesia](README.id.md)

# Scedulein

Scedulein is a cat-themed daily schedule app for recording weekly routines. The dashboard shows today's checklist and highlights the activity that is ongoing, the next one, and the ones that were missed. Users can create routine schedules for several days at once, add one-off tasks with a date, and get reminders. The app is packaged as an installable PWA. It is a single-page web app, and the interface text is in Indonesian.

The app can be used without an account in guest mode, where data stays in the browser's `localStorage`. After signing up, the guest data can be moved to a cloud account on Supabase and synced between devices. If Supabase is not configured, the app falls back to guest mode.

**Live demo:** https://scedulin.vercel.app

## Screenshots

<p align="center">
  <img src="docs/screenshots/scedulein-1.webp" width="100%" alt="Scedulein" />
</p>
<p align="center">
  <img src="docs/screenshots/scedulein-2.webp" width="49%" alt="Scedulein" />
</p>

## Features

- Daily checklist that highlights ongoing, next, and missed activities.
- Weekly routine schedules (several days at once) and one-off dated tasks, with an optional end time and note.
- Edit schedules, and delete with an Undo option.
- Copy the schedule of one day to other days, and custom categories and presets.
- Statistics: a 7 day chart, a 12 week heatmap, completion per category, and streaks.
- A cat mascot that reacts to progress (a crown for streaks of 7 days or more).
- Reminders: browser notifications while the app is open, and Web Push notifications even when the app is closed (signed-in users only).
- Export and import of JSON backups, and moving guest data into a cloud account.
- Light and dark themes, and an installable PWA.

## Tech stack

| Part | Technology |
|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS 3, React Router, Zustand, lucide-react |
| PWA | `vite-plugin-pwa` and Workbox, with a custom service worker (`src/sw.ts`) |
| Backend (optional) | Supabase: PostgreSQL, authentication, an Edge Function (Deno), `pg_cron` and `pg_net` |
| Push | Web Push with VAPID keys, sent by the `send-reminders` Edge Function |
| Tooling | Bun, oxlint |
| Hosting | Vercel |

## How it works

| Mode | When | Storage |
|---|---|---|
| Guest | "Try guest mode" button, or Supabase is not configured | `localStorage` on this device |
| Cloud | Signed in with an account | Supabase (synced across devices) |

For push reminders, the browser registers a push subscription in the `push_subscriptions` table, `pg_cron` calls the `send-reminders` Edge Function every minute, the function sends a Web Push for schedules that are about to start, and the service worker shows the notification. On iPhone and iPad, push needs iOS 16.4 or newer and the app installed through Add to Home Screen.

## Project structure

```
scedulein/
├── frontend/                  # React app
│   └── src/
│       ├── pages/             # Dashboard, ManageSchedule, Stats, Settings, Login, Register
│       ├── components/        # Layout, ScheduleForm, MascotCat, modals, and others
│       ├── store/             # Zustand stores (auth, data, theme, toast)
│       ├── lib/               # dataService, stats, reminders, push, guestMigration, transfer
│       └── sw.ts              # Service worker
├── backend/
│   ├── schema.sql             # Fresh database schema
│   ├── migrations/            # 002_v2.sql, 003_push.sql
│   └── push-cron.template.sql # Cron schedule template
└── supabase/functions/send-reminders/   # Edge Function that sends push notifications
```

## Getting started

Prerequisite: [Bun](https://bun.sh).

```bash
cd frontend
bun install
cp .env.example .env     # optional: set the two variables below
bun run dev              # http://localhost:5173
```

Environment variables (both optional; without them the app runs in guest mode): `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`.

Other scripts: `bun run build` (type check and production build), `bun run lint` (oxlint), `bun run preview`.

### Setting up Supabase (optional)

- New database: run `backend/schema.sql` in the Supabase SQL Editor. For a database from before v2, run `backend/migrations/002_v2.sql` once.
- Push reminders: run `backend/migrations/003_push.sql`, enable the `pg_cron` and `pg_net` extensions, deploy the `send-reminders` Edge Function with "Verify JWT" turned off (it is protected by an `x-cron-secret` header), set the secrets `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, and `CRON_SECRET` (and optionally `VAPID_SUBJECT`), then run `backend/push-cron.template.sql` after filling in its placeholders. The public VAPID key is also embedded in `frontend/src/lib/push.ts`, so update both places if you change it.

## Context

Personal project: a routine tracker with a cat theme, with an optional cloud backend and reminders.
