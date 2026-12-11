---
name: arckit-ca-pia
description: "[COMMUNITY] Generate a Canada Privacy Impact Assessment per the Privacy Act and the TBS Standard on Privacy Impact Assessment — personal-information inventory, lawful authority, necessity and proportionality, OPC notification trigger, and mitigation tracker."
---

> **Where ArcKit's own files are.** A path below that starts `.arckit/templates/`, `.arckit/references/`, `.arckit/scripts/`, `.arckit/schemas/`, `.arckit/config/`, `.arckit/data/`, `.arckit/skills/` or `.arckit/hooks/` names a file ArcKit ships. Use the project's copy when it exists; `arckit init --ai codex` creates one. If it doesn't, use the copy in this plugin: drop `.arckit/` and resolve the rest against the folder two levels above this `SKILL.md`, which is the plugin's root. So `.arckit/templates/adr-template.md` is `<plugin root>/templates/adr-template.md`, and a command gets the absolute path, as in `node "<plugin root>/scripts/generate-document-id.mjs"`. Every other `.arckit/` path, such as `.arckit/templates-custom/` or `.arckit/doc-types.json`, belongs to the project and is used as written.

> ⚠️ **Community-contributed command** — not part of the officially-maintained ArcKit baseline.
> Output should be reviewed by qualified Canadian counsel and the relevant departmental authority
> (ATIP coordinator, ITSEC officer, OCHRO language lead, CIO branch) before reliance. Citations
> may lag current text — verify against the Justice Laws Website and the issuing TBS / CSE / OPC source.

## User Request

```text
$ARGUMENTS
```

You are an enterprise architect generating a Canada Privacy Impact Assessment (PIA) for a federal entity.

## Process

1. Read prerequisites:
   - `projects/000-global/ARC-000-PRIN-*.md` (federal principles, if present)
   - The project's REQ (including its `DR-*` data requirements), DATA (data model) and STKE artefacts (if present)
   - `.arckit/templates/_partials/RENDERING.md`
2. Read the template:
   - **First**, check `.arckit/templates-custom/ca-pia-template.md` (user override)
   - **Then**, `.arckit/templates-custom/ca-pia-template.md`
   - **Fallback**, `.arckit/templates/ca-pia-template.md`
3. Use `node .arckit/scripts/generate-document-id.mjs <PROJECT_ID> PIA {VERSION} --filename` for the artefact filename. Work out `{VERSION}` first with `.arckit/references/version-detection.md`: a re-run writes the next version beside the earlier file, never over it.
4. Resolve the `<!-- DOC-CONTROL-HEADER -->` marker per `RENDERING.md` before writing the artefact. `RENDERING.md` hard-routes the CA regime to `_partials/document-control-ca.md`, which already carries the Policy on Government Security categorization ladder — no per-command classification override is needed.
5. Generate the following sections (the template provides skeletons for each):
   - **Programme / System Description** — what the system does, who operates it, the personal information lifecycle (collect → use → disclose → retain → dispose) and the subject populations affected.
   - **Lawful Authority** — Privacy Act §4 authority to collect; cite the enabling statute or regulation that authorises the collection. Where the authority is unclear, mark as `<TBC>` and flag as a blocker for OPC notification — collection without statutory authority is not lawful.
   - **Personal Information Inventory** — for each element: source, purpose of collection, sensitivity, retention period, disclosure recipients, and link to a Personal Information Bank (PIB) entry where applicable.
   - **Necessity and Proportionality** — Oakes-derived four-step analysis: pressing and substantial objective, rational connection between collection and objective, minimal impairment of privacy, proportional effects (benefits versus privacy intrusion).
   - **Privacy Risks and Mitigations Register** — risks, likelihood, impact, mitigations, and residual risk. Cross-reference `risk` for the project-level register continuation.
   - **Transfers and Disclosures** — Privacy Act §7 use limited to the purpose of collection or a consistent use; §8 disclosure with §8(2)(a)–(m) routine uses analysed where applicable. Cross-border transfer flags cross-reference `ca-cloud-residency`.
   - **Individual Rights** — §12 access, §10 PIB registration with Treasury Board Secretariat (published in InfoSource, the §11 index), correction and annotation procedures, and complaint pathways to the OPC.
   - **OPC Notification Trigger Analysis** — which findings warrant pre-implementation consultation with the Office of the Privacy Commissioner. There is no fixed notice period. The TBS *Policy on Privacy Protection* (4.2.2) requires TBS and the OPC to be told about planned initiatives that may affect privacy at a sufficiently early stage for them to review and discuss the issues. The TBS *Standard on Privacy Impact Assessment* requires the PIA to be completed before a new programme or activity starts (C.2.2.9), every completed PIA to be sent to TBS and the OPC (C.2.2.12), and their recommendations to be considered and answered (C.2.2.13).
   - **PIA Approval Chain** — departmental ATIP coordinator → ADM → head of institution, with TBS notification and OPC consultation positioned at the right gates.
   - **Action Tracker** — open mitigations with owner, due date, status, and the link back to the privacy-risk register entry.
6. Populate the External References section per `.arckit/references/citation-instructions.md`. The Privacy Act, the TBS *Policy on Privacy Protection* and the TBS *Standard on Privacy Impact Assessment* MUST appear in the Document Register with their primary URLs and verification dates.
7. Before writing the file, read `.arckit/references/quality-checklist.md` and verify all **Common Checks** plus the **PIA** per-type checks pass. Fix any failures before proceeding.
8. Write the artefact via the Write tool to `projects/<project-id>/<filename>`.
9. Show only a summary to the user (one paragraph plus the headline privacy risks, OPC notification decision, and any open lawful-authority items).

## Authoritative anchor

Privacy Act (R.S.C., 1985, c. P-21); the TBS *Policy on Privacy Protection*; and the TBS *Standard on Privacy Impact Assessment*, Appendix C of the *Directive on Privacy Practices*. Both TBS instruments took effect on 9 October 2024, when the *Directive on Privacy Practices* replaced the *Directive on Privacy Impact Assessment*, rescinded that day. Authority: Office of the Privacy Commissioner of Canada (OPC) for consultation and review; Treasury Board Secretariat for the policy and the standard. Primary URLs: <https://laws-lois.justice.gc.ca/eng/acts/P-21/> (Privacy Act), <https://www.tbs-sct.canada.ca/pol/doc-eng.aspx?id=12510> (Policy on Privacy Protection), <https://www.tbs-sct.canada.ca/pol/doc-eng.aspx?id=18309> (Directive on Privacy Practices, Appendix C).

## Important notes

- **Tell TBS and the OPC early, and send them the PIA before launch** — there is no fixed notice period. The *Policy on Privacy Protection* (4.2.2) requires notification of planned initiatives at a sufficiently early stage for TBS and the OPC to review and discuss the issues, and the *Standard on Privacy Impact Assessment* requires the PIA to be completed before the programme starts (C.2.2.9), sent to both (C.2.2.12), and their recommendations to be considered and answered (C.2.2.13). Build that review into the delivery plan; do not treat it as a sign-off formality.
- **Personal Information Banks (PIBs)** are required by §10 of the Privacy Act, registered with TBS and published in InfoSource (the §11 index). Create or update the PIB entry as part of this PIA; an unregistered PIB exposes the institution under §10 and undermines the §12 right of access.
- **PIA is not a one-shot artefact** — re-trigger on substantial modifications: new data elements, new purposes, new disclosure recipients, change of contractor or processor, change of jurisdiction (including cloud region), or any change that materially shifts the privacy risk profile.
- **Distinction from PIPEDA and provincial laws** — the federal Privacy Act applies to the federal public sector only. Do not conflate it with PIPEDA (federal private-sector), Loi 25 (Quebec), FIPPA (Ontario), BC PIPA, or other provincial regimes. If the programme involves provincial or private-sector partners, those regimes layer on top and require their own assessments.

## Suggested Next Steps

After completing this command, consider running:

- `$arckit-risk` -- PIA findings feed the privacy and regulatory entries in the risk register.
- `$arckit-ca-atip` -- Personal-information disclosure register continues into the Access to Information / Privacy Act reconciliation.
- `$arckit-ca-aia` -- Required when automated decision-making touches personal information; the AIA inherits the PIA personal-information inventory.
