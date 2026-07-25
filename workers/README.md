# Workers

Each subfolder here is one Cloudflare Worker. `index.ts` is a thin adapter
(usually under 20 lines) that imports the real handler logic from
`carapace-cms` and wires in your local `site/config.ts` — the actual
implementation lives in the package, not here.

**Edit `index.ts` only if you're overriding a template** (`site/templates/*`)
— that's the one thing these files exist to make possible. Otherwise leave
them alone.

**`wrangler.toml` is where you actually configure things**: secrets, KV/R2
IDs, the Worker's name. Each one documents what it needs in its own
comments.

| Worker | Purpose |
|---|---|
| `preview/` | Hosted draft previews, gated by Cloudflare Access |
| `scheduler/` | Publishes future-dated posts on schedule (cron) |
| `mcp-remote/` | Remote MCP server — connect an editor/agent over the network, no local install |
| `image-upload/` | Paste/drop-to-URL image upload helper |
| `isr/` | Edge-cached production serving (optional, alternative to plain Pages) |
