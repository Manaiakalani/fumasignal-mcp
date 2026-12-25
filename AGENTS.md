# AGENTS.md

## What this is

`fumasignal-mcp`: an MCP server (stdio) that lets AI assistants search and read any Fumadocs documentation site, remote or local. TypeScript ESM, built with tsup, published to npm as `fumasignal-mcp` (bin: `dist/index.js`). Node >= 22.19.0.

## Commands

```bash
npm install
npm run build          # tsup -> dist/
npm run dev            # tsup --watch
npm run typecheck      # tsc --noEmit + tsc --noEmit -p tsconfig.test.json
npm run lint           # eslint .
npm test               # vitest run
npm run check          # typecheck + lint + test + build (run before pushing)
npm run inspector      # build + MCP inspector against dist/index.js
```

Release flow: add a changeset (`npx changeset`); `changeset-version` / `changeset-publish` scripts and `.github/workflows/release.yml` handle versioning and npm publish (provenance enabled). `prepublishOnly` runs the build.

## CI / Deploy

- `.github/workflows/ci.yml`: matrix (Ubuntu Node 22/24, Windows Node 22) runs `npm ci`, typecheck, lint, test, build; plus a Node 22.19.0 floor smoke (`dist/index.js --version/--help`) and `npm audit --audit-level=high`.
- `release.yml`: changesets-based release PR / npm publish.

## Architecture & pitfalls

- `src/cli.ts` → `src/server.ts` (7 tools: `search_docs`, `list_pages`, `get_page`, `get_section`, `get_toc`, `get_meta`, `get_llms_txt`) → `src/sources/{remote,local}.ts` behind `src/sources/types.ts`.
- `src/lib/` holds shared concerns: `net-safety.ts` (URL/SSRF guards), `text-safety.ts`, `html-to-md.ts`, `markdown.ts`, `frontmatter.ts`, `sitemap.ts`, `cache.ts`, `logger.ts`, `version.ts`.
- **Never `console.log`** in stdio mode — it corrupts the MCP protocol stream. All logging goes through `logger` (writes to stderr).
- Read-only by design: never mutate docs. Keep tool responses small; truncate large pages and point to `get_section`.
- Tests use vitest mocks, no real network; `RemoteFumadocsSource` accepts a `fetchImpl` for that.
- TypeScript strict; avoid `any`. Keep `engines.node` floor working (22.19.0) — CI checks it.
- Dependency versions `undici`, `zod`, and others are pinned/overridden in `package.json`; don't loosen them casually.
