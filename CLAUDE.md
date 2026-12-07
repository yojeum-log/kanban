# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

Run these inside `frontend/`.

- `npm install`
- `npm run dev`: dev server at http://localhost:3000
- `npm run build` / `npm start`: production build and server
- `npm run lint`: ESLint (flat config in `eslint.config.mjs`)
- `npx tsc --noEmit`: type check (no npm script for it)
- `npm test`: Vitest unit tests (jsdom)
- Single file: `npx vitest run lib/board.test.ts`
- Single test: `npx vitest run -t "<test name>"`
- E2E: `npx playwright install chromium` (first time only), then `npm run test:e2e`
- Single E2E test: `npx playwright test -g "<test name>"`
- Playwright starts `npm run dev` itself. It reuses a dev server already on port 3000 unless `CI` is set. Set `CHROMIUM_PATH` to use an installed Chromium.

## Architecture

The repo root holds `AGENTS.md` (requirements and rules), `PLAN.md` (phases and defect log), and `docs/superpowers/specs/` (design docs). All app code is in `frontend/`.

- `app/page.tsx` is a server component with the header and renders `<Board />`. `components/Board.tsx` is a `"use client"` component.
- Board state is one `columns` array (`Column[]` of `{ id, title, cards }`), held in `Board.tsx` and seeded from `lib/initialData.ts`. Nothing is persisted, so a reload returns to the dummy data.
- `lib/board.ts` holds pure, immutable functions (`renameColumn`, `addCard`, `deleteCard`, `findColumn`, `moveCard`). `Board.tsx` calls them inside `setColumns`. `moveCard` takes an `overId` that can be a card id or a column id, and it serves both drag-over and drag-end.
- Drag and drop uses dnd-kit:
  - `handleDragOver` moves a card into another column right away, so the user sees a live preview.
  - `handleDragEnd` reorders cards within a column.
  - `handleDragCancel` restores the snapshot saved in `beforeDrag` at drag start.
  - Because cards move during the drag, `targetColumnId` is the column that currently contains the active card.
  - `DragOverlay` renders `CardContent` from `KanbanCard.tsx`, so the dragged copy matches the card.
- New card ids come from a module-level counter (`new-card-N`). Do not switch to `crypto.randomUUID`: it is undefined on non-secure origins such as an IP address over http, and that crashed the board before.
- Styling uses Tailwind CSS 4. Colors are tokens in `@theme` in `app/globals.css` (`canvas`, `surface`, `raised`, `line`, `silver`, `muted`, `crimson`), so use the tokens instead of raw hex values. Never use crimson for small text.
- `next.config.ts` has a `@tailwindcss/turbopack` loader rule for `*.css`. Keep it when changing the config.

## Tests

- `lib/board.test.ts`: pure logic.
- `components/Board.test.tsx`: React Testing Library with user-event. `vitest.setup.ts` runs cleanup after each test.
- `e2e/board.spec.ts`: browser flows against the dev server.
- Gotchas in E2E tests:
  - dnd-kit gives the card `role="button"`, so select it with `getByRole("button", { exact: true })`.
  - dnd-kit ignores clicks for about 50ms after a drag. Wait about 300ms after a drop before the next click.

## Next.js

`frontend/AGENTS.md` warns that this is Next.js 16 with breaking changes. Read the relevant guide in `frontend/node_modules/next/dist/docs/` before writing code. Do not delete the auto-generated block in `frontend/AGENTS.md`.

## Current state

- `AGENTS.md` describes the MVP, which is the code on `main` and on `black-silver-crimson`.
- The redesign in `docs/superpowers/specs/2026-12-02-kanban-studio-redesign-design.md` is a draft and is not approved. It adds localStorage persistence, Korean UI, a new layout, and Obsidian-style card rendering. Do not implement it until the user approves it. Once it is approved, its decisions override the matching parts of `AGENTS.md`.
