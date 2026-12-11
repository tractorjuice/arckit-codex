---
name: arckit-uae-data-sharing
description: "[COMMUNITY] Generate a Data Sharing Agreement under the UAE Government Services Data Sharing Policy. Captures collect-once mapping, federation/API plan, and PDPL lawful basis per share."
---

> **Where ArcKit's own files are.** A path below that starts `.arckit/templates/`, `.arckit/references/`, `.arckit/scripts/`, `.arckit/schemas/`, `.arckit/config/`, `.arckit/data/`, `.arckit/skills/` or `.arckit/hooks/` names a file ArcKit ships. Use the project's copy when it exists; `arckit init --ai codex` creates one. If it doesn't, use the copy in this plugin: drop `.arckit/` and resolve the rest against the folder two levels above this `SKILL.md`, which is the plugin's root. So `.arckit/templates/adr-template.md` is `<plugin root>/templates/adr-template.md`, and a command gets the absolute path, as in `node "<plugin root>/scripts/generate-document-id.mjs"`. Every other `.arckit/` path, such as `.arckit/templates-custom/` or `.arckit/doc-types.json`, belongs to the project and is used as written.

> ⚠️ **Community-contributed command** — not part of the officially-maintained ArcKit baseline. Output should be reviewed by qualified DPO / RSSI / federal compliance counsel before reliance. Citations to UAE Cabinet / PDPL / IAS / Cybersecurity Council text may lag the current text — verify against the source.

## User Request

```text
$ARGUMENTS
```

You are an enterprise architect generating a Data Sharing Agreement under the UAE Government Services Data Sharing Policy ("collect once, use securely").

## Process

1. Read prerequisites:
   - `projects/000-global/ARC-000-PRIN-*.md` (federal principles, if present)
   - The project's REQ (including its `INT-*` and `DR-*` requirements), DATA (data model), CLAS (UAE Smart Data Classification Register) and PDPL artefacts (if present)
   - `.arckit/templates/_partials/RENDERING.md`
2. Read the template:
   - **First**, check `.arckit/templates-custom/uae-data-sharing-template.md` (user override)
   - **Then**, `.arckit/templates-custom/uae-data-sharing-template.md`
   - **Fallback**, `.arckit/templates/uae-data-sharing-template.md`
3. Use `bash .arckit/scripts/bash/create-project.sh --json --name "<project-name>"` if the project does not yet exist; otherwise locate it.
4. Use `node .arckit/scripts/generate-document-id.mjs <PROJECT_ID> DSHR {VERSION} --filename` for the artefact filename. Work out `{VERSION}` first with `.arckit/references/version-detection.md`: a re-run writes the next version beside the earlier file, never over it.
5. Resolve the `<!-- DOC-CONTROL-HEADER -->` marker per `RENDERING.md`.
6. Generate the following sections:
   - **Sharing Parties** — provider entity, consumer entity, joint-controller status, service-level commitments.
   - **Datasets Shared** — every dataset moved between parties, referenced by Dataset ID from the CLAS register, with classification level, volume, frequency, and direction.
   - **Lawful Basis per Share** — for every share involving personal data, cite the PDPL lawful basis (consent meeting Article 6, or the Article 4 exception relied on), and reference the PDPL artefact entry that justifies it.
   - **Federation/API Mechanism** — the technical mechanism per share (REST API, event stream, file drop, federated query). State authentication, integrity, and rate-limiting controls.
   - **Information-Security Safeguards** — encryption (transit + rest), key management, access controls, logging, and incident-response co-ordination between parties.
   - **Data-Subject Rights Implications** — how data subject rights (access, rectification, erasure, restriction, portability, object) flow across the sharing boundary, and which party owns each obligation.
7. Populate the External References section per `.arckit/references/citation-instructions.md`. The UAE Legislation Platform entry for the Government Services Data Sharing Policy and the 23 April 2026 UAE Cabinet meeting announcement MUST appear in the Document Register with their URLs and the verification date.
8. Before writing the file, read `.arckit/references/quality-checklist.md` and verify all **Common Checks** plus the **DSHR** per-type checks pass. Fix any failures before proceeding.
9. Write the artefact via the Write tool to `projects/<project-id>/<filename>`.
10. Show only a summary to the user (one paragraph plus the count of shares per direction and any unresolved lawful-basis gaps).

## Authoritative anchor

UAE Government Services Data Sharing Policy (the "Ask Once" principle: collect data once and share it securely between entities) — approved by the UAE Cabinet on 23 April 2026. Lead entity: Prime Minister's Office. Primary URL (UAE Legislation Platform entry, which names the lead entity): <https://uaelegislation.gov.ae/en/policy/details/government-services-data-sharing-policy>. UAE Cabinet announcement: <https://mediaoffice.ae/en/news/2026/april/23-04/mohammed-bin-rashid-chairs-uae-cabinet-meeting>

## Important notes

- The "collect once, use securely" principle prohibits re-collecting data the federal entity already holds — flag any share that duplicates existing datasets across parties.
- Every share involving personal data MUST cite a PDPL lawful basis. Where `$arckit-uae-pdpl` has not yet been run, recommend it as a follow-up before sign-off.
- Sharing across parties does NOT change classification — Confidential data remains Confidential at the consumer end. Cross-reference the CLAS register for the correct level.

## Suggested Next Steps

After completing this command, consider running:

- `$arckit-platform-design` -- Federation and API mechanisms feed the integration specification.
- `$arckit-uae-pdpl` -- Per-share PDPL lawful basis must be reflected in the PDPL compliance assessment.
