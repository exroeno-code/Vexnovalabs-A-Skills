---
name: blender-production
description: "Use when planning or producing Blender-based 3D models, environments, animation, VFX, architectural visualization, game assets, procedural geometry, rendering, or export pipelines. Invoke for Blender, 3D modeling, Blender MCP, geometry nodes, UVs, rigging, materials, and game-ready assets."
license: MIT
metadata:
  author: VEXNOVA LABS
  version: "1.0.0"
  domain: design-and-media
  role: orchestrator
  triggers: Blender, 3D modeling, procedural geometry, animation, VFX, rendering, game art, architecture visualization, Blender MCP
  related-skills: blender-director, blender-modeler, hard-surface, environment-artist, geometry-nodes, animation, rendering, qa-review, export-pipeline
---

# Blender Production

A VEXNOVA routing skill for the imported Blender Skills Pack. Use it when a task requires Blender-based 3D creation or production workflows.

## Required routing

1. Read the complete upstream `blender-director` skill at `design-and-media/external/blender-skills/.claude/skills/blender-director/SKILL.md` for complex Blender work.
2. Select the narrowest specialist skill(s) for the task from the imported pack. Read each selected `SKILL.md` completely.
3. Inspect and read the referenced resources before following a workflow. The 176 shared and skill-specific references are preserved alongside their source skills.
4. Follow the pack's production pipeline: plan, model, produce, validate, optimize, and export. Do not skip QA or asset validation for deliverables.
5. Preserve the upstream skill text and MIT attribution. Do not claim upstream skills as VEXNOVA-authored.

## Tool and runtime boundary

- Do not assume Blender or BlenderMCP is installed or connected.
- Use Blender MCP only when the user has requested Blender execution and a supported, trusted connection is actually available.
- The upstream `execute_blender_code` tool runs arbitrary Python inside the live Blender process. Treat it as code execution, not a sandbox. Review code, save a backup, use trusted projects, keep MCP bound to loopback, and obtain user approval before destructive or external side effects.
- Never place API keys, tokens, or other secrets in skill files, scripts, scene files, or commits.
- The `meshy-3d` skill can consume paid API credits. Obtain explicit approval before making paid generation requests.
- If required software, MCP tools, dependencies, or credentials are unavailable, state the limitation and provide a non-executing plan instead of pretending the task was completed.

## Useful specialist routes

| Goal | Start with |
|---|---|
| Any complex Blender production | `blender-director` |
| Hard-surface objects and props | `hard-surface`, `prop-artist` |
| Environments and architecture | `environment-artist`, `archviz` |
| Character and creature work | `character-artist`, `creature-artist` |
| Procedural modeling | `geometry-nodes`, `procedural-modeling` |
| Animation and rigging | `animation`, `rigging` |
| Lighting and final images | `lighting`, `rendering`, `compositing` |
| Game-engine delivery | `asset-optimization`, `qa-review`, `export-pipeline`, plus the relevant engine exporter |

For full skill discovery, use the [Blender Skills Guide](../external/blender-skills/SKILLS_GUIDE.md) and the [VEXNOVA Blender collection index](../../docs/SKILL_INDEX.md).
