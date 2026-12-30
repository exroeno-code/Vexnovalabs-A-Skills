# Source and integration notes — Blender Skills

## Upstream provenance

- **Project:** [arjun988/blender-skills](https://github.com/arjun988/blender-skills)
- **Reviewed branch:** `main`
- **Pinned commit:** `7867ac6d76b274f6b7fce65d53d996e4aed3ef2c`
- **Pinned commit date:** 2026-12-29
- **Upstream release metadata:** `2.2.0` (95 skills; 176 references)
- **License:** MIT. The original upstream `LICENSE` is preserved in this package.

The imported material remains an upstream contribution. It is not presented as VEXNOVA-authored work.

## Imported scope

- All **95 upstream `SKILL.md` packages** and their **176 supporting Markdown reference files** from `.claude/skills/` (271 files), plus the exact 271-file `.cursor/skills/` mirror. The mirror is preserved for native Cursor compatibility and because the upstream validator checks parity between both directories.
- The upstream README, quick start, skill guide, contributing guide, security policy, changelog, Claude project instructions, and local skill-development guide.
- The Blender MCP setup guide and both client MCP configuration examples (`.mcp.json` and `.cursor/mcp.json`).
- The original Claude plugin manifests.
- The Node.js installer CLI, `package.json`, lite skill pack, version metadata, Python validator, and release-packaging script.
- The upstream Next.js documentation/catalogue site source and its package metadata/lockfile.
- The upstream Blender logo and website banner assets.

## Deliberate exclusions

- Upstream `.cursor/skills/` is preserved as an exact mirror of `.claude/skills/`; both layouts are retained for compatibility.
- Upstream `.github/` workflows and issue/PR templates are not copied into the parent VEXNOVA repository. At this nested path they would not run as repository workflows and could mislead maintainers.
- Upstream Git history is not mirrored.

## Runtime, dependencies, and security

This is a source import, not an installation. Blender, BlenderMCP, `uv`, Node dependencies, and any third-party APIs still need separate setup and verification.

- BlenderMCP is a separate upstream project: https://github.com/ahujasid/blender-mcp
- The upstream MCP setup launches `uvx --python 3.11 blender-mcp` and connects to Blender on loopback (`localhost:9876`). Review the MCP configuration before enabling it in any agent client.
- The upstream security policy identifies `execute_blender_code` as arbitrary Python execution inside the running Blender process. It is **not sandboxed** by the skill pack. Save project files, inspect code, use trusted projects, and keep the MCP endpoint local.
- Keep API credentials in environment variables or the relevant add-on settings. Never commit API keys or secrets.
- The `meshy-3d` workflow may call a paid Meshy API and consume credits. Do not submit paid requests without explicit user approval.
- Inspect the installer before use. Run its dry-run first; its `--clean` option removes matching installed skill folders from the selected destination.
- Website and packaging dependencies are listed in the imported package manifests. They have not been installed or audited here.

## Verification status

The upstream metadata, source tree, key setup/security documents, package manifest, installer, validation script, and license were inspected. All 271 upstream `.claude/skills/` file blob SHAs were verified against the pinned upstream tree; the Cursor mirror reuses those exact blobs. The source snapshot is pinned to the commit above.

- **Blender installed or launched:** no.
- **BlenderMCP installed/configured/started:** no.
- **Node or Python dependencies installed:** no.
- **Installer executed:** no.
- **Website built or deployed:** no.
- **Blender scene or MCP operation tested:** no.
- **Full source/dependency/security audit:** not performed.

Before activating or redistributing components, check the pinned source, preserve MIT notices, inspect scripts and dependencies, and test in an isolated development environment.
