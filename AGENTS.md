# AGENTS.md

Instructions for AI coding agents (Claude, Gemini, Codex, Cursor and others) working in this repository. Human contributors may find them useful too.

## Project

The marketing site and blog for Authvane, a headless, multi-tenant identity and access management server, published at `https://www.authvane.dev`. The server lives in `authvane-dev/authvane`, the documentation at `https://docs.authvane.dev`.

## Stack

1. Astro, fully static output, no adapter.
2. Tailwind CSS v4 through the official Vite plugin. All configuration lives in `src/styles/global.css`; there is no `tailwind.config.*` file.
3. Content collections for the blog (`src/content.config.ts`, posts in `src/content/blog/`).
4. Cloudflare Workers static assets (`wrangler.jsonc`), deployed by `.github/workflows/deploy.yml` on every push to `main`.

## Commands

1. Install: `npm ci`
2. Development server: `npm run dev`
3. Type and template check: `npm run check`
4. Build: `npm run build`
5. Preview with Wrangler: `npm run preview`

## Conventions

1. Style with Tailwind utilities only. Do not add `<style>` blocks or inline `style` attributes to components. Shared rules (`.code-panel`, typography colours, Shiki) live in `src/styles/global.css`.
2. Use the theme utilities (`bg-bg`, `text-text`, `text-muted`, `text-head`, `text-link`, `border-line`, `bg-code`, `text-code-text`, `text-code-key`, `text-code-accent`, `bg-cobalt`, `bg-royal`). Do not write raw hex values in components.
3. Write font sizes as pixel arbitrary values (`text-[15px]`). The preset sizes (`text-sm`, `text-lg`) also change the line height.
4. External addresses live in `src/consts.ts`. Import them from there.
5. Client-side JavaScript is limited to the theme script in `src/layouts/BaseLayout.astro` and the scripts in `ThemeToggle.astro` and `Header.astro`. Do not add islands (`client:*`), UI frameworks, analytics, cookies or third-party scripts.
6. Keep pages accessible: one `<h1>` per page, no skipped heading levels, real `<button>` and `<a>` elements, visible focus, `alt` text on images, `aria-hidden="true"` on decorative SVGs.
7. Pin dependencies to exact versions (`npm install --save-exact`).

## Brand assets

1. The single source of the Authvane brand is `docs/assets/` in `authvane-dev/authvane`. Read `docs/assets/BRAND.md` there before any change that shows the logo or the brand colours.
2. The copies in this repository are `public/brand/`, `public/favicon*` and `public/og/`. Copy files byte for byte from the source; renaming is fine. Never edit, optimise, redraw or recreate them in code or CSS.

## Language

Code, comments, commit messages, documentation and all site copy are written in English.

## Branching

1. Never push directly to `main`, under any circumstances.
2. Do all development on a branch created from `development`.
3. When the work is done, open a pull request (merge request) from that branch into `development`.

## Working rules for agents

1. Before starting, update `development` and create a work branch from it: `git switch development`, `git pull`, then `git switch -c <type>/<short-description>`, where `<type>` is `feat`, `fix`, `docs`, `refactor`, `test` or `chore`.
2. Commit only on that work branch, with Conventional Commits messages (`feat: ...`, `fix: ...`, `docs: ...`).
3. Push only that work branch, then open a pull request from it into `development`. Never push to `main` or `development`, and never merge a pull request yourself; a human reviews and merges it.
4. Never run `git tag`, force-push, `git reset --hard`, or otherwise rewrite the history of a pushed branch.
5. Do not run `wrangler login` or `wrangler deploy`. The site is deployed only by the workflow.
6. Ask before adding a dependency or editing the workflow.
7. Before finishing, run `npm run check` and `npm run build`.
