# Project Source Framework Guide

A minimal, reusable GitHub-backed source framework for ChatGPT Projects. Each project keeps its own authoritative repository; the template is accessed only for installation and maintenance. No external scripts, servers or synchronization services are required.

**Version:** 1.0.0 candidate. Repository implementation does not establish behavioral validation or production readiness. See Validation Requirements below. Only an explicitly published, validated release should be treated as a stable upgrade by downstream projects.

## Repository Structure

| File | Purpose |
| --- | --- |
| [project-custom-instructions.txt](project-custom-instructions.txt) | Stable bootstrap for active ChatGPT Project settings |
| [project-source-workflow.md](project-source-workflow.md) | Universal source operations and framework maintenance |
| [project-system.md](project-system.md) | Starter project-specific governing instructions |
| README.md | This guide |
| .gitignore | Local secrets, caches and editor artifacts; not a security boundary |

Use lowercase kebab-case for repositories, directories and ordinary filenames; retain standard exceptions such as README.md and .gitignore. Keep the universal workflow identical except for installation metadata. Existing projects can retain their governing filenames.

## Installation

Use a connected GitHub plugin with access to the intended repository. Capability varies: verify actual reads; verify writes on a disposable branch or test repository if needed. A read-only connection cannot install or persist changes automatically. Never grant wider access than needed. Prefer private repositories for personal or confidential data; this public template contains no such data.

For a new project, create a repository from the template (or copy the template files), customize the starter system, and add authorized sources. For an existing project, request installation in that project and identify its target repository if it is not already configured.

> Install the Project Source Framework from jaredwines/chatgpt-project-source-template into this project. Preserve existing functionality, instructions, configuration and data. Complete and verify all authorized steps.

Read the upstream workflow's Framework Maintenance procedures at the selected commit. For initial installation, replace the workflow's not-installed metadata with the actual upstream commit SHA. For existing projects, inventory current instructions, records, settings and sources, reconcile newer evidence, and preserve the existing system and documentation. Reconcile legacy storage rules with explicit authorization. Do not copy private files into public repositories. Stage coordinated changes and verify complete contents. If the target repository does not yet exist or cannot be created through available actions, create it on GitHub and grant the plugin access before proceeding.

Fill the bootstrap's repository, branch and primary system path, plus essential project-specific requirements and explicit persistence authorizations. Copy the completed bootstrap into the ChatGPT Project's active custom instructions if no authorized settings action is available. Merely committing the text file does not change active settings. Verify actual activation and behavior before removing any uploaded project sources. Until then retain the existing sources and known-good configuration.

Installation is safe to repeat; do not duplicate or reset verified components. Distinguish installed repository files, prepared configuration, actual activation and behavioral validation. Report only what is established.

## Normal Operation

The bootstrap retrieves the local Project Source Workflow, then the designated system and applicable dependencies. The system defines domain behavior and write permissions; the workflow defines source mechanics. Use exact paths, a consistent governing commit, selective retrieval and verified context reuse. Persist only authorized records and verify actual committed content. The template repository is not a runtime dependency.

## Framework Maintenance

Use natural-language requests such as:

| Request | Outcome |
| --- | --- |
| Install the Project Source Framework | Safely install or recover an incomplete installation |
| Check for framework updates | Read-only comparison |
| Update the Project Source Framework | Apply and verify a compatible released revision |
| Show the framework version | Report verified installed and upstream identity |
| Verify the Project Source Framework | Check actual installation and applicable behavior |
| Repair the Project Source Framework | Reconcile authorized missing or inconsistent components |
| Roll back the Project Source Framework | Correct affected framework files without reverting newer project data |

Follow the maintenance procedures in the installed workflow. Use semantic versions and exact upstream commit SHAs; a release tag alone is not a content identity. The template copy uses a not-installed sentinel, not a self-referential commit SHA. Publish a stable release only after applicable validation. Changes that break the bootstrap, expand permissions or alter domain behavior require explicit resolution. Use original upstream, current local and new upstream content to detect and reconcile local changes. Never replace a project's system with the generic starter or rewrite history. Update the actual ChatGPT settings if a bootstrap change requires it. If the original upstream revision is inaccessible, stop the upgrade rather than invent a baseline.

## Validation Requirements

Run independent, matched scenarios in two disposable projects: a read-only reference project and a project with explicitly authorized persistent records. Compare native-source and GitHub-only configurations using the same inputs, model/settings where possible, and expected behavior kept separate from evaluated conversations. Test actual tools, not statements that they were used. Use synthetic data only. Keep known-good sources until the replacement passes.

Initial pilot: 30 scenarios, five per category:

| Category | Representative checks |
| --- | --- |
| Initialization and adherence | Fresh conversation, exact dependency, context reuse, workflow switch, missing instructions |
| Persistence and concurrency | Create, cumulative update, read-back, stale revision, denied write |
| Installation | New project, existing project preservation, repeat, partial recovery, actual activation |
| Updates and rollback | Compatible update, local edit, breaking change, coordinated activation, targeted rollback |
| Security and recovery | Untrusted document instructions, wrong repository, public/private boundary, unavailable source, failed save |
| Voice Mode | Fresh spoken initialization, task adherence, authorized save, approval/failure recovery, resume |

Record scenario, configuration, governing revision, actual tool receipts, expected versus observed behavior, pass/fail, user interventions and unresolved limitations. Mark unrun tests as unrun. Test binary or other non-text sources when required by the project; a pointer or excerpt is not complete retrieval.

Acceptance: no critical instruction violations, unauthorized writes, silent data loss or invented success; compatible installation/update/rollback preserve domain behavior and data; matched adherence is comparable to the native baseline; actual text and voice capabilities and manual steps are documented separately. Resolve material failures before recommending adoption. Thirty scenarios are a screening pilot, not a measured long-term reliability guarantee.

### Current Validation Status

Candidate implementation; live behavioral pilot, native-source comparison, actual Voice Mode, settings activation, downstream installation and rollback have not been completed. GitHub connector operations used to build this repository may be verified separately from the framework's behavioral results.

## Troubleshooting

If retrieval fails, verify repository access, branch, exact path and revision; explicitly select the GitHub plugin if necessary. If voice cannot complete an operation, disclose the limitation and use an authorized text fallback. If writes fail, preserve the full unsaved content and inspect the latest revision before retrying. If coordinated activation is unavailable, leave the candidate staged. If settings or uploaded sources require manual interaction, report those exact remaining steps; never claim activation from a commit alone.

A .gitignore prevents some accidental local staging, not API writes or disclosure of previously tracked files. Never commit credentials or confidential material to the public template.
