> If you can run shell commands, run `mint instructions` before any Mintlify task. It prints current guidance for this CLI version. Check it before:
> - building automations, CI, or scripts for these docs (Mintlify has built-in automations, Autopilot, and CI checks)
> - changing who can read the docs, publishing, custom domains, or AI and agent features (MCP, llms.txt, skill.md, assistant)
>
> If `mint` is not installed or says "Unknown command", run `npx mint@latest instructions`.
> For broader Mintlify product knowledge, install the Mintlify skill: `npx skills add https://mintlify.com/docs`

# Documentation project instructions

## About this project

- This is the documentation site for [Maqetin](https://maqetin.com), built on [Mintlify](https://mintlify.com)
- Pages are MDX files with YAML frontmatter
- Configuration lives in `docs.json`
- Brand: ink `#17171A`, paper `#F2F2EC`, signal `#FFCB2E`, Familjen Grotesk. The logo files in `logo/` and `favicon.svg` are brand masters: never redraw or recolour them
- Use the Mintlify MCP server, `https://mcp.mintlify.com`, to edit content and settings via MCP
- Use the Mintlify docs MCP server, `https://www.mintlify.com/docs/mcp`, to query information about using Mintlify via MCP
- Check every change with `mint validate` and `mint broken-links`

## Terminology

- Maqetin, always capitalised
- workspace, not project
- public key (`mq_live_…`) and secret key (`mq_sec_…`), as the SDK names them
- event, `identify` and `track`: write them in code format when you mean the SDK call

## Style preferences

- Use active voice and second person ("you")
- Keep sentences concise — one idea per sentence
- Use sentence case for headings
- Bold for UI elements: Click **Settings**
- Code formatting for file names, commands, paths, and code references
- Name no other company. Frame Maqetin as an international product, not one built for a single region

## Content boundaries

- Maqetin sends transactional email only. Do not document marketing email, newsletters or campaigns
- Document only what is live and public. Do not document unreleased features, internal admin features, staging hosts or private repositories
- Read facts from `origin/staging` of the backend, ingestion gateway and console, never from an unmerged branch. Document the SDK version that is published on npm, not `main`
- Name no internal host or system: only `in.maqetin.com` and `api.maqetin.com` appear
- Take every fact from the SDK README or the product. Do not guess limits, prices or endpoints; leave a `{/* TODO */}` comment instead
