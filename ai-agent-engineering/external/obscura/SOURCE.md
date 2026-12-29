# Source note — Obscura browser automation

## Upstream project

- **Project:** [h4ckf0r0day/obscura](https://github.com/h4ckf0r0day/obscura)
- **Website:** https://obscura.sh
- **Reviewed branch:** `main`
- **Pinned upstream commit:** `d7f03a4f6effda4907c6ea2464120dc30bff32c5`
- **Commit date:** 2026-12-28
- **License:** Apache License 2.0; the original license is preserved at `ai-agent-engineering/external/obscura/LICENSE`.

## What this archive includes

- One VEXNOVA-authored, governed integration skill at `obscura-browser-automation/SKILL.md`.
- The original upstream README at `upstream/README.md`.
- The upstream security policy at `upstream/SECURITY.md`.
- All 24 official Markdown documents from the upstream `docs/` directory at the reviewed commit, preserving their original relative filenames under `upstream/docs/`.
- The adjacent upstream Apache-2.0 license.

The complete documentation set covers installation, CLI usage, MCP, Playwright, Puppeteer, data extraction, environment variables, request interception, cookies/storage, identities, stealth/proxies, production operation, source builds, architecture, media, and testing.

## What is not included

This documentation import is not a software installation or a complete source mirror. It excludes:

- Rust workspace and crate source code, Cargo manifests/lockfiles, and tests.
- CLI binaries, Docker images, and compiled artifacts.
- MCP server/runtime binaries and third-party dependencies.
- Benchmark fixtures and code-generation/build artifacts.
- Image assets from the upstream README (which remain linked from upstream where referenced).

The upstream repository contains a substantial Rust/V8 browser-engine implementation. Keeping runtime code and binaries out of the skills archive avoids presenting documentation as a verified installation and avoids importing an unreviewed executable stack.

## Security and agent-use notes

The upstream security policy states that Obscura executes untrusted page JavaScript in-process through V8. Watchdogs and default network-egress protections reduce risk but do not replace operating-system isolation against a native-code compromise.

The VEXNOVA wrapper therefore requires restricted OS/container/VM isolation for untrusted pages, loopback/private CDP endpoints, authenticated and narrowly exposed HTTP MCP only when separately approved, and default private-network blocking. It warns that persisted cookies are plaintext session credentials, requires isolated and protected profiles, and prohibits stealth/proxy/identity rotation to bypass anti-abuse controls. Human approval is required before browser actions with external side effects.

## Review and verification status

The review covered the upstream README, all official Markdown documentation, the upstream security policy, and the Apache-2.0 license at the pinned commit. This was a documentation and integration review, not a full Rust source-code, dependency, binary, or runtime security audit.

- **Runtime installed:** no.
- **CDP server started:** no.
- **MCP server configured:** no.
- **Docker image pulled or started:** no.
- **Target websites tested:** none.
- **Compatibility or performance tests:** not run.
- **License:** verified as Apache-2.0; the existing local license blob matches the upstream license.

Before installing or upgrading Obscura, check upstream releases and security advisories, inspect the deployment configuration, pin a release/commit, and validate it in an isolated environment. The documentation snapshot should be refreshed and re-reviewed when the upstream version changes.
