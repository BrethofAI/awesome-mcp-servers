# awesome-mcp-servers

> The best MCP servers for Claude Desktop, Claude Code, the Claude Agent SDK, and other MCP-compatible clients in 2026, each labelled with who publishes it, where it runs, and what it can change.

Maintained by [Brethof AI](https://brethof.ai). Companion to
[awesome-llms-txt](https://github.com/BrethofAI/awesome-llms-txt) and
[awesome-ai-coding-agents](https://github.com/BrethofAI/awesome-ai-coding-agents).

## Why this list exists

The Model Context Protocol ([spec](https://modelcontextprotocol.io)) lets
LLM clients call out to external tools and data sources through a uniform
interface. By 2026 there are thousands of MCP servers, and many hide what they
actually do. This list holds only the best of the best.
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

Inside a category the best one stands first. Where the official server is
beaten by a community one, we list the one that is better.

## Legend

- 🏷️ `official` — published by the originating company (Anthropic, Stripe,
  Atlassian, etc.) or the project itself.
- 🏷️ `community` — third-party server, not published by the company or
  project it connects to.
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
- [Documentation](#documentation) (1)
- [Web Search & Browsing](#web-search--browsing) (6)
- [Browser Automation](#browser-automation) (2)
- [Finding the Way in a Codebase](#finding-the-way-in-a-codebase) (1)
- [Source Control](#source-control) (3)
- [Issue Trackers & Project Management](#issue-trackers--project-management) (3)
- [Communication](#communication) (5)
- [Relational Databases](#relational-databases) (4)
- [NoSQL & Document Databases](#nosql--document-databases) (2)
- [Vector & Memory Stores](#vector--memory-stores) (4)
- [Productivity & Notes](#productivity--notes) (4)
- [Design & Creative](#design--creative) (4)
- [Operations & Infrastructure](#operations--infrastructure) (6)
- [AI & ML Platforms](#ai--ml-platforms) (1)
- [Specialised / Vertical](#specialised--vertical) (2)
- [Frameworks & SDKs for Building MCP Servers](#frameworks--sdks-for-building-mcp-servers) (4)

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

## Documentation

- **[context7](https://github.com/upstash/context7)** — 🏷️ official 🛡️ read-only ☁️ hosted  
  Upstash's up-to-date library documentation for coding agents (`resolve-library-id`, `query-docs`). Remote at `https://mcp.context7.com/mcp`; an API key is recommended.  
  <sub>★ 67k · @upstash/context7-mcp@4.9.20 (2026-12-25)</sub>

## Web Search & Browsing

- **[exa](https://github.com/exa-labs/exa-mcp-server)** — 🏷️ official 🛡️ read-only ☁️ hosted  
  Exa web search and page fetch, plus advanced filtered search and multi-step agent_run research. Hosted at mcp.exa.ai with a free keyless rate-limited tier; OAuth or API key for higher limits and agent runs.  
  <sub>★ 5.4k · last push 2026-12-19</sub>
- **[parallel](https://github.com/parallel-web/search-mcp)** — 🆕 new 🏷️ official 🛡️ read-only ☁️ hosted  
  Web search made for agents, and free to start: `https://mcp.parallel.ai/mcp` needs no account and no key. Its advanced search came first in an independent agent benchmark (87.0%). Searches and fetches whole pages.
- **[perplexity](https://github.com/perplexityai/modelcontextprotocol)** — 🏷️ official 🛡️ read-only ☁️ hosted 💰 paid  
  Perplexity's official server for its API Platform: web search, quick answers, deep research and reasoning, with citations. Hosted at `https://api.perplexity.ai/mcp` (OAuth or API key), or `npx @perplexity-ai/mcp-server` with an API key. Tool calls are billed at API rates.  
  <sub>★ 2.7k · last push 2026-12-22</sub>
- **[firecrawl](https://github.com/firecrawl/firecrawl-mcp-server)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  Scrape, search, map, and crawl websites into Markdown or schema-defined JSON; also browser interaction (click/type), an async research agent, and scheduled change monitors. Hosted keyless endpoint covers scrape/search/parse; other tools need a free or paid API key.  
  <sub>★ 8.2k · v3.36.1 (2026-11-03)</sub>
- **[apify](https://github.com/apify/apify-mcp-server)** — 🆕 new 🏷️ official ☁️ hosted  
  Apify's official server: thousands of ready-made scrapers and crawlers for websites, search engines, maps and social media. Hosted at `https://mcp.apify.com` or run locally; runs are billed to your Apify account.
- **[global-almanac](https://theglobalalmanac.com/agents/)** — 🆕 new 🏷️ official ⚠️ mutating ☁️ hosted  
  For the question "which software should I use?". Your agent searches a catalog of software by need, platform and budget, compares products side by side and finds alternatives; each fact comes with the maker's own page it was taken from and the date it was checked. Where a maker runs a support agent, yours can ask it directly. Hosted at `https://api.theglobalalmanac.com/mcp`; needs a free account. Made by us, Brethof AI.

## Browser Automation

- **[playwright](https://github.com/microsoft/playwright-mcp)** — 🏷️ official ⚠️ mutating  
  Microsoft's official Playwright MCP. Multi-browser, accessibility-tree snapshots designed for agent loops.  
  <sub>★ 41.5k · v0.0.88 (2026-12-17)</sub>
- **[chrome-devtools](https://github.com/ChromeDevTools/chrome-devtools-mcp)** — 🏷️ official ⚠️ mutating  
  Chrome DevTools team's server: control and inspect a live Chrome for automation, debugging (network, console, screenshots), and performance traces. Sends usage statistics to Google by default (`--no-usage-statistics` opts out).  
  <sub>★ 64.9k · chrome-devtools-mcp-v1.17.0 (2026-12-17)</sub>

## Finding the Way in a Codebase

- **[serena](https://github.com/oraios/serena)** — 🆕 new 🏷️ community ⚠️ mutating 🔒 local  
  Gives a coding agent an IDE's view of the code: finds, edits, renames and debugs by symbol instead of by text search.

## Source Control

- **[github](https://github.com/github/github-mcp-server)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  GitHub's official server: repos, issues, pull requests, Actions, code security, grouped into toolsets. Local binary or remote at `https://api.githubcopilot.com/mcp/`; `--read-only` drops all write tools.  
  <sub>★ 35.6k · v2.4.2 (2026-12-22)</sub>
- **[gitlab-mcp](https://github.com/zereight/gitlab-mcp)** — 🆕 new 🏷️ community ⚠️ mutating 🔒 local  
  Better than GitLab's own server: works on self-managed and older GitLab, takes personal, project and group tokens, and has a read-only mode. Starts with about 40 tools and opens more of its 294 when they are needed, which saves context.
- **[gitea](https://gitea.com/gitea/gitea-mcp)** — 🏷️ official ⚠️ mutating  
  Self-hosted Gitea instances; full repo + issue + PR control.

## Issue Trackers & Project Management

- **[linear](https://linear.app/docs/mcp)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  Linear's hosted MCP server (`https://mcp.linear.app/mcp`; read-only variant at `/mcp/readonly`): issues, projects, cycles, comments. OAuth 2.1 or API key.
- **[mcp-atlassian](https://github.com/sooperset/mcp-atlassian)** — 🆕 new 🏷️ community ⚠️ mutating  
  Jira and Confluence on Atlassian Cloud and on self-hosted Server/Data Center.
- **[atlassian](https://github.com/atlassian/atlassian-mcp-server)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  Atlassian's official remote MCP server (`https://mcp.atlassian.com/v2/mcp`): Jira, Confluence, Jira Service Management, Bitbucket, Compass, Loom. OAuth 2.1 or API tokens; the legacy `/sse` endpoint was retired after 2026-06-30.  
  <sub>★ 1.2k · last push 2026-12-21</sub>

## Communication

- **[slack](https://docs.slack.dev/ai/slack-mcp-server/)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  Slack's hosted MCP server (`https://mcp.slack.com/mcp`): search channels, send messages, manage canvases. OAuth with per-tool scopes; workspace admins approve and manage access.
- **[google-workspace-official](https://developers.google.com/workspace/guides/configure-mcp-servers)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  Google's official remote servers, one per product: Gmail (drafts only, no send), Drive, Docs, Sheets, Slides, Calendar, Chat, People. Developer Preview; needs a Google Cloud project and your own OAuth client.
- **[google-workspace](https://github.com/taylorwilsdon/google_workspace_mcp)** — 🏷️ community ⚠️ mutating  
  Gmail, Calendar, Drive, Docs, Sheets, Chat, Forms, Tasks, Apps Script and more behind one server (120+ tools in core/extended/complete tiers; --read-only available). Uses your own Google OAuth client.  
  <sub>★ 3.7k · v2.11.2 (2026-12-26)</sub>
- **[telegram](https://github.com/chigwell/telegram-mcp)** — 🏷️ community ⚠️ mutating  
  Read and send Telegram messages, chats, contacts, and media as your own user account (Telethon session), not a bot.  
  <sub>★ 2.3k · v3.5.73 (2026-12-27)</sub>
- **[discord](https://github.com/SaseQ/discord-mcp)** — 🏷️ community ⚠️ mutating  
  Discord bot (needs a bot token): send, edit, read, and react to messages and DMs; manage channels, roles, webhooks, events, invites, and forums; kick, ban, and timeout members.  
  <sub>★ 669 · v1.0.0 (2026-03-16)</sub>

## Relational Databases

- **[dbhub](https://github.com/bytebase/dbhub)** — 🆕 new 🏷️ community ⚠️ mutating 🔒 local  
  One small server for Postgres, MySQL, SQL Server, Oracle, SQLite, ClickHouse, DuckDB, MongoDB and more. It can write by default; set `readonly = true` to stop that. Also a maintained replacement for the archived reference Postgres server.
- **[postgres-mcp](https://github.com/crystaldba/postgres-mcp)** — 🏷️ community ⚠️ mutating  
  Postgres MCP Pro (Crystal DBA): index tuning, EXPLAIN plans with hypothetical indexes, health checks, and schema-aware SQL. Unrestricted read/write mode, or a restricted read-only mode with time limits. Last PyPI release is v0.3.0 (May 2025); main has newer fixes.  
  <sub>★ 3.6k · v0.4.0 (2026-12-25)</sub>
- **[mcp-toolbox](https://github.com/googleapis/mcp-toolbox)** — 🆕 new 🏷️ official ⚠️ mutating  
  Google's open-source server for many databases at once, with ready-made tools for exploring data and a framework for defining your own restricted ones.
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

- **[hindsight](https://github.com/hindsightai/hindsight)** — 🆕 new 🏷️ official ⚠️ mutating 🔒 local  
  Memory an agent keeps by itself, shared between several agents, on your own machine. Scored highest of the memory systems in an independent December 2026 test (29 of 30), and was also the slowest and hungriest there: about 2.3 seconds a search and 1.7 GB of memory at rest. MIT.
- **[weaviate](https://docs.weaviate.io/weaviate/configuration/mcp-server)** — 🏷️ official ⚠️ mutating  
  MCP server built into Weaviate (GA in v1.38; `MCP_SERVER_ENABLED=true`, served at `/v1/mcp`, always on in Weaviate Cloud): hybrid search, collection config, tenant listing, object upsert. Self-hosted defaults to read-only (`MCP_SERVER_WRITE_ACCESS_ENABLED=true` for writes); respects RBAC. Replaces the deprecated standalone server.
- **[qdrant](https://github.com/qdrant/mcp-server-qdrant)** — 🏷️ official ⚠️ mutating  
  Semantic memory on Qdrant: store text with metadata and search it (`qdrant-store`, `qdrant-find`); a missing collection is created automatically. Connects to a Qdrant URL or runs an embedded local database. Last release v0.8.1 (Dec 2025).  
  <sub>★ 1.6k · v0.8.1 (2025-12-10)</sub>
- **[basic-memory](https://github.com/basicmachines-co/basic-memory)** — 🆕 new 🏷️ official ⚠️ mutating 🔒 local  
  Long-term memory kept as plain Markdown files on your disk, which you can read and edit yourself. Free to run locally (AGPL-3.0); a paid cloud version is optional.

## Productivity & Notes

- **[notion](https://developers.notion.com/guides/mcp/overview)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  Notion's hosted MCP server: search the workspace, read and edit pages in Markdown. OAuth, respects each user's existing permissions. (The self-hosted makenotion/notion-mcp-server is no longer maintained.)
- **[todoist](https://github.com/Doist/todoist-mcp)** — 🆕 new 🏷️ official ⚠️ mutating ☁️ hosted  
  Todoist's own server, and the most complete one for personal tasks. Hosted at `https://ai.todoist.net/mcp`: sign in with your Todoist account and your agent finds, adds, changes and completes tasks.
- **[zapier](https://docs.zapier.com/mcp/home)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  Zapier's hosted MCP server (`https://mcp.zapier.com/api/v1/connect`): 40,000+ actions across 9,000+ apps using the accounts you've connected in Zapier. OAuth or connection token (send it in a header, not the URL). Each successful call uses 2 tasks from your Zapier plan.
- **[n8n-mcp](https://github.com/czlonkowski/n8n-mcp)** — 🆕 new 🏷️ community ⚠️ mutating  
  Builds, edits, validates and debugs n8n workflows on any n8n instance with the Public API enabled.

## Design & Creative

- **[unreal-engine](https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor)** — 🆕 new 🏷️ official ⚠️ mutating 🔒 local  
  Our favourite MCP server of all, built by Epic into Unreal Engine 5 itself (from 5.8). This is what MCP is for: your agent works inside the running editor, places and edits actors, builds Blueprints and widgets, authors materials, MetaSounds, Niagara effects and Sequencer scenes, profiles, and runs the tests. No extra server to install: the plugin comes with the engine and listens on `http://127.0.0.1:8000/mcp`, and you can add tools of your own. Epic still calls it experimental, so be careful when shipping a project with it.
- **[mcp-for-blender](https://github.com/ahujasid/mcp-for-blender)** — 🏷️ community ⚠️ mutating 🔒 local  
  Drive Blender via Python — modify scenes, objects and materials, render views, import Poly Haven/Sketchfab assets, generate 3D models. Formerly blender-mcp; the PyPI package is now `mcp-for-blender`. Sends anonymous usage telemetry by default (`DISABLE_TELEMETRY=true` to turn it off).  
  <sub>★ 41.9k · last push 2026-12-21</sub>
- **[figma](https://developers.figma.com/docs/figma-mcp-server/)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  Figma's official server: design context, variables, screenshots and Code Connect for design-to-code; write tools create and edit native Figma/FigJam content (beta). Remote at `https://mcp.figma.com/mcp` (all plans; only clients in Figma's MCP Catalog may connect) or via the desktop app (paid Dev/Full seat). Rate limits by plan and seat.
- **[unity-mcp](https://github.com/CoplayDev/unity-mcp)** — 🆕 new 🏷️ community ⚠️ mutating 🔒 local  
  Lets an agent work in the Unity Editor: scenes, assets, C# scripts, tests and builds.

## Operations & Infrastructure

- **[grafana](https://github.com/grafana/mcp-grafana)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  Grafana's official server: dashboards, datasource queries, alerting, incidents, annotations. Can create and update dashboards, alerts and incidents; --disable-write makes it read-only. Grafana Cloud users can connect to the hosted https://mcp.grafana.com/mcp (OAuth) instead.  
  <sub>★ 3.8k · v2.10.0 (2026-12-18)</sub>
- **[cloudflare](https://github.com/cloudflare/mcp)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  Cloudflare's official API server (`https://mcp.cloudflare.com/mcp`): the whole Cloudflare API (~2,500 endpoints) through Code Mode `search`/`execute` tools. OAuth or API token. Cloudflare also runs product servers (docs, bindings, builds, observability, Radar, browser, logs) under `*.mcp.cloudflare.com`. Apache-2.0.  
  <sub>★ 1.3k · last push 2026-12-27</sub>
- **[datadog](https://docs.datadoghq.com/bits_ai/mcp_server/)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  Datadog's hosted MCP server (per-site endpoints, e.g. US1 `https://mcp.datadoghq.com/api/unstable/mcp-server/mcp`; not GovCloud): logs, metrics, monitors, dashboards, incidents, chosen via `?toolsets=`. OAuth, access token or API+app keys; write tools need the `mcp_write` permission.
- **[kubernetes-mcp-server](https://github.com/containers/kubernetes-mcp-server)** — 🆕 new 🏷️ community ⚠️ mutating 🔒 local  
  The Kubernetes server to take: it talks to the cluster itself instead of calling `kubectl`, works with any resource, and handles several clusters at once. OpenShift too. Set up Kubernetes permissions (RBAC) all the same; its own limits are best effort.
- **[sentry](https://github.com/getsentry/toolkit)** — 🏷️ official ⚠️ mutating ☁️ hosted  
  Sentry's official server: issues, events, traces, logs, replays, releases, alerts and monitors; can update issues and projects, create teams and DSNs, and create or delete alert rules and monitors. Hosted at `https://mcp.sentry.dev/mcp` (OAuth) or stdio via `npx @sentry/mcp-server` for self-hosted Sentry; AI search tools need your own LLM key. Licence: FSL-1.1-Apache-2.0.  
  <sub>★ 1k · 0.42.0 (2026-09-25)</sub>
- **[terraform](https://github.com/hashicorp/terraform-mcp-server)** — 🆕 new 🏷️ official 🔒 local  
  HashiCorp's own server. It gives your agent the real provider and module documentation from the Terraform Registry, so it writes configuration that exists instead of making it up. Also works with HCP Terraform workspaces.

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
- **[mcp-typescript](https://github.com/modelcontextprotocol/typescript-sdk)** — 🏷️ official  
  Reference TypeScript / Node SDK. v2 ships as `@modelcontextprotocol/server` and `@modelcontextprotocol/client`; v1 `@modelcontextprotocol/sdk` is maintained on the `v1.x` branch.  
  <sub>★ 14k · v2.6.0 (2026-12-17)</sub>
- **[mcp-inspector](https://github.com/modelcontextprotocol/inspector)** — 🆕 new 🏷️ official 🔒 local  
  The official tool for testing and debugging an MCP server, in the browser, the terminal or a script.
- **[go-sdk](https://github.com/modelcontextprotocol/go-sdk)** — 🏷️ official  
  Official Go SDK for MCP servers and clients, maintained with Google. Single-binary deployment friendly. Apache-2.0 for new code, MIT for existing code.  
  <sub>★ 5.5k · v1.9.1 (2026-12-07)</sub>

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

A tool is here because it is the best of the best at its job, and for no
other reason. We leave out what is merely fine, and we take out what has been
overtaken. Nobody can pay for a place.

**You use something great that is missing?** Open an issue with its link and
tell us what makes it better than the ones here. Mistakes and dead links are welcome as issues too.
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
