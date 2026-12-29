# Decepticon — source and integration note

## Upstream project

- **Project:** [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)
- **Purpose:** an autonomous offensive-security / red-team platform with a CLI, Docker-backed services, specialist agents, and optional MCP integration.
- **Reviewed branch:** `main`
- **Pinned reviewed revision:** `4a2fe170dc0569b2229fe95cee30b06531297c57`
- **Reviewed:** 2026-12-30
- **License:** Apache License 2.0; the complete upstream `LICENSE` file is preserved in this directory.
- **Security policy:** [upstream SECURITY.md](upstream/SECURITY.md) states that Decepticon is intended for authorized red-team engagements only.

## What this archive includes

The upstream files are preserved under `upstream/`:

- `skills/decepticon/SKILL.md`
- `skills/decepticon/reference.md`
- `skills/decepticon/examples.md`
- `docs/integrations/external-agents.md`
- `SECURITY.md`
- `LICENSE` (at the integration root)

The top-level `SKILL.md` is a VEXNOVA-authored governance wrapper. It adds stricter authorization, scope, human-approval, isolation, and reporting rules while retaining the upstream materials for reference. The original upstream skill is not overwritten.

## What is not included

This is an **agent-documentation integration, not a software/runtime installation**. It does not include or install:

- Decepticon CLI binaries or package source.
- Docker Compose files, images, containers, or services.
- LangGraph/agent backends, specialist-agent runtime code, or model configuration.
- Blue Cell receiver, monitor, sensors, or event-capture services.
- Runtime dependencies, credentials, API tokens, or target data.

The upstream project is substantially larger than a small standalone utility. Keeping the runtime out of the skills archive avoids adding an unreviewed offensive-security stack to every agent environment.

## Safety and operational limits

- The integration is for assets the operator owns or is explicitly authorized to test.
- Written authorization, exact allowlisted targets, exclusions, a rules-of-engagement record, and enforceable environment isolation are required before active testing.
- Human approval is required before each engagement launch, including MCP background launches.
- No phishing, credential attacks, data exfiltration, persistence, network pivoting, denial-of-service, destructive testing, or out-of-scope probing.
- If the runtime cannot enforce the approved scope or its network access cannot be verified, use offline review and planning only.

The original upstream security policy is preserved as reference. The VEXNOVA wrapper is deliberately stricter for use by agents in this archive.

## Review and verification status

The review covered the pinned upstream agent skill, MCP reference, CLI examples, external-agent integration guide, license, and security policy. This was a focused integration review, **not** a complete source-code, Docker-image, or runtime security audit.

- **Runtime installed:** no.
- **MCP server configured:** no.
- **Docker services started:** no.
- **Targets tested:** none.
- **Runtime smoke test:** not run because no runtime was installed.
- **Repository checks:** paths, index entries, source attribution, license presence, and documentation links are checked as part of this change.

Use the pinned source revision for reproducibility. Re-review upstream changes, release status, license notices, and runtime isolation before upgrading or installing the platform.
