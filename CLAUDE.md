# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

task-board is a task management application built with React (Vite).

### Features

- Add a task via text input
- Toggle a task's completed/incomplete state via a checkbox
- Delete a task
- Display completed tasks in gray
- Tasks persist in `localStorage` and survive a page reload

## Commands

- `npm install` — install dependencies
- `npm run dev` — start the Vite dev server
- `npm run build` — production build
- `npm run preview` — preview the production build locally

## Architecture

- `src/App.jsx` renders `TaskBoard`, the single top-level feature component.
- `src/components/TaskBoard.jsx` owns all task state (`{ id, text, completed }[]`) via `useState` and passes handlers (`onAdd`/`onToggle`/`onDelete`) down. State is initialized from and synced to `localStorage` (key `task-board:tasks`) so tasks survive a reload; there is no server-side store.
- `src/components/TaskForm.jsx`, `TaskList.jsx`, `TaskItem.jsx` are presentational children driven entirely by props from `TaskBoard`.
- Completed styling is applied via the `task-item--completed` class in `src/components/TaskBoard.css`, toggled from `task.completed`.

## Deployment

- Deployed to GitHub Pages at `https://sakaguchi-zit.github.io/task-board/` via `.github/workflows/deploy.yml`, which builds and publishes `dist/` on every push to `main`.
- `vite.config.js` sets `base: '/task-board/'` to match the project-page subpath; if the repo is ever renamed, update this to match.
- One-time repo setting required (not automatable from here): in GitHub, Settings → Pages → Source → "GitHub Actions".

## Git Workflow

- Every time code is changed, commit the change and push it to GitHub. Do not leave changes uncommitted/unpushed at the end of a task.
- Use clear, descriptive commit messages that explain why the change was made.
