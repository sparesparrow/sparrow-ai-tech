# AGENTS.md

sparrow-ai-tech: the Astro 5 / React / Tailwind portfolio site for sparesparrow, published to GitHub Pages. Scripts are in `package.json` (`npm run dev`, `build`, `lint`, `type-check`); tests are Cypress and Jest.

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
