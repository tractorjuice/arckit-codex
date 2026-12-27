---
name: arckit-start
description: "Get oriented with ArcKit — guided project onboarding, workflow selection, and command recommendations"
---

> **Where ArcKit's own files are.** A path below that starts `.arckit/templates/`, `.arckit/references/`, `.arckit/scripts/`, `.arckit/schemas/`, `.arckit/config/`, `.arckit/data/`, `.arckit/skills/` or `.arckit/hooks/` names a file ArcKit ships. Use the project's copy when it exists; `arckit init --ai codex` creates one. If it doesn't, use the copy in this plugin: drop `.arckit/` and resolve the rest against the folder two levels above this `SKILL.md`, which is the plugin's root. So `.arckit/templates/adr-template.md` is `<plugin root>/templates/adr-template.md`, and a command gets the absolute path, as in `node "<plugin root>/scripts/generate-document-id.mjs"`. Every other `.arckit/` path, such as `.arckit/templates-custom/` or `.arckit/doc-types.json`, belongs to the project and is used as written.

# ArcKit: Project Onboarding

Use the **architecture-workflow** skill to guide this user through project onboarding and workflow selection.

## User Input

```text
$ARGUMENTS
```

## Instructions

1. Follow the architecture-workflow skill process exactly
2. Treat `$ARGUMENTS` as part of the request: whatever it settles (sector, project type, goal such as "procurement" or "governance review") is not asked again
3. The skill reads the project state, asks in one call only about what the request and the project don't settle (`.arckit/references/interview-pattern.md`), and presents a command plan that starts at the first step not yet done
4. Do NOT run any commands — only present the recommended plan for the user to execute
