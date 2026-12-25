# AGENTS.md

sparrow-ai-tech: the Astro 5 / React / Tailwind portfolio site for sparesparrow, published to GitHub Pages at https://sparesparrow.github.io/sparrow-ai-tech/. Its voice agent's API is in the separate repo `sparrow-ai-tech-api`.

## Commands

Use pnpm, as CI does (`packageManager` in `package.json` pins the version).

| Command | Note |
|---|---|
| `pnpm install --frozen-lockfile --ignore-scripts` | without `--ignore-scripts`, the postinstall step downloads Playwright browsers and system packages |
| `pnpm run dev` | local site |
| `pnpm run lint`, `pnpm run test`, `pnpm run build` | what CI runs on a pull request. Lint has about 50 known warnings and no errors |
| `pnpm run check` | Astro type check, not in CI. It had 34 errors on 2026-12-25, so compare with `main` |
| `pnpm run test:e2e` | Cypress, not in CI |

## Publishing

- Every push to `main` deploys the live site (`deploy.yml`). Open a pull request and leave the merge to the user. `pnpm run deploy` publishes too, so do not run it.
- The production base path is `/sparrow-ai-tech/`. Build internal links with `src/utils/url.js`.

## Content

- The site must agree with the CV. The published copy is `public/cv/Vojtech_Spacek_CV.pdf`; the master is a Markdown file on the user's computer, so say which copies a change leaves out of date.
- Texts about the user's career, LinkedIn and applications: skill `linkedin-career` in `.claude/skills/`.
- `backend/` is a separate Python service with its own CI; the site does not need it.

## Prompts and profiles

`.mcp.json` installs the `mcp-prompts` server with profiles `software-dev,agent-workflow`. The server is the global `@sparesparrow/mcp-prompts` package (>= 4.5.0, where the `sdlc` templates are in `software-dev`, `agent-workflow` and the retro also in `learning-loop`). `mcp-prompts profiles` lists the profiles; `mcp-prompts catalog --profile <a,b>` shows exactly what an install serves. Profiles are views: a profile only hides prompts, it never copies them.

| When | Prompt |
|---|---|
| Starting a change | `sdlc-slice-brief` |
| Before opening a PR | `pr-description`, `checkpoint-review` (trigger `pull-request`) |
| Reviewing | `sdlc-review-brief`, `code-review-checklist` |
| Before merging | `sdlc-local-gate` |
| After every merged PR | `sdlc-retro` |

Nothing in this repo needs a narrower profile. Czech texts that quote libertarian sources belong to the `liberty-citations` skill, not to this site's server.
