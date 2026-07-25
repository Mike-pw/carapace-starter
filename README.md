# my-carapace-site

A [carapace-cms](https://www.npmjs.com/package/carapace-cms) site — a
git-native blog with no headless CMS and no API layer between content and
site. Posts are pre-sanitized HTML + JSON metadata sidecars, living in a
separate content repo, pulled in and read straight from disk at build time.
An MCP server is the only writer to that content repo.

This repo is thin by design: entry files, config, and `wrangler.toml`s only.
All the actual logic (the sanitizer, build orchestrator, MCP server, Workers)
lives in the `carapace-cms` npm package — customize by overriding a file at
the same conventional path in this repo, never by editing `node_modules`
directly.

## Getting started

```bash
npm install
npm run dev
```

Copy `.env.example` to `.env.local` and fill in `CONTENT_REPO` if you're
pointing at a real content repo rather than a local sibling checkout at
`../content`.

## Content

Content lives in a separate sibling repo, not committed here.
`carapace pull-content` (run automatically as part of `npm run dev`/`build`)
clones or pulls it into `content/` (see `CONTENT_REPO`/`CONTENT_REPO_TOKEN`
in `.env.example`).

Content is organized into **collections** — `blog` (posts), `docs`, and
`tokens` (site-wide design values, a singleton) — each its own top-level
directory in the content repo. Every entry-style collection follows
`content/<collection>/slug/`:

- `index.html` — sanitized on every read
- `index.json` — metadata: `title`, `date`, optional `draft`, optional `tags`
- any uploaded images live alongside those two files

Entries with `"draft": true` are visible in development but excluded from
production builds.

## Editing content

- **CLI**: `npm run content <command> ...` — e.g. `npm run content list`,
  `npm run content branch my-post`, `npm run content publish my-post`. Run
  with no arguments to see the full command list.
- **MCP server** (the real interface — an LLM/agent calls these as tools):
  `npm run mcp` starts a Streamable HTTP server at
  `http://localhost:3939/mcp`.

## Configuration

All of these go in `.env.local` (gitignored) for local dev, or your
deployment platform's environment variables elsewhere. See `.env.example`
for the full list with detailed comments — the essentials:

| Variable | Purpose |
|---|---|
| `CONTENT_REPO` | Git URL or local path to your content repo. Required (a real URL) for the Cloudflare Pages build. |
| `CONTENT_REPO_TOKEN` | Fine-grained GitHub PAT, Contents: Read-only, if your content repo is private. |
| `SITE_URL` | Your real absolute origin — required in production for sitemap/canonical/OG tags. |
| `SITE_NAME` / `SITE_DESCRIPTION` | Optional cosmetic overrides (also edit `site/config.ts` directly). |
| `NODE_ENV` | Must be exactly `production` on your deploy platform, or draft/scheduled content filtering is bypassed. |

## Hosting

Deploy the app repo to [Cloudflare Pages](https://pages.cloudflare.com/) via
its git integration: build command `npm run build`, output directory `dist`,
with `CONTENT_REPO`/`CONTENT_REPO_TOKEN`/`NODE_ENV=production` set as project
environment variables. Every push to `main` triggers a fresh build.

Content lives in a separate repo, so pushing to it doesn't trigger a
Cloudflare build on its own — the MCP server's `publish` tool POSTs to a
Deploy Hook (`CLOUDFLARE_DEPLOY_HOOK_URL`, from the Pages project's Settings
→ Deploy hooks) automatically.

## Workers (optional)

Five Cloudflare Workers live in `workers/` (`preview`, `scheduler`,
`mcp-remote`, `image-upload`, `isr`), each with its own `wrangler.toml` and
dev/deploy npm scripts — see `workers/README.md` for what these are and
which files you're actually meant to edit. Start with
`workers/mcp-remote/wrangler.toml`'s comments if you want a remote MCP
connector (e.g. for Claude's workspace connector) with no local install
required for your editors.

## One-time setup helpers

`setup/` holds scripts you run once during initial install (or rarely, to
rotate a secret) — `create-github-app.ts`, `find-github-app-installation.ts`,
`setup-mcp-remote-secrets.ts`. Safe to ignore once your site is up and
running.

## Learn more

See the [carapace-cms package](https://www.npmjs.com/package/carapace-cms)
for the full design: sanitization, the sole-writer MCP model, per-entry
draft locking, image processing, SEO/AI discoverability, search, and
testing.
