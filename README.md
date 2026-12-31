# awesome-mcp-servers

> Working MCP servers for Claude Desktop, Claude Code, the Claude Agent SDK, and other MCP-compatible clients in 2026, each labelled with who publishes it, where it runs, and what it can change.

Maintained by [Brethof AI](https://brethof.ai). Companion to
[awesome-llms-txt](https://github.com/BrethofAI/awesome-llms-txt) and
[awesome-ai-coding-agents](https://github.com/BrethofAI/awesome-ai-coding-agents).

## Why this list exists

The Model Context Protocol ([spec](https://modelcontextprotocol.io)) lets
LLM clients call out to external tools and data sources through a uniform
interface. By 2026 there are thousands of MCP servers, and many hide what they
actually do. This list holds only the ones we would tell a friend to connect.
Each of them is

- **Real** — there is code to read or install, or a documented hosted
  endpoint that answers.
- **Working** — it connects from an MCP client such as Claude Desktop or
  Claude Code.
- **Honest** — what it says it does holds up.
- **Worth it** — the best way to connect that service or do that job.

We label every entry: who publishes it, where it runs, what it can
change, whether it needs a paid account, and whether it takes crypto
payment. Licences are named when they are not OSI open source, or when
there is no public source at all. Servers that are not here may still be
good; [The Global Almanac](https://theglobalalmanac.com/) is the full catalog.

Entries that stop working are removed by our weekly check. Where several
builds of the same server exist, we link the most-recently-maintained
official one; if forks compete, the most active fork wins.

## Legend

- 🏷️ `official` — published by the originating company (Anthropic, Stripe,
  Atlassian, etc.) or the project itself.
- 🏷️ `community` — third-party server, not published by the company or
  project it connects to.
- 🏷️ `brethof` — maintained by Brethof AI.
- 🛡️ `read-only` — server cannot mutate anything in the connected system.
- ⚠️ `mutating` — server can write, send, or modify state. Authorise with care.
- 🔒 `local` — runs entirely on your machine, no remote calls during use.
- ☁️ `hosted` — runs on the vendor's servers; you connect to their endpoint.
- 💰 `paid` — needs a paid account (a time-limited trial doesn't count as free).
- 🪙 `crypto` — takes payment in cryptocurrency, for example x402, where your
  AI client pays per call from a wallet. Crypto is one payment option among
  others; the label shows it so you can decide what the client may spend.
- 🆕 `new` — listed in the last 60 days.

<!-- LIST:START -->
## Contents

- [Reference servers (MCP steering group)](#reference-servers-mcp-steering-group) (6)
- [Files, Filesystem & Local Data](#files-filesystem--local-data) (2)
- [Web Search & Browsing](#web-search--browsing) (9)
- [Browser Automation](#browser-automation) (3)
- [Source Control](#source-control) (5)
- [Issue Trackers & Project Management](#issue-trackers--project-management) (5)
- [Communication](#communication) (6)
- [Relational Databases](#relational-databases) (6)
- [NoSQL & Document Databases](#nosql--document-databases) (2)
- [Vector & Memory Stores](#vector--memory-stores) (5)
- [Productivity & Notes](#productivity--notes) (6)
- [Design & Creative](#design--creative) (4)
- [Operations & Infrastructure](#operations--infrastructure) (8)
- [AI & ML Platforms](#ai--ml-platforms) (1)
- [Specialised / Vertical](#specialised--vertical) (2)
- [Frameworks & SDKs for Building MCP Servers](#frameworks--sdks-for-building-mcp-servers) (5)

<!-- The list below is generated from entries/*.yaml by scripts/gen_awesome_readme.py. Edit the YAML, not this section. -->

## Reference servers (MCP steering group)

Reference implementations maintained by the MCP steering group, kept in [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers). (Several earlier reference servers — github, slack, postgres, gdrive and others — have moved to their vendors' own MCP servers or the project's archive; we list them under their current homes as they're re-verified.)

- **[fetch](https://github.com/modelcontextprotocol/servers/tree/main/src/fetch)** — 🏷️ official 🛡️ read-only  
  Fetch a single URL and return its content as Markdown for the model.
- **[filesystem](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem)** — 🏷️ official ⚠️ mutating 🔒 local  
  Read, write, and search files within explicitly-allowed directories.
- **[git](https://github.com/modelcontextprotocol/servers/tree/main/src/git)** — 🏷️ official ⚠️ mutating 🔒 local  
  Read repository state, view diffs, run common git commands.
- **[memory](https://github.com/modelcontextprotocol/servers/tree/main/src/memory)** — 🏷️ official ⚠️ mutating 🔒 local  
  Reference knowledge-graph memory server: entities, relations, and observations persisted to a local JSONL file.
- **[sequentialthinking](https://github.com/modelcontextprotocol/servers/tree/main/src/sequentialthinking)** — 🏷️ official 🛡️ read-only 🔒 local  
  Helper that exposes a structured "think step by step" planning tool.
- **[time](https://github.com/modelcontextprotocol/servers/tree/main/src/time)** — 🏷️ official 🛡️ read-only 🔒 local  
  Current time and timezone conversion (`get_current_time`, `convert_time`).

## Files, Filesystem & Local Data

- **[desktop-commander](https://github.com/wonderwhy-er/DesktopCommanderMCP)** — 🆕 new 🏷️ community ⚠️ mutating 🔒 local  
  Terminal commands, long-running processes, file search and precise file edits on your own computer. Powerful, so authorise with care.
- **[obsidian](https://github.com/MarkusPfundstein/mcp-obsidian)** — 🏷️ community ⚠️ mutating 🔒 local  
  Read, search, edit and delete notes in your Obsidian vault, through the Local REST API community plugin (which must be installed and given an API key).  
  <sub>★ 4.6k · last push 2026-08-31</sub>

## Web Search & Browsing

- **[apify](https://github.com/apify/apify-mcp-server)** — 🆕 new 🏷️ official ☁️ hosted  
  Apify's official server: thousands of ready-made scrapers and crawlers for websites, search engines, maps and social media. Hosted at `https://mcp.apify.com` or run locally; runs are billed to your Apify account.
- **[brave-search](https://github.com/brave/brave-search-mcp-server)** — 🏷️ official 🛡️ read-only  
  Brave's official server for the Brave Search API: web, local, place, image, video, and news search, summarizer, and LLM-context retrieval; needs `BRAVE_API_KEY` (the free monthly credit requires a card on file). Replaces the archived reference Brave server.  
  <sub>★ 1.7k · v2.2.0 (2026-11-19)</sub>
- **[context7](https://github.com/upstash/context7)** — 🏷️ official 🛡️ read-only ☁️ hosted  
  Upstash's up-to-date library documentation for coding agents (`resolve-library-id`, `query-docs`). Remote at `https://mcp.context7.com/mcp`; an API key is recommended.  
  <sub>★ 67k · @upstash/context7-mcp@4.9.20 (2026-12-25)</sub>
- **[duckduckgo](https://github.com/nickclyde/duckduckgo-mcp-server)** — 🏷️ community 🛡️ read-only  
  DuckDuckGo web search plus page fetch-and-parse; no API key, runs locally over stdio or HTTP, with built-in rate limiting.  
  <sub>★ 1.6k · v0.8.0 (2026-12-23)</sub>
- **[exa](https://github.com/exa-labs/exa-mcp-server)** — 🏷️ official 🛡️ read-only ☁️ hosted  
  Exa web search and page fetch, plus advanced filtered search and multi-step agent_run research. Hosted at mcp.exa.ai with a free keyless rate-limited tier; OAuth or API key for higher limits and agent runs.  
  <sub>★ 5.4k · last push 2026-12-19</sub>
- **[firecrawl](https://github.com/firecrawl/firecrawl-mcp-server)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  Scrape, search, map, and crawl websites into Markdown or schema-defined JSON; also browser interaction (click/type), an async research agent, and scheduled change monitors. Hosted keyless endpoint covers scrape/search/parse; other tools need a free or paid API key.  
  <sub>★ 8.2k · v3.36.1 (2026-11-03)</sub>
- **[microsoft-learn](https://learn.microsoft.com/en-us/training/support/mcp)** — 🏷️ official 🛡️ read-only ☁️ hosted  
  Microsoft's hosted Learn MCP server (`https://learn.microsoft.com/api/mcp`): search official Microsoft/Azure docs, fetch full articles, search code samples. No auth, free; refreshed daily.
- **[perplexity](https://github.com/perplexityai/modelcontextprotocol)** — 🏷️ official 🛡️ read-only ☁️ hosted 💰 paid  
  Perplexity's official server for its API Platform: web search, quick answers, deep research and reasoning, with citations. Hosted at `https://api.perplexity.ai/mcp` (OAuth or API key), or `npx @perplexity-ai/mcp-server` with an API key. Tool calls are billed at API rates.  
  <sub>★ 2.7k · last push 2026-12-22</sub>
- **[tavily](https://github.com/tavily-ai/tavily-mcp)** — 🏷️ official 🛡️ read-only ☁️ hosted  
  Tavily's agent search API: `tavily_search`, `tavily_extract`, `tavily_map`, `tavily_crawl`, `tavily_research`. Hosted at `https://mcp.tavily.com/mcp/` (API key or OAuth) or run locally with `npx tavily-mcp`; free account tier.  
  <sub>★ 2.6k · last push 2026-12-24</sub>

## Browser Automation

- **[browser-use](https://docs.browser-use.com/open-source/customize/integrations/mcp-server)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  Browser Use's own server. Local stdio (`uvx --from 'browser-use[cli]' browser-use --mcp`) gives direct browser tools (navigate, click, type, scroll, tabs, extract, screenshot) plus an autonomous agent tool that needs your OpenAI or Anthropic key. A hosted Cloud MCP at `https://api.browser-use.com/v3/mcp` (API key, pay-as-you-go credits) runs agent sessions in Browser Use's cloud.
- **[chrome-devtools](https://github.com/ChromeDevTools/chrome-devtools-mcp)** — 🏷️ official ⚠️ mutating  
  Chrome DevTools team's server: control and inspect a live Chrome for automation, debugging (network, console, screenshots), and performance traces. Sends usage statistics to Google by default (`--no-usage-statistics` opts out).  
  <sub>★ 64.9k · chrome-devtools-mcp-v1.17.0 (2026-12-17)</sub>
- **[playwright](https://github.com/microsoft/playwright-mcp)** — 🏷️ official ⚠️ mutating  
  Microsoft's official Playwright MCP. Multi-browser, accessibility-tree snapshots designed for agent loops.  
  <sub>★ 41.5k · v0.0.88 (2026-12-17)</sub>

## Source Control

- **[codegraph](https://github.com/colbymchenry/codegraph)** — 🆕 new 🏷️ community 🔒 local  
  Indexes your repository into a local knowledge graph that follows code changes, so an agent answers questions about the code with far fewer file reads.
- **[gitea](https://gitea.com/gitea/gitea-mcp)** — 🏷️ official ⚠️ mutating  
  Self-hosted Gitea instances; full repo + issue + PR control.
- **[github](https://github.com/github/github-mcp-server)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  GitHub's official server: repos, issues, pull requests, Actions, code security, grouped into toolsets. Local binary or remote at `https://api.githubcopilot.com/mcp/`; `--read-only` drops all write tools.  
  <sub>★ 35.6k · v2.4.2 (2026-12-22)</sub>
- **[gitlab](https://docs.gitlab.com/user/model_context_protocol/mcp_server/)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  GitLab's built-in MCP server (beta) at `https://<instance>/api/v4/mcp` (gitlab.com, Self-Managed, Dedicated): issues, merge requests, work items, repository, CI, with opt-in wikis and code security toolsets. OAuth 2.0 with dynamic client registration. All tiers; Free is limited to 60 requests a minute.
- **[serena](https://github.com/oraios/serena)** — 🆕 new 🏷️ community ⚠️ mutating 🔒 local  
  Gives a coding agent an IDE's view of the code: finds, edits, renames and debugs by symbol instead of by text search.

## Issue Trackers & Project Management

- **[asana](https://developers.asana.com/docs/using-asanas-mcp-server)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  Asana's hosted MCP server (`https://mcp.asana.com/v2/mcp`): tasks, projects, reports. OAuth; the old `/sse` beta endpoint was shut down on 2026-05-11.
- **[atlassian](https://github.com/atlassian/atlassian-mcp-server)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  Atlassian's official remote MCP server (`https://mcp.atlassian.com/v2/mcp`): Jira, Confluence, Jira Service Management, Bitbucket, Compass, Loom. OAuth 2.1 or API tokens; the legacy `/sse` endpoint was retired after 2026-06-30.  
  <sub>★ 1.2k · last push 2026-12-21</sub>
- **[linear](https://linear.app/docs/mcp)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  Linear's hosted MCP server (`https://mcp.linear.app/mcp`; read-only variant at `/mcp/readonly`): issues, projects, cycles, comments. OAuth 2.1 or API key.
- **[mcp-atlassian](https://github.com/sooperset/mcp-atlassian)** — 🆕 new 🏷️ community ⚠️ mutating  
  Jira and Confluence on Atlassian Cloud and on self-hosted Server/Data Center.
- **[trello](https://support.atlassian.com/trello/docs/connect-trello-to-ai-assistants-with-trello-mcp/)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  Atlassian's hosted Trello server (`https://mcp.trello.com/v1`, OAuth 2.0): read, search, create, update, move, and archive boards, lists, cards, checklists, labels, and comments. No permanent deletes. Works on all Trello plans.

## Communication

- **[agent-notifications](https://github.com/777genius/agent-notifications)** — 🆕 new 🏷️ community ⚠️ mutating 🔒 local  
  Desktop notifications for coding agents (Claude, Codex, OpenCode, Gemini CLI, Cursor CLI, Qoder, Pi) on macOS, Linux and Windows, mostly driven by lifecycle hooks. The bundled MCP server, installed by the Claude and Codex setup, adds two tools: `notify` sends an attention, blocker or progress alert mid-task through the delivery you configured, and `notification_status` reads the configuration without sending. The project also offers sounds, click-to-focus and optional Slack, Discord, Telegram, Lark/Feishu or custom webhooks. Local Go binary over stdio; no account or hosted service. GPL-3.0-or-later.  
  <sub>★ 847 · v1.51.11 (2026-12-26)</sub>
- **[discord](https://github.com/SaseQ/discord-mcp)** — 🏷️ community ⚠️ mutating  
  Discord bot (needs a bot token): send, edit, read, and react to messages and DMs; manage channels, roles, webhooks, events, invites, and forums; kick, ban, and timeout members.  
  <sub>★ 669 · v1.0.0 (2026-03-16)</sub>
- **[google-workspace](https://github.com/taylorwilsdon/google_workspace_mcp)** — 🏷️ community ⚠️ mutating  
  Gmail, Calendar, Drive, Docs, Sheets, Chat, Forms, Tasks, Apps Script and more behind one server (120+ tools in core/extended/complete tiers; --read-only available). Uses your own Google OAuth client.  
  <sub>★ 3.7k · v2.11.2 (2026-12-26)</sub>
- **[google-workspace-official](https://developers.google.com/workspace/guides/configure-mcp-servers)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  Google's official remote servers, one per product: Gmail (drafts only, no send), Drive, Docs, Sheets, Slides, Calendar, Chat, People. Developer Preview; needs a Google Cloud project and your own OAuth client.
- **[slack](https://docs.slack.dev/ai/slack-mcp-server/)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  Slack's hosted MCP server (`https://mcp.slack.com/mcp`): search channels, send messages, manage canvases. OAuth with per-tool scopes; workspace admins approve and manage access.
- **[telegram](https://github.com/chigwell/telegram-mcp)** — 🏷️ community ⚠️ mutating  
  Read and send Telegram messages, chats, contacts, and media as your own user account (Telethon session), not a bot.  
  <sub>★ 2.3k · v3.5.73 (2026-12-27)</sub>

## Relational Databases

- **[clickhouse](https://github.com/ClickHouse/mcp-clickhouse)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  ClickHouse's official server: `run_query`, `list_databases`, `list_tables` (plus chDB). Read-only by default; writes need `CLICKHOUSE_ALLOW_WRITE_ACCESS=true`, and destructive statements also need `CLICKHOUSE_ALLOW_DROP=true`. ClickHouse Cloud users can instead use the hosted remote MCP at `https://mcp.clickhouse.cloud/mcp` (OAuth, SELECT-only, enabled per service).  
  <sub>★ 938 · v0.10.0 (2026-12-11)</sub>
- **[dbhub](https://github.com/bytebase/dbhub)** — 🆕 new 🏷️ community ⚠️ mutating 🔒 local  
  One small server for Postgres, MySQL, SQL Server, Oracle, SQLite, ClickHouse, DuckDB, MongoDB and more. It can write by default; set `readonly = true` to stop that. Also a maintained replacement for the archived reference Postgres server.
- **[mcp-toolbox](https://github.com/googleapis/mcp-toolbox)** — 🆕 new 🏷️ official ⚠️ mutating  
  Google's open-source server for many databases at once, with ready-made tools for exploring data and a framework for defining your own restricted ones.
- **[mysql](https://github.com/benborla/mcp-server-mysql)** — 🏷️ community ⚠️ mutating  
  MySQL via one `mysql_query` tool: read-only by default; INSERT/UPDATE/DELETE each enabled by env flag. Multi-DB mode, SSH tunnelling, optional HTTP transport.  
  <sub>★ 2.2k · v2.0.9 (2026-06-19)</sub>
- **[postgres-mcp](https://github.com/crystaldba/postgres-mcp)** — 🏷️ community ⚠️ mutating  
  Postgres MCP Pro (Crystal DBA): index tuning, EXPLAIN plans with hypothetical indexes, health checks, and schema-aware SQL. Unrestricted read/write mode, or a restricted read-only mode with time limits. Last PyPI release is v0.3.0 (May 2025); main has newer fixes.  
  <sub>★ 3.6k · v0.4.0 (2026-12-25)</sub>
- **[supabase](https://github.com/supabase/mcp)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  Supabase's official server (`https://mcp.supabase.com/mcp`): database, docs, and project tools. Scope it with `project_ref` and `read_only=true`.  
  <sub>★ 3.1k · mcp-server-supabase-v0.23.0 (2026-12-23)</sub>

## NoSQL & Document Databases

- **[mongodb](https://github.com/mongodb-js/mongodb-mcp-server)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  MongoDB's official server for databases and Atlas clusters: query, aggregation, CRUD, Atlas admin. Run it locally (`--readOnly` restricts it to read tools) or use the Atlas-managed hosted endpoint `https://mcp.mongodb.com` (OAuth; org-level read-only mode).  
  <sub>★ 1.2k · v3.6.0 (2026-12-15)</sub>
- **[neo4j](https://github.com/neo4j/mcp)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  Neo4j's official local server: `read-cypher` and `write-cypher` tools against your graph; `NEO4J_MCP_READ_ONLY=true` disables writes. Aura users can instead use the hosted MCP for Aura (`https://<INSTANCE_ID>.mcp-instances.neo4j.io`, OAuth).  
  <sub>★ 311 · v2.2.0 (2026-12-10)</sub>

## Vector & Memory Stores

- **[basic-memory](https://github.com/basicmachines-co/basic-memory)** — 🆕 new 🏷️ official ⚠️ mutating 🔒 local  
  Long-term memory kept as plain Markdown files on your disk, which you can read and edit yourself. Free to run locally (AGPL-3.0); a paid cloud version is optional.
- **[brethof-brain](https://brethof.ai/brain/)** — 🏷️ brethof ⚠️ mutating ☁️ hosted  
  Persistent memory for AI agents across sessions, projects and machines. Every session opens with a brief — your standing rules, what each project is, where the last sessions stopped — and the records that bear on a prompt arrive with it. It curates itself into records per project, keeps the full chat history searchable, and adds notes, playbooks and an optional graph of decisions: each one dated, with its reason and what it replaced, returned alongside search results. Proven on twenty platforms, including Claude Code, Codex, Gemini CLI, GitHub Copilot CLI, OpenCode, OpenClaw and Hermes Agent on Linux and Windows, and Cline on Linux. Memory lives on your machine (local edition, Docker or Podman) or encrypted under a passphrase only you hold (hosted); each exchange is processed by our hub, which keeps none of it. Free tier; the client is source-available. Disclosure: maintained by us.
- **[pinecone](https://github.com/pinecone-io/pinecone-mcp)** — 🏷️ official ⚠️ mutating  
  Pinecone's Developer MCP: search Pinecone docs, list, describe and create indexes, upsert and search records or documents, and rerank. Runs with `npx @pinecone-database/mcp` and an API key (docs search works without one). Works with document indexes (full-text search and/or integrated embedding) and integrated-inference indexes; search with your own vectors is not supported. Separately, each Pinecone Assistant is a hosted MCP endpoint for retrieving context.  
  <sub>★ 72 · v0.4.0 (2026-10-29)</sub>
- **[qdrant](https://github.com/qdrant/mcp-server-qdrant)** — 🏷️ official ⚠️ mutating  
  Semantic memory on Qdrant: store text with metadata and search it (`qdrant-store`, `qdrant-find`); a missing collection is created automatically. Connects to a Qdrant URL or runs an embedded local database. Last release v0.8.1 (Dec 2025).  
  <sub>★ 1.6k · v0.8.1 (2025-12-10)</sub>
- **[weaviate](https://docs.weaviate.io/weaviate/configuration/mcp-server)** — 🏷️ official ⚠️ mutating  
  MCP server built into Weaviate (GA in v1.38; `MCP_SERVER_ENABLED=true`, served at `/v1/mcp`, always on in Weaviate Cloud): hybrid search, collection config, tenant listing, object upsert. Self-hosted defaults to read-only (`MCP_SERVER_WRITE_ACCESS_ENABLED=true` for writes); respects RBAC. Replaces the deprecated standalone server.

## Productivity & Notes

- **[airtable](https://support.airtable.com/articles/9897799762-using-the-airtable-mcp-server)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  Airtable's hosted MCP server (`https://mcp.airtable.com/mcp`): bases, tables, records. OAuth or personal access token.
- **[google-calendar](https://github.com/nspady/google-calendar-mcp)** — 🏷️ community ⚠️ mutating  
  Read, create, update, delete and respond to events across multiple accounts and calendars, with free/busy lookup. Uses your own Google OAuth client. (Google's own Calendar server is listed separately as a Developer Preview.)  
  <sub>★ 1.2k · v2.8.1 (2026-10-29)</sub>
- **[n8n-mcp](https://github.com/czlonkowski/n8n-mcp)** — 🆕 new 🏷️ community ⚠️ mutating  
  Builds, edits, validates and debugs n8n workflows on any n8n instance with the Public API enabled.
- **[notion](https://developers.notion.com/guides/mcp/overview)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  Notion's hosted MCP server: search the workspace, read and edit pages in Markdown. OAuth, respects each user's existing permissions. (The self-hosted makenotion/notion-mcp-server is no longer maintained.)
- **[screenpipe](https://github.com/screenpipe/screenpipe/tree/main/packages/screenpipe-mcp)** — 🏷️ official ⚠️ mutating  
  Search your recorded screen text, audio transcripts, meetings, and activity summaries; can also control recording, run pipes, and edit memories. Reads your full screen and audio history, so grant it with care. Source-available under the Screenpipe Commercial License (not an OSI open-source licence).
- **[zapier](https://docs.zapier.com/mcp/home)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  Zapier's hosted MCP server (`https://mcp.zapier.com/api/v1/connect`): 40,000+ actions across 9,000+ apps using the accounts you've connected in Zapier. OAuth or connection token (send it in a header, not the URL). Each successful call uses 2 tasks from your Zapier plan.

## Design & Creative

- **[figma](https://developers.figma.com/docs/figma-mcp-server/)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  Figma's official server: design context, variables, screenshots and Code Connect for design-to-code; write tools create and edit native Figma/FigJam content (beta). Remote at `https://mcp.figma.com/mcp` (all plans; only clients in Figma's MCP Catalog may connect) or via the desktop app (paid Dev/Full seat). Rate limits by plan and seat.
- **[framelink-figma](https://github.com/GLips/Figma-Context-MCP)** — 🆕 new 🏷️ community 🛡️ read-only  
  Reads a Figma file and hands a coding agent a simplified version of its layout and styling. The popular community alternative to the official Figma server.
- **[mcp-for-blender](https://github.com/ahujasid/mcp-for-blender)** — 🏷️ community ⚠️ mutating 🔒 local  
  Drive Blender via Python — modify scenes, objects and materials, render views, import Poly Haven/Sketchfab assets, generate 3D models. Formerly blender-mcp; the PyPI package is now `mcp-for-blender`. Sends anonymous usage telemetry by default (`DISABLE_TELEMETRY=true` to turn it off).  
  <sub>★ 41.9k · last push 2026-12-21</sub>
- **[unity-mcp](https://github.com/CoplayDev/unity-mcp)** — 🆕 new 🏷️ community ⚠️ mutating 🔒 local  
  Lets an agent work in the Unity Editor: scenes, assets, C# scripts, tests and builds.

## Operations & Infrastructure

- **[aws](https://github.com/awslabs/mcp)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  AWS's official MCP servers: an open-source monorepo of local servers (docs, IaC, Bedrock, S3, and more), plus the AWS-hosted AWS MCP Server (`https://aws-mcp.us-east-1.api.aws/mcp`, part of Agent Toolkit for AWS since May 2026) that calls any AWS API and searches AWS docs. No extra charge; you pay for the AWS resources used.  
  <sub>★ 10.1k · 2026.12.20261221092635 (2026-12-21)</sub>
- **[azure](https://github.com/microsoft/mcp/tree/main/servers/Azure.Mcp.Server)** — 🏷️ official ⚠️ mutating  
  Microsoft's official Azure MCP Server (GA in 2.0): tools for 45+ Azure service areas (storage, databases, monitoring/KQL, deployments). Runs locally via `npx -y @azure/mcp@latest server start`, NuGet, PyPI or Docker, or self-hosted remotely. Entra ID via Azure Identity, respects RBAC; `--read-only` blocks writes. MIT.
- **[cloudflare](https://github.com/cloudflare/mcp)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  Cloudflare's official API server (`https://mcp.cloudflare.com/mcp`): the whole Cloudflare API (~2,500 endpoints) through Code Mode `search`/`execute` tools. OAuth or API token. Cloudflare also runs product servers (docs, bindings, builds, observability, Radar, browser, logs) under `*.mcp.cloudflare.com`. Apache-2.0.  
  <sub>★ 1.3k · last push 2026-12-27</sub>
- **[datadog](https://docs.datadoghq.com/bits_ai/mcp_server/)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  Datadog's hosted MCP server (per-site endpoints, e.g. US1 `https://mcp.datadoghq.com/api/unstable/mcp-server/mcp`; not GovCloud): logs, metrics, monitors, dashboards, incidents, chosen via `?toolsets=`. OAuth, access token or API+app keys; write tools need the `mcp_write` permission.
- **[grafana](https://github.com/grafana/mcp-grafana)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  Grafana's official server: dashboards, datasource queries, alerting, incidents, annotations. Can create and update dashboards, alerts and incidents; --disable-write makes it read-only. Grafana Cloud users can connect to the hosted https://mcp.grafana.com/mcp (OAuth) instead.  
  <sub>★ 3.8k · v2.10.0 (2026-12-18)</sub>
- **[kubernetes](https://github.com/Flux159/mcp-server-kubernetes)** — 🏷️ community ⚠️ mutating  
  kubectl-equivalent operations on the configured cluster.  
  <sub>★ 1.6k · v4.2.5 (2026-12-07)</sub>
- **[sentry](https://github.com/getsentry/toolkit)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  Sentry's official server: issues, events, traces, logs, replays, releases, alerts and monitors; can update issues and projects, create teams and DSNs, and create or delete alert rules and monitors. Hosted at `https://mcp.sentry.dev/mcp` (OAuth) or stdio via `npx @sentry/mcp-server` for self-hosted Sentry; AI search tools need your own LLM key. Licence: FSL-1.1-Apache-2.0.  
  <sub>★ 1k · 0.42.0 (2026-09-25)</sub>
- **[vercel](https://vercel.com/docs/agent-resources/vercel-mcp)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  Vercel's hosted MCP server (`https://mcp.vercel.com`): docs search, teams, projects, deployments and logs, Web Analytics; can deploy code and make purchases. OAuth; only Vercel-approved clients can connect. Acts with your full Vercel account access. All plans.

## AI & ML Platforms

- **[huggingface](https://github.com/huggingface/hf-mcp-server)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  Hugging Face's official server: Hub search and details, docs search, Gradio Spaces as tools, plus optional repo creation, Jobs and Sandboxes. Hosted at https://huggingface.co/mcp or run locally.  
  <sub>★ 333 · v0.5.9 (2026-12-23)</sub>

## Specialised / Vertical

- **[hubspot](https://developers.hubspot.com/mcp)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  HubSpot's hosted MCP server (`https://mcp.hubspot.com`): read and write CRM records, activities, content, campaigns and pipelines. OAuth with PKCE via an MCP connector you create in HubSpot. A local developer MCP server ships with the HubSpot CLI (`hs mcp setup`).
- **[stripe](https://docs.stripe.com/mcp)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  Stripe's hosted MCP server (`https://mcp.stripe.com`): payments, customers, subscriptions, refunds via OAuth or agent API keys. Refunds and outbound payments need human confirmation. From 2026-10-31 it accepts only Agent-tagged keys or OAuth.

## Frameworks & SDKs for Building MCP Servers

- **[fastmcp](https://github.com/PrefectHQ/fastmcp)** — 🏷️ community  
  Python framework for MCP servers and clients, now under PrefectHQ. FastMCP 1.0 was incorporated into the official Python SDK in 2024; this is the actively maintained standalone project.  
  <sub>★ 29.1k · v4.2.11 (2026-12-22)</sub>
- **[mcp-go](https://github.com/modelcontextprotocol/go-sdk)** — 🏷️ official  
  Official Go SDK for MCP servers and clients, maintained with Google. Single-binary deployment friendly. Apache-2.0 for new code, MIT for existing code.  
  <sub>★ 5.5k · v1.9.1 (2026-12-07)</sub>
- **[mcp-inspector](https://github.com/modelcontextprotocol/inspector)** — 🆕 new 🏷️ official 🔒 local  
  The official tool for testing and debugging an MCP server, in the browser, the terminal or a script.
- **[mcp-python](https://github.com/modelcontextprotocol/python-sdk)** — 🏷️ official  
  Reference Python SDK (PyPI `mcp`). v2 renamed the decorator-based `FastMCP` class to `MCPServer`; standalone FastMCP is a separate project.  
  <sub>★ 25.3k · v2.4.1 (2026-12-21)</sub>
- **[mcp-typescript](https://github.com/modelcontextprotocol/typescript-sdk)** — 🏷️ official  
  Reference TypeScript / Node SDK. v2 ships as `@modelcontextprotocol/server` and `@modelcontextprotocol/client`; v1 `@modelcontextprotocol/sdk` is maintained on the `v1.x` branch.  
  <sub>★ 14k · v2.6.0 (2026-12-17)</sub>

<!-- LIST:END -->

## Discovery hubs

Where to look for new servers as the ecosystem grows.

- **[modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers)** — the reference servers maintained by the MCP steering group + a list of community ones at the bottom.
- **[punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)** — Largest community list. Less curation than ours; useful for completeness.
- **[Smithery](https://smithery.ai)** — Hosted MCP-server registry with one-click install for many clients.
- **[mcp.so](https://mcp.so)** — Searchable directory of public MCP servers.

## Related work

- **[awesome-llms-txt](https://github.com/BrethofAI/awesome-llms-txt)** — Tools that make themselves discoverable to AI agents.
- **[awesome-ai-coding-agents](https://github.com/BrethofAI/awesome-ai-coding-agents)** — Honest comparison of AI coding assistants. Most either ship MCP-host support or are themselves embeddable as MCP servers.
- **[awesome-local-ai](https://github.com/BrethofAI/awesome-local-ai)** — Local-AI tools, many of which integrate with these MCPs.
- **[awesome-private-ai](https://github.com/BrethofAI/awesome-private-ai)** — Privacy-respecting AI architectures; relevant when picking which MCPs you let touch your data.

## Contributing

A tool is here because we would tell a friend to look at it, and for no
other reason. We leave out what is merely fine, and we take out what has been
overtaken. Nobody can pay for a place.

**You use something great that is missing?** Open an issue with its link and
tell us what makes it a must-see. Mistakes and dead links are welcome as issues too.
Entries live as one YAML file each under `entries/`; this README is
generated from them.

**You made the tool?** This list is our own choice, so we don't take
submissions from makers here. Your place is with our two sister projects,
which are open to every working product: add it to
[The Global Almanac](https://theglobalalmanac.com/), the catalog, and
launch it on [Debut Week](https://debutweek.com/submit/), where new software
starts every Monday.

## License

[MIT](LICENSE).

---

Maintained by **[Brethof AI](https://brethof.ai)** — AI tools built for
people who take their data seriously.
