# MCP-2-STANDARD — Model Context Protocol v2 (`2026-07-28`) only

**RULE.** Every RIG-owned MCP server, BAMA CLI (`<cli> mcp`), coding-agent configuration,
and owned non-fork `mrodgersjs-web` repository MUST speak **MCP 2 (protocol revision
`2026-07-28`)** exclusively. Legacy `initialize` handshakes, `Mcp-Session-Id` headers,
HTTP+SSE `GET` streams, `ping`, and v1 SDK pins (`mcp<2`, `@modelcontextprotocol/sdk@1.x`)
are prohibited inside RIG repositories.

## The laws
1. **Strict `2026-07-28` on every RIG server.** Every server MUST implement
   `server/discover` advertising `supportedVersions: ["2026-07-28"]`, require
   `_meta["io.modelcontextprotocol/protocolVersion"] == "2026-07-28"` on every RPC,
   emit `resultType: "complete"` and `_meta["io.modelcontextprotocol/serverInfo"]` on
   every result, emit `ttlMs` and `cacheScope` on cacheable results (`server/discover`,
   `tools/list`, `resources/list`, `resources/read`, `prompts/list`), and return
   deterministically sorted `tools/list`.
2. **Fail closed on legacy handshakes (`-32022`).** Any `initialize` request or request
   carrying an unsupported/missing `_meta` protocol version MUST return JSON-RPC error
   `-32022` (`UnsupportedProtocolVersionError`) with `data: {"supported": ["2026-07-28"], "requested": "<ver>"}`.
3. **Edge-only compatibility shim for legacy-capped clients.** Legacy protocol translation
   NEVER lives inside repositories. Clients whose vendor binary has not yet shipped
   `2026-07-28` (Aside Daemon `1.26.1126.1736` max `2025-11-25`, Prime Agent `0.10.3` max
   `2025-06-18`) connect exclusively via `/Users/rig128gb/.rig/bin/mcp2-bridge`. Native
   MCP 2 clients (Claude Code, Codex CLI, OMP, OpenCode, Hermes) connect directly.
4. **SDK & runtime pins.** Stdlib-only servers use `/Users/rig128gb/.rig/lib/mcp2/mcp2_stdio.py`
   (or self-contained equivalent). SDK-based servers MUST pin Python `mcp>=2.3.0` or
   TypeScript `@modelcontextprotocol/server>=2.4.0` / `@modelcontextprotocol/client>=2.4.0`.
   `mcp[cli]<2` and `@modelcontextprotocol/sdk@1.x` fail CI.
5. **Stateless Streamable HTTP.** Remote/HTTP MCP 2 servers expose one `POST`-only endpoint
   requiring `MCP-Protocol-Version: 2026-07-28`, `Mcp-Method`, and `Mcp-Name`, with RFC 9207
   issuer validation and Client ID Metadata Documents (CIMD) for auth. Deprecated features
   (`Roots`, `Sampling`, `Logging`, HTTP+SSE `GET`, DCR) are not added to new servers.

## Why
Dual-era fallbacks silently become permanent maintenance debt and hide protocol drift.
Keeping every repo strictly on `2026-07-28` with one removable edge bridge (`mcp2-bridge`)
eliminates session fragility while keeping Aside and Prime 100% operational today.

## How to apply
- Verify any stdio server: `python3 /Users/rig128gb/.rig/bin/mcp2-check --server <cmd>`
- Verify Aside/Prime bridge compatibility: `python3 /Users/rig128gb/.rig/bin/mcp2-check --via-bridge <cmd>`
- Audit all local clients: `python3 /Users/rig128gb/.rig/bin/mcp2-client-audit --verify`

---
*Version 1 · 2026-11-26 · [RIG-BUILD-METHOD](./RIG-BUILD-METHOD.md).*
