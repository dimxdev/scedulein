# Scedulein

Scedulein is a cat-themed daily schedule app for recording weekly routines, with accounts and reminders. The daily dashboard highlights the activity that is ongoing, next, and missed, and users can create routine schedules for many days at once as well as one-off dated tasks.

It is built with React 19, TypeScript, Vite, and Tailwind CSS, using Zustand for state and Supabase (PostgreSQL and authentication) as an optional backend. It is packaged as an installable PWA. Users can try it in guest mode, and the data can be moved to a cloud account when they sign up.

The statistics page shows a 7 day chart, a 12 week heatmap, completion per category, and streaks, while the cat mascot reacts to progress. Reminders use browser notifications while the app is open, and data can be backed up to JSON.

**Live demo:** https://scedulin.vercel.app

## Screenshots

<p align="center">
  <img src="docs/screenshots/scedulein-1.webp" width="100%" alt="Scedulein" />
</p>
<p align="center">
  <img src="docs/screenshots/scedulein-2.webp" width="49%" alt="Scedulein" />
</p>

## Features

- Daily checklist highlighting ongoing, next, and missed activities
- Weekly routine schedules and one-off tasks
- Copy schedules between days and custom categories
- Statistics: 7 day chart, heatmap, and streaks
- Guest mode whose data moves to an account on sign up
- PWA with light and dark themes and reminders

## Tech stack

React · TypeScript · TailwindCSS · Zustand · Supabase · PWA
