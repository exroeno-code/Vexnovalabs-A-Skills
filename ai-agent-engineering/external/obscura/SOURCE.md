# Source note — Obscura browser automation

- **Project:** Obscura
- **Upstream:** https://github.com/h4ckf0r0day/obscura
- **Website:** https://obscura.sh
- **Reviewed:** 2026-12-28
- **Upstream license:** Apache License 2.0
- **Reviewed upstream branch:** `main`
- **Reviewed upstream commit:** `d7f03a4f6effda4907c6ea2464120dc30bff32c5`
- **Imported material:** One VEXNOVA-authored integration guide (`obscura-browser-automation/SKILL.md`) and the upstream Apache-2.0 license text.
- **Not imported:** Obscura source code, binaries, MCP server, dependencies, or upstream documentation.
- **Runtime status:** Documentation-only. No installation, execution, integration, or compatibility test was performed.
- **Security note:** The upstream project runs untrusted page JavaScript through V8 and documents network-egress and isolation considerations. The VEXNOVA guide requires local/private CDP exposure, bounded collection, default network protections, and prohibits bypassing access controls or using stealth for evasion.
