# Human-in-the-Loop Ledger (HITL.md)

Project: PlatePilot (Solo Meal Planner Web App)

## Bring the human in for
- Changing the database schema or introducing migrations.
- Adding third-party UI component libraries (e.g., Radix, shadcn).
- Deploying to production platforms or setting up OAuth providers.
- Deleting any existing page layouts or major workflow routes.

## Rulings

### 2026-06-10: Use Supabase Auth instead of custom JWTs
An agent proposed writing custom node JWT authentication logic to avoid Supabase lock-in. The human ruled to stick with Supabase Auth for speed and security, keeping custom auth out of scope for the MVP. This ruling applies to all user account and session management.

### 2026-06-08: Use HSL variables instead of hardcoded tailwind colors
An agent introduced arbitrary tailwind utility classes (like `text-[#3b82f6]`). The human ruled that all styling must utilize the HSL custom properties defined in `variables.css` to allow for clean theme toggling. This applies to all components.

### 2026-06-05: Store drafts in SQLite database
The offline drafts feature grew too complex for localStorage. The human ruled to replace the draft storage mechanism (previously set in the 2026-05-15 ruling) with SQLite via WASM. SQLite is now the single source of truth for offline drafts.

### 2026-05-15: Store drafts in localStorage (Superseded by 2026-06-05)
An agent suggested building a JSON file parser for offline recipe imports. The human ruled that the application must use localStorage as the primary draft database until SQLite is integrated. This applies to all recipe drafts.
