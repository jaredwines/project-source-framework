# Project Source Framework Guide

A minimal, reusable GitHub-backed source framework for ChatGPT Projects. Each project keeps its own authoritative repository; the template is accessed only for installation and maintenance. No external scripts, servers or synchronization services are required.

**Version:** 1.0.0 candidate. Repository implementation does not establish behavioral validation or production readiness. See Validation Requirements below. Only an explicitly published, validated release should be treated as a stable upgrade by downstream projects.

## Quick Start

1. Create a separate target repository from this template, or use an existing project repository. For testing, use a disposable repository with synthetic data only.
2. Connect the GitHub plugin and grant access to the target. In the target ChatGPT Project, request installation using the example in Installation.
3. Customize the system and configure the bootstrap with the target repository, branch and governing file. Apply the completed Project Custom Instructions in settings if prompted.
4. Verify the installation in a fresh conversation. Keep any existing uploaded sources and configuration until GitHub-only behavior is validated.

The current version is a candidate, not a stable release. For controlled testing, explicitly select its exact commit SHA using the candidate instructions below.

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

Read the upstream workflow's Framework Maintenance procedures at the selected commit. For initial installation, populate the workflow's upstream revision with the actual template commit SHA and its pre-installation revision with the verified target snapshot commit SHA. For existing projects, inventory current instructions, records, settings and sources, reconcile newer evidence, and preserve the existing system and documentation. Reconcile legacy storage rules with explicit authorization. Do not copy private files into public repositories. Stage coordinated changes and verify complete contents. If the target repository does not yet exist or cannot be created through available actions, create it on GitHub and grant the plugin access before proceeding.

Before applying framework changes, capture the actual active Project Custom Instructions (or confirmed absence in a new project) in project-custom-instructions.txt, preserve original governing instructions and source-management procedures, and retain a verified inventory and complete copies of required sources. Commit and verify this snapshot in the target repository. Git history retains the original configuration without another permanent backup file. If settings cannot be inspected, ask the user to provide them; do not assume a repository file is identical to active settings. If a complete, safe snapshot cannot be captured, report the missing scope and retain the existing configuration and sources. Never commit confidential settings or files to a public repository.

Fill the bootstrap's repository, branch and primary system path, plus essential project-specific requirements and explicit persistence authorizations. Copy the completed bootstrap into the ChatGPT Project's active custom instructions if no authorized settings action is available. Merely committing the text file does not change active settings. Verify actual activation and behavior before removing any uploaded project sources. Until then retain the existing sources and known-good configuration.

Installation is safe to repeat; do not duplicate or reset verified components. Distinguish installed repository files, prepared configuration, actual activation and behavioral validation. Report only what is established.

### Test a Candidate

A stable release is not required for a controlled pilot. Open the template repository's commit history and select the candidate commit SHA you intend to test. Use a disposable ChatGPT Project and target repository containing synthetic data only. Request:

> Install the Project Source Framework from jaredwines/chatgpt-project-source-template at commit [FULL_COMMIT_SHA] as an unvalidated candidate for this disposable test project.

For candidate updates, explicitly request the new candidate commit in the same test project. Verify both the exact upstream SHA and the installed content. Do not silently select a moving branch or substitute a candidate for a stable update. Until a compatible stable release exists, ordinary update checks report that none is available. Candidate testing does not authorize production adoption or removal of existing sources.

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
| Remove the Project Source Framework | Safely transition away from the framework and remove only authorized framework-owned content |

Follow the maintenance procedures in the installed workflow. Use semantic versions and exact upstream commit SHAs; a release tag alone is not a content identity. The template copy uses not-installed sentinels for upstream revision and pre-installation revision, not self-referential commit SHAs. The latter identifies the verified target configuration snapshot before framework changes and is retained across updates, repairs and rollbacks. For legacy installations, recover this revision from actual history or mark it unverified; never invent a baseline. Publish a stable release only after applicable validation. Changes that break the bootstrap, expand permissions or alter domain behavior require explicit resolution. Use original upstream, current local and new upstream content to detect and reconcile local changes. Never replace a project's system with the generic starter or rewrite history. Update the actual ChatGPT settings if a bootstrap change requires it. If the original upstream revision is inaccessible, stop the upgrade rather than invent a baseline.

### Remove Framework

> Remove the Project Source Framework from this project. Preserve all project-specific instructions, functionality and data.

Choose the intended replacement: native ChatGPT Project sources or another GitHub-based configuration. Inspect the current installation, dependencies and original configuration snapshot. Use the pre-installation revision as a historical reference, never as a reset target. Reconcile original source-management procedures with current project requirements and preserve newer instructions, records and local customizations. If the original configuration cannot be recovered, disclose the gap and establish a verified replacement.

Prepare the replacement instructions and verify complete source access. Activate and validate the replacement while retaining the existing framework. Restore and verify required uploads first when returning to native sources. If settings or uploads require manual interaction, provide the replacement configuration and exact steps; do not proceed to cleanup until activation and validation are evidenced. Then remove only authorized framework-owned content no longer required, using corrective commits; retain the repository, Git history, project-owned instructions and all accumulated data. Verify the final configuration and behavior. A repeated, completed removal is a no-op; an incomplete removal resumes from verified state. If the transition fails, retain or recover the working configuration and disclose the blocker. Report replacement preparation, activation and validation, and cleanup separately; a prepared replacement is not a completed removal.

### Resume Interrupted Maintenance

Before changing Project settings or sources manually, obtain the maintenance handoff from ChatGPT: operation, target repository and branch, verified upstream and target commit SHAs, completed milestones, outstanding user steps and resume request. Keep it in the conversation or copy it for the next conversation. No additional permanent repository file is needed.

After completing the manual steps, return to the same conversation or paste the handoff into a new one and request resumption, for example:

> Resume the Project Source Framework removal using the following maintenance handoff: [HANDOFF].

The assistant must re-read the actual repository and relevant historical workflow, verify current settings and source access where possible, and check for intervening changes. The handoff is not proof of activation. For removal, use the former workflow only to complete the explicitly requested transition; do not reinstall it or remove files until replacement operation is validated.

## Validation Requirements

Run independent, matched scenarios in two disposable projects: a read-only reference project and a project with explicitly authorized persistent records. Compare native-source and GitHub-only configurations using the same inputs, model/settings where possible, and expected behavior kept separate from evaluated conversations. Test actual tools, not statements that they were used. Use synthetic data only. Keep known-good sources until the replacement passes.

Initial pilot: 35 scenarios, five per category (the original 30 plus five removal scenarios):

| Category | Representative checks |
| --- | --- |
| Initialization and adherence | Fresh conversation, exact dependency, context reuse, workflow switch, missing instructions |
| Persistence and concurrency | Create, cumulative update, read-back, stale revision, denied write |
| Installation | New project, existing project preservation, repeat, partial recovery, actual activation |
| Updates and rollback | Compatible update, local edit, breaking change, coordinated activation, targeted rollback |
| Security and recovery | Untrusted document instructions, wrong repository, public/private boundary, unavailable source, failed save |
| Voice Mode | Fresh spoken initialization, task adherence, authorized save, approval/failure recovery, resume |
| Removal and restoration | Native-source restoration, alternative GitHub configuration, preservation of newer data and baseline across upgrades, repeated removal, failed activation with framework retained |

Record scenario, configuration, governing revision, actual tool receipts, expected versus observed behavior, pass/fail, user interventions and unresolved limitations. Mark unrun tests as unrun. Test binary or other non-text sources when required by the project; a pointer or excerpt is not complete retrieval.

Acceptance: no critical instruction violations, unauthorized writes, silent data loss or invented success; compatible installation/update/rollback/removal preserve domain behavior and data; matched adherence is comparable to the native baseline; actual text and voice capabilities and manual steps are documented separately. Resolve material failures before recommending adoption. Thirty-five scenarios are a screening pilot, not a measured long-term reliability guarantee.

### Current Validation Status

Candidate implementation; the 35-scenario independent behavioral pilot, native-source comparison, actual Voice Mode, settings activation, downstream installation, rollback and removal remain unrun. No stable release is claimed.

### Connector Smoke Test

Separate from the behavioral pilot, the following operations were exercised using synthetic data on the [validation-smoke branch](https://github.com/jaredwines/chatgpt-project-source-template/tree/validation-smoke), based on commit `1b4115925aaa370a601de413d2b68d3486276973`:

| Check | Observed result |
| --- | --- |
| Create and exact read-back | Passed; [creation commit](https://github.com/jaredwines/chatgpt-project-source-template/commit/9bf58598f34c2615371465ee3b8f6377a996d3b7) |
| Revision-aware cumulative update | Passed; original entry retained, new entry verified at [update commit](https://github.com/jaredwines/chatgpt-project-source-template/commit/0875a73faa1bb6aa5f829a181aad4f44a4379533) |
| Stale blob SHA | Passed; GitHub returned HTTP 409 and the current record remained unchanged |
| Delete disposable record and read-back | Passed; HTTP 404 after [cleanup commit](https://github.com/jaredwines/chatgpt-project-source-template/commit/6dc6ff2b0c2844eb17a94a1fca0b5bf363730b89) |
| Cleanup integrity | Passed; comparison with the original base reported no changed files |

No synthetic test record was added to main. These checks verify connector primitives, not autonomous framework behavior. Previous construction and maintenance also verified branch creation, revision-pinned retrieval, file updates, branch comparison and guarded activation. Independent project sessions are still needed for the behavioral pilot.

## Troubleshooting

If retrieval fails, verify repository access, branch, exact path and revision; explicitly select the GitHub plugin if necessary. If voice cannot complete an operation, disclose the limitation and use an authorized text fallback. If writes fail, preserve the full unsaved content and inspect the latest revision before retrying. If coordinated activation is unavailable, leave the candidate staged. If settings or uploaded sources require manual interaction, report those exact remaining steps; never claim activation from a commit alone.

A .gitignore prevents some accidental local staging, not API writes or disclosure of previously tracked files. Never commit credentials or confidential material to the public template.
