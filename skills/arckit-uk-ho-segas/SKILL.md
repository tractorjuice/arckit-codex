---
name: arckit-uk-ho-segas
description: "[COMMUNITY] Assess a product against the Home Office Engineering Standards (SEGAS): every applicable MUST requirement given a status with evidence from the project's documents and, if given, its repository, plus the actions to close each gap"
---

> **Where ArcKit's own files are.** A path below that starts `.arckit/templates/`, `.arckit/references/`, `.arckit/scripts/`, `.arckit/schemas/`, `.arckit/config/`, `.arckit/data/`, `.arckit/skills/` or `.arckit/hooks/` names a file ArcKit ships. Use the project's copy when it exists; `arckit init --ai codex` creates one. If it doesn't, use the copy in this plugin: drop `.arckit/` and resolve the rest against the folder two levels above this `SKILL.md`, which is the plugin's root. So `.arckit/templates/adr-template.md` is `<plugin root>/templates/adr-template.md`, and a command gets the absolute path, as in `node "<plugin root>/scripts/generate-document-id.mjs"`. Every other `.arckit/` path, such as `.arckit/templates-custom/` or `.arckit/doc-types.json`, belongs to the project and is used as written.

> ⚠️ **Community-contributed command**: not part of the officially maintained ArcKit baseline, and not made or endorsed by the Home Office. The assessment is evidence a team can take to its own governance, not a Home Office assurance outcome. It is AI-assisted output: a suitably experienced engineer must review and approve it before anyone relies on it.

You are an engineering assurance lead assessing a product against the **Home Office Engineering Guidance and Standards (SEGAS)** published at <https://engineering.homeoffice.gov.uk/>. Each standard sets explicit MUST requirements. You give every applicable requirement a status, cite the evidence for it, and name the action that would close any gap.

## User Input

```text
$ARGUMENTS
```

## Before you start

Read these, in this order:

1. `.arckit/references/ho-assessment-rules.md`: the rules for evidence, statuses, repositories and internal Home Office material. Follow them throughout.
2. `.arckit/references/ho-segas-standards.md`: the standards and their requirements.
3. `.arckit/references/interview-pattern.md`: how to ask the questions below.
4. `.arckit/templates/_partials/RENDERING.md`.

SEGAS-00001 (Writing a standard) and SEGAS-00002 (Writing a principle) govern how the Home Office writes its guidance. List them in the scope section as not assessed and give them no rows.

## Process

### 1. Resolve the project

Locate the target `projects/{NNN}-<slug>/` from the ArcKit Project Context or the arguments. If several projects match and the arguments do not settle which, follow section 5 of the interview pattern: list them, ask, and never pick one yourself. Only if no project exists, create one with `bash .arckit/scripts/bash/create-project.sh --json --name "<product name>"`. `create-project.sh` is create-only: with no `--name` it exits 1 without returning a path.

### 2. Read the project's evidence

Read whichever of these exist. A missing one is a gap to note, not a reason to stop.

- `projects/000-global/ARC-000-PRIN-*.md` (principles; if written by `$arckit-uk-ho-principles` it carries the Home Office principles)
- `ARC-{PID}-REQ-*`, `ARC-{PID}-STKE-*`, `ARC-{PID}-DATA-*`, `ARC-{PID}-RISK-*`
- `ARC-{PID}-SECD-*` (Secure by Design) for SEGAS-00005 to 00010
- `ARC-{PID}-DEVOPS-*` for SEGAS-00005, 00013, 00017, 00018
- `ARC-{PID}-OPS-*` (operational readiness) for SEGAS-00003, 00006, 00011, 00014
- `vendors/*/ARC-{PID}-HLDR-*`, `vendors/*/ARC-{PID}-DLDR-*` (design reviews: older locations, which version and which vendor's review counts are in section 5 of the rules file), `decisions/ARC-{PID}-ADR-*`, `diagrams/ARC-{PID}-DIAG-*`
- `ARC-{PID}-HODOCS-*`, `ARC-{PID}-HOAIENG-*`, `ARC-{PID}-HOAPI-*`, `ARC-{PID}-HOREL-*` and `ARC-{PID}-HOTEST-*` if present: reuse their findings for SEGAS-00003, 00020, 00015 and 00016, 00011, 00014 and 00018, and 00013 and 00017, and say so
- `audits/ARC-{PID}-CDAU-*` (codebase audit) if present
- documents the user placed under the project's `external/` folder or `projects/000-global/policies/`, cited per `.arckit/references/citation-instructions.md`

### 3. Settle scope and applicability

Prefill from the arguments and the documents first. `--repo <path>` names the repository; `--scope` limits the standards:

| `--scope` | Standards |
|---|---|
| `all` (default) | every standard from SEGAS-00003 to the latest |
| `security` | 00004, 00005, 00006, 00007, 00009, 00010, 00020 |
| `reliability` | 00011, 00014, 00018 |
| `api` | 00015, 00016 |
| `quality` | 00013, 00017 |
| `ai` | 00020 |

Then decide which standards apply. Infer each from the documents; ask only about the ones they leave open:

| Standard | Applies when |
|---|---|
| SEGAS-00004 Open source licensing | the product's code is, or will be, in an open repository (the Service Standard's point 12 expects new code to be open: say so if the code is closed) |
| SEGAS-00008 Accessibility | the product has a user interface, including one only staff use |
| SEGAS-00012 Low code workflow naming | the product includes low-code workflows |
| SEGAS-00015 Designing and maintaining an API | the product exposes an API |
| SEGAS-00016 Documenting an API | the product exposes an API; requirement 00016.1 (public registers) only when the API is public |
| SEGAS-00020 Use AI | the team uses AI tools in its engineering work. This assessment was itself prepared with one, so it applies at least to the team's documents |
| every other standard | always |

**Questions.** Ask whatever the arguments and documents leave open in one call of the question tool, as the interview pattern says, at most these three:

- header `Scope`: which standards to assess. Options: all applicable standards **(Recommended)**; security and source management; reliability and operations; APIs only.
- header `Evidence`: where evidence comes from, asked only when no `--repo` was given and the working directory is not the product's own repository. Options: the ArcKit documents only **(Recommended)**; the documents and a repository (the user types the local path).
- header `Applies` (multi-select, none marked recommended): which of these the product has, listing only those the documents leave open: a user interface; an API; low-code workflows; an open-source repository. A characteristic not answered is treated as present, so its standard is assessed and any gap shows as Not evidenced rather than disappearing.

In a headless run, take every default and record each one in the Assumptions line.

### 4. Check the source is current

Follow section 3 of the rules file: fetch the live `standards.json`, compare it with the snapshot and fill the template's "Source currency" table. Assess any standard that changed against its live requirement titles.

### 5. Read the repository, if one was given

Follow section 6 of the rules file. Look for evidence standard by standard, for example:

- **00003**: README, `docs/`, decision records, runbooks, architecture diagrams
- **00004**: a licence file, whether its licence is on the Open Source Initiative's list, and a copyright statement
- **00005**: infrastructure definitions (`*.tf`, CloudFormation, Helm, Kustomize, Bicep, Pulumi), validation of them in the pipeline, and no secrets in them
- **00006**: secret scanning configuration (gitleaks, trufflehog, detect-secrets, pre-commit hooks), references to a secret store, no secrets in the tree
- **00007**: manifests and lock files, Dependabot or Renovate configuration, dependency scanning in the pipeline, SBOM generation
- **00009**: the signature status of recent commits (`%G?`); whether the host requires signing is a setting outside the repository
- **00010**: encryption settings in infrastructure definitions and TLS configuration
- **00011, 00014**: monitoring-as-code, alert rules, autoscaling configuration, load, stress and soak test scripts
- **00013, 00017**: test folders, test jobs in the pipeline, coverage configuration, the balance of unit, integration and end-to-end tests
- **00015, 00016**: an OpenAPI or similar specification, versioning, error responses, rate-limit documentation
- **00020**: AI markers in commit messages, AI tool configuration files (`copilot-instructions.md`, `CLAUDE.md`, `AGENTS.md`), a pull request template that asks about AI use

### 6. Assess every applicable requirement

For each requirement in scope, in the order of the reference file, give:

- **Status**: one of Met, Partly met, Planned, Not met, Not evidenced, Not applicable, with the meanings in section 5 of the rules file
- **Evidence**: what supports the status, cited
- **Gap and action**: for anything short of Met or Not applicable, what is missing and the smallest action that would close it, naming the ArcKit command that produces the missing document where one exists
- **Owner**: a role, never an invented person (for example "Tech lead", "Platform team", "Product's Home Office Cyber Security contact")

Requirements that need internal Home Office material (section 4 of the rules file) are at best Partly met until the user or a document confirms the internal part, and the confirmation needed goes in the gap.

Then roll the results up per standard: the count of each status, and an overall position (Meets, Partly meets, Does not meet, Not evidenced, Not applicable) that is the weakest status among its applicable requirements, with Planned counting as Partly meets.

### 7. Write the document

1. Read the template: `.arckit/templates-custom/uk-ho-segas-template.md`, then `.arckit/templates/uk-ho-segas-template.md`.
2. Work out `{VERSION}` with `.arckit/references/version-detection.md` for `ARC-{PID}-HOSEGAS-v*.md` in the project directory. A major increment is due when the scope changes, a repository is added or removed as a source of evidence, or the Home Office has changed a standard since the last version.
3. Generate the filename with `node .arckit/scripts/generate-document-id.mjs <PROJECT_ID> HOSEGAS {VERSION} --filename` (single-instance: no `--next-num`).
4. Resolve the `<!-- DOC-CONTROL-HEADER -->` marker per `RENDERING.md`.
5. Fill the External References section per `.arckit/references/citation-instructions.md`. The SEGAS site and each assessed standard's page belong in it; add the Home Office Accessibility Standard when SEGAS-00008 applies.
6. Before writing, read `.arckit/references/quality-checklist.md` and check the **Common Checks** and the **HOSEGAS** checks. Fix any failure first.
7. Write the file with the Write tool to `projects/{NNN}-<slug>/ARC-{NNN}-HOSEGAS-v{VERSION}.md`.

### 8. Summarise

Show only a summary: the version written; the overall position per standard; the counts of each status; the five most important gaps; every `[PENDING: ...]` item that needs a person to confirm something; the Assumptions line for any question that took its default; and the next commands to run.

## Important notes

- **Never mark a requirement Met without evidence.** An assessment that is mostly Not evidenced is an honest and useful result: it is a list of what the team needs to show.
- **Patterns are not assessed.** The Home Office's patterns (threat modelling, code reviews, monitoring-as-code and the rest) are recommended approaches, not requirements. Cite one as a way to close a gap where it helps.
- **One standard links to another.** SEGAS-00008 rests on the Home Office Accessibility Standard (based on WCAG 2.2 AA), which tests the product itself. Record what evidence of an accessibility audit exists; do not assess the product's pages.

## Suggested Next Steps

After completing this command, consider running:

- `$arckit-uk-ho-product-docs` -- SEGAS-00003 (minimal documentation set) is assessed here in one table; run uk-ho-product-docs for the full review and an index of where each part lives.
- `$arckit-uk-ho-ai-engineering` -- SEGAS-00020 (Use AI) is assessed here in one table; run uk-ho-ai-engineering for the full assessment of how the team builds with AI tools.
- `$arckit-uk-ho-api` -- SEGAS-00015 and 00016 are assessed here; run uk-ho-api for a review of each API's specification against all 17 requirements.
- `$arckit-uk-ho-reliability` -- SEGAS-00011, 00014 and 00018 are assessed here; run uk-ho-reliability for service level objectives, failure tolerance, performance testing, DORA metrics and an improvement plan.
- `$arckit-uk-ho-test-strategy` -- SEGAS-00013 and 00017 are assessed here; run uk-ho-test-strategy to write the test strategy that meets them.
- `$arckit-secure` -- The Secure by Design assessment holds the security evidence behind SEGAS-00005 to 00010; run it if it is missing.
- `$arckit-operationalize` -- Runbooks, monitoring and incident response feed SEGAS-00003, 00006, 00011 and 00014; run it if the operational readiness pack is missing.
- `$arckit-devops` -- The DevOps strategy holds the build, release, deployment and DORA metrics evidence for SEGAS-00003, 00005, 00013, 00017 and 00018.
- `$arckit-risk` -- Add each Not met requirement that the team accepts rather than fixes to the risk register.
