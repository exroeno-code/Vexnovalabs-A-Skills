# Changelog

All notable repository changes are documented here.

## 2026-12-30

- Added the MIT-licensed Harness² Harness Optimizer package from kenhuangus/harness2-skill at pinned revision 64c373cbd9c2c4520efee84a6340506f546aca32, including its references, scripts, templates, and acceptance suite. Added a VEXNOVA adapter with spend, data-disclosure, network-isolation, validation, and human-adoption gates. The separate Google Research Harness² dependency was not vendored or installed; no model-backed run or tests were executed.
- Added the Apache-2.0 agent-browser discovery skill, README, and license from vercel-labs/agent-browser at pinned revision e461e8e92fc8b90d1952259f52b0351045ee6594. Added a VEXNOVA governed-automation adapter. The native CLI, browser runtime, and MCP service were not installed or started.
- Updated the skill index, README, and external import register to 453 indexed entries. The Blender Cursor mirror remains a mirrored compatibility tree and is not counted as additional logical skills.

- Expanded the existing Obscura agent integration with the upstream README, security policy, and all 24 official Markdown documentation files pinned to commit `d7f03a4f6effda4907c6ea2464120dc30bff32c5`. Updated the VEXNOVA wrapper with V8 isolation, loopback CDP/MCP, private-network, plaintext-cookie, non-stealth, and human-approval guardrails. Runtime installation and target testing remain out of scope.
- Added the Decepticon agent integration under `ai-security/external/decepticon/`, preserving the upstream skill, MCP reference, CLI examples, external-agent guide, security policy, and Apache-2.0 license at a pinned source revision.
- Added a VEXNOVA-governed `SKILL.md` wrapper with written-authorization, exact-scope, runtime-isolation, and per-engagement human-approval gates. The Decepticon runtime is not installed or activated.
- Updated the README, skill index, external import notes, and archive count to 353 before the Blender Skills addition.
- Added the pinned `arjun988/blender-skills` 2.2.0 collection under `design-and-media/external/blender-skills/`: all 95 skills, 176 supporting references, the exact Cursor mirror, source documentation, plugin and MCP metadata, Node.js installer, validation/release utilities, package manifests, and the Next.js catalogue site source/assets. Preserved the upstream MIT license and recorded the reviewed revision and exclusions.
- Added the VEXNOVA-authored `design-and-media/blender-production/SKILL.md` router with Blender MCP arbitrary-code-execution, local endpoint, backup, secrets, and paid Meshy API approval guardrails.
- Excluded upstream CI workflows/issue templates because they would not be active at the nested vendor path; did not install Blender, BlenderMCP, dependencies, or deploy the site.
- Updated the README, skill index, external import register, and indexed package count to 449.

## 2026-12-28

- Added 53 MIT-licensed marketing skill entrypoints from Corey Haines's `marketingskills` collection, preserving the upstream license and version reference. Supporting references, assets, scripts, integrations, and runtime remain upstream; the limitations are recorded in the source note.
- Updated the marketing skill index, external import notes, README, and archive count to 352.

- Added a VEXNOVA-authored, authorization-gated web application security assessment guide referencing frendysanusi/agent-pentest-skills. No upstream files or payloads are redistributed because the reviewed upstream revision declares no license.
- Recorded upstream provenance, licensing status, review scope, and safety boundaries; updated the skill index, README, and archive count to 299.

- Added a VEXNOVA-authored Obscura browser-automation integration skill with upstream provenance and Apache-2.0 license preservation. The import is documentation-only; no upstream runtime or binaries are bundled.
- Updated the skill index, external import notes, and archive counts.

## 2026-12-21

- Added 13 MIT-licensed Instagram content skills from [Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill), including local caption, hook, humanization, timing, and swipe-file utilities.
- Added provenance and runtime limitations to `marketing-and-growth/external/instagram-agent-skill/SOURCE.md` and `docs/EXTERNAL-SKILL-IMPORTS.md`.
- Updated `README.md` and `docs/SKILL_INDEX.md` for the new collection.

## Unreleased

### Added
- Skill usage instructions and troubleshooting FAQ.
- Windows batch and PowerShell installers with opt-in agent-directory targets.
- Skill discovery, search, structural validation, and compatibility utilities.
- Agent configuration templates and a multi-agent workflow example.
- Security policy and repository maintenance guidance.

### Notes
- Existing archive layout and package contents are preserved.
- No package manager, distribution package, or release artifact workflow is introduced in this update.
