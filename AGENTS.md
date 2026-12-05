<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

## Verify

- Only scripts are `npm run dev`, `npm run build`, `npm run start`, `npm run lint` (plain `eslint` with a flat config in `eslint.config.mjs`). No tests, typecheck, formatter, CI, or env files exist here; verify with `npm run lint` then `npm run build`.
- README says `app/page.js`; the real entry is `src/app/page.js`.

## Structure

- One client-rendered route (`/`). `src/app/layout.js` owns metadata, fonts, and `next-themes`; `src/app/page.js` composes the sections. No API routes or backend.
- Site content is centralized in `src/data/portfolioData.js` (`personalInfo`, `aboutData`, `skillCategories`, `educationAndExperience`, `projectsData`, `navLinks`). Change copy/data there, not in components.
- `@/*` maps to `./src/*` via `jsconfig.json`; the project is plain JS, not TypeScript.

## Styling and icons

- Tailwind v4 is CSS-first: there is no `tailwind.config.js`. `next.config.mjs` registers `@tailwindcss/turbopack` for CSS; tokens and `@custom-variant dark` live in `src/app/globals.css`. Dark mode is class-based via `next-themes` (`defaultTheme="dark"`, `enableSystem`), so use `dark:` variants, not `prefers-color-scheme`.
- Most icons come from `lucide-react`; brand SVGs are local in `src/components/Icons.jsx`. Skill `icon` strings resolve through the hardcoded map in `Skills.jsx`, and social icons by `social.name` in `Hero.jsx` — update those maps when adding icon names.

## Gotchas

- The contact form is simulated with `setTimeout` in `Contact.jsx`; there is no endpoint to find. Toast and resume-modal state live in `src/app/page.js` and are passed down via `onShowToast` / `onOpenResume`.
- The resume PDF uses `window.print()` from `ResumeModal.jsx`, with `@media print` rules in `globals.css` that hide the site and reveal `#resume-print-area`. Preserve `.no-print`, `#resume-print-area`, `.resume-page-break-avoid`, and the print utilities when editing the modal or styles, or printing will break.
