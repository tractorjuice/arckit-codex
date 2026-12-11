---
name: arckit-export-okf
description: "Export ArcKit project artifacts as an Open Knowledge Format bundle without changing source ARC files"
---

> **Where ArcKit's own files are.** A path below that starts `.arckit/templates/`, `.arckit/references/`, `.arckit/scripts/`, `.arckit/schemas/`, `.arckit/config/`, `.arckit/data/`, `.arckit/skills/` or `.arckit/hooks/` names a file ArcKit ships. Use the project's copy when it exists; `arckit init --ai codex` creates one. If it doesn't, use the copy in this plugin: drop `.arckit/` and resolve the rest against the folder two levels above this `SKILL.md`, which is the plugin's root. So `.arckit/templates/adr-template.md` is `<plugin root>/templates/adr-template.md`, and a command gets the absolute path, as in `node "<plugin root>/scripts/generate-document-id.mjs"`. Every other `.arckit/` path, such as `.arckit/templates-custom/` or `.arckit/doc-types.json`, belongs to the project and is used as written.

# ArcKit: Export OKF Bundle

Export ArcKit ARC artifacts into an Open Knowledge Format-shaped Markdown bundle. This command writes enriched copies under the requested output directory and leaves source files in `projects/` unchanged.

## User Input

```text
$ARGUMENTS
```

## Process

1. Parse the user input. Require either `--all` or `--project <id>`. Use `--out okf` when no output path is supplied.
2. Run the export script from the repository root:

```bash
node .arckit/scripts/export-okf.mjs $ARGUMENTS
```

3. Read the JSON summary from the script output.
4. Report the output directory, artifact count, included projects, warnings, and the generated `index.md` / `log.md` files.

## Success Criteria

- The export command completes successfully.
- Source files under `projects/` are not modified.
- Exported Markdown files include OKF frontmatter with ArcKit metadata.
- The output directory contains `index.md` and `log.md`.

## Example Usage

```text
$arckit-export-okf --project 001 --out okf/001
$arckit-export-okf --all --out okf/all
```

## Key References

| Reference | URL |
|---|---|
| Open Knowledge Format blog | https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing |
| OKF proposal gist | https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f |

## Notes

- This is an interoperability export, not a native ArcKit storage-mode change.
- The export mirrors each source path beneath the output directory so provenance is clear.
- Existing source frontmatter is preserved and merged in the exported copy.
