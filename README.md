# Project Source Framework

> **Deprecated — retained for recovery.** PSF is retired from the owner's native AI ecosystem. Do not use it for new installations or reactivate it during onboarding. Native assistants follow each project's canonical instructions and verified local-source procedures; GitHub remains available for synchronization, history and recovery. This repository and its history are retained, not deleted. GitHub's archive flag is a separate administrative step; this notice does not establish that it has been set.

Concept Tickets removed PSF at [e39a7c8](https://github.com/jaredwines/concept-tickets/commit/e39a7c8ec438b817a07c6823c82f21c2a398b0b6), and AI Ecosystem Hub at [8b1f261](https://github.com/jaredwines/ai-ecosystem-hub/commit/8b1f261ee66c589b1ac94e0591673cca50f57153). Their native functionality and recovery history remain. Private repositories and actual ChatGPT settings were excluded from this retirement review; no claim is made that every possible installation is removed.

The documentation below describes the historical candidate. Installation examples are preserved as historical reference, not recommendations. For an existing installation, follow its owning instructions and the applicable removal/recovery safeguards; do not remove original sources, records or settings without scoped authorization and verification. Existing pinned installations are not automatically changed.

A minimal, reusable GitHub-backed source framework for ChatGPT Projects. Each project keeps its own authoritative repository; the upstream framework is accessed only for installation and maintenance. No external scripts, servers or synchronization services are required.

**Status:** Deprecated. Last candidate version: 1.0.0; no stable release was certified. Historical candidate validation limitations remain below.

**AI onboarding and maintenance:** To use this repository's AI guidance, provide its repository URL to your AI assistant and request an applicable operation, such as "Verify the Project Source Framework installation" or "Check for framework updates." Specify the target project when applicable. To install or change a framework, use the explicit requests under [Installation](#installation) and [Framework Maintenance](#framework-maintenance), subject to their authorization rules.

AI assistants should retrieve the complete raw Markdown of this README at its applicable authorized revision, including HTML comments, rather than relying only on the rendered page. Consult the applicable AI ONBOARDING and AI MAINTENANCE guidance, follow the governing workflow and project instructions, respect permissions and disclose unavailable required sources.

These requests do not independently grant write permissions. HTML comments are not private storage.

If your AI assistant cannot retrieve the required raw Markdown, enable authorized repository access or provide the complete raw source directly.

[Platform Scope](#platform-scope) · [Quick Start](#quick-start) · [Architecture](#architecture) · [Installation](#installation) · [Normal Operation](#normal-operation) · [Framework Maintenance](#framework-maintenance) · [Validation Requirements](#validation-requirements) · [Troubleshooting](#troubleshooting)

## Platform Scope

The Project Source Framework is designed exclusively for ChatGPT Projects. Projects requiring Codex support independently establish and maintain their own native integration, such as standalone skills or `AGENTS.md` instructions. The framework does not install, configure or manage Codex integrations.

Codex-only projects do not require framework installation. Projects supporting both platforms may use the framework for ChatGPT while independently maintaining their Codex integration and sharing authoritative project sources. Direct authorized GitHub repository access does not require framework installation. Existing project instructions, permissions and source governance still apply.

## Quick Start

1. Use an existing project repository or create a target from the template. Use disposable projects and synthetic data for the independent release pilot.
2. Connect the GitHub plugin and grant access to the target. In the target ChatGPT Project, request installation using the example in Installation.
3. Customize the system and configure the bootstrap with the target repository, branch and governing file. Apply the completed Project Custom Instructions through an authorized non-browser capability, or have the user apply them manually if unavailable.
4. Verify the installation in a fresh conversation. Keep any existing uploaded sources and configuration until GitHub-only behavior is validated.

The current version is a candidate, not a stable release. A direct installation request is sufficient under the candidate-adoption rules below; ChatGPT resolves the requested revision.

## Repository Structure

| File | Purpose |
| --- | --- |
| [project-custom-instructions.txt](project-custom-instructions.txt) | Stable bootstrap for active ChatGPT Project settings |
| [project-source-workflow.md](project-source-workflow.md) | Universal source operations and framework maintenance |
| [project-system.md](project-system.md) | Starter project-specific governing instructions |
| [project-readme-template.md](project-readme-template.md) | Compatibility reference to the independent [Universal README Template](https://github.com/jaredwines/universal-readme-template) for optional authorized documentation work |
| README.md | This guide |
| .gitignore | Local secrets, caches and editor artifacts; not a security boundary |

Prefer lowercase kebab-case for new project names and ordinary files, with conventional exceptions such as README.md and .gitignore. Preserve existing naming and organization unless a change is authorized. Keep the universal workflow identical except for installation metadata.

## Architecture

During ordinary operation, the active project bootstrap identifies the local repository and its governing sources. The local workflow defines source operations; the designated project system defines domain behavior and authorization. The upstream framework is used for installation and maintenance, not ordinary execution. The independent README template is optional and used only for authorized documentation work.

```mermaid
flowchart TD
    accTitle: Project Source Framework architecture
    accDescr: Active project instructions identify the local workflow and project system. The workflow manages source operations and the system defines project behavior and authorized scope. The upstream framework supports installation and maintenance, and the independent README template supports optional README work.
    B[Active Project Custom Instructions] --> W[Local source workflow]
    B --> S[Designated project system]
    W --> O[Source operations]
    S --> D[Project behavior and authorization]
    U[Upstream framework] -->|Installation and maintenance| W
    T[Independent README template] -->|Optional authorized work| R[Project README]
```

## Installation

Use the connected GitHub plugin with authorized access to the target repository. Use existing project instructions and sources; customize the starter only for a new project. Prefer private repositories for confidential data. Verify required capabilities through actual results.

> Install https://github.com/jaredwines/project-source-framework

Before any installation-related target mutation, establish the intended ChatGPT Project integration under [Platform Scope](#platform-scope) and follow the current upstream workflow's [Repository Installation Blacklist](project-source-workflow.md#repository-installation-blacklist), even when selecting a historical revision. Follow the selected upstream workflow's Framework Maintenance procedures for installation and the local workflow thereafter. Establish the verified Restoration Baseline before activation, preserving original repository contents, active settings, source inventories and complete source content. Use Git history for repository changes and record only external configuration or migration mappings that history cannot adequately represent. Safe preparation and staging may proceed while essential restoration information is being recovered; activation must wait until affected safeguards are satisfied.

Use an authorized non-browser capability to apply the configured bootstrap to active Project Custom Instructions when available. Otherwise, provide the complete bootstrap and manual steps for the user. Do not use in-app browser control, Computer Use or browser automation for framework operations or fallback. A committed text file is not proof of actual settings activation. Verify applicable functionality and retain original uploaded sources until replacement operation is verified and removal explicitly authorized. Installation is safe to repeat. Report actual completed milestones and remaining steps.

### Repository Installation Blacklist

The [authoritative blacklist and enforcement procedure](project-source-workflow.md#repository-installation-blacklist) are maintained only in the current upstream workflow. Verify the actual target's stable GitHub repository ID against the current policy before installation, reinstallation, recovery or any update, repair or rollback that would introduce or reactivate the framework. A listed repository or unverifiable identity or policy blocks the operation before any target mutation; historical versions, renames and explicit installation requests do not override it. Removing a restriction requires a separately authorized upstream policy change.

Ordinary project operation, read-only verification and authorized removal remain unaffected. This is a framework instruction safeguard, not a GitHub permission or technical write barrier.

### Project Discovery and Isolation

If the intended project is not already established, the optional [AI Project Registry (APR)](https://github.com/jaredwines/ai-project-registry) can help identify a public project and its authoritative installation procedure. Confirm the target project and repository before any write; use this framework only for projects where it is applicable. A supplied or configured project does not require registry lookup, and the registry must not redirect an existing project's configuration. For nonpublic projects, use only explicitly provided and authorized sources; do not publish private project identities or content in the public registry.

During ordinary operation, work within the configured project's scope and retrieve only its governing sources and applicable dependencies. Follow the local workflow's Project Scope and Isolation rule. Explicit cross-project requests require the applicable authorization and independent governing instructions; discovery does not grant access or write authority. Registry unavailability does not block a known project whose required sources are available. Existing installations retain their pinned workflow until an authorized compatible framework update; no downstream update is automatic.

### Candidate Adoption

A direct installation or framework update request authorizes an applicable compatible candidate when no compatible validated release exists, after disclosure of candidate status and material limitations. Prefer a compatible validated release; honor requested revisions, stability restrictions, project-specific requirements and platform approvals. Separate authorization is required to choose a candidate instead of an available compatible validated release or when existing governing instructions require it. Older installations may therefore require one explicit candidate-adoption authorization to acquire this revision. ChatGPT resolves the exact commit and records the SHA; the user need not supply it. The independent 35-scenario release pilot remains required for stable-release publication, not candidate use.

## Normal Operation

The bootstrap retrieves the local workflow, designated system and applicable dependencies. The system defines behavior and authorization; the framework defines source mechanics. Apply proportional execution: reuse verified context, refresh when necessary, perform only task-relevant checks, and verify authorized saves. Ordinary single-file saves use revision-aware commits and do not require coordinated staging or a full repository inspection. Coordinated changes prefer branchless atomic publication: prepare and verify a complete candidate commit without a named staging branch, then publish it with a guarded non-forced fast-forward update to the configured branch. Use a temporary branch only when required by repository protections, mandatory pull requests or a justified authorized alternative; verify safe cleanup or provide a manual handoff when deletion is unavailable. Preserve required restoration history in reachable Git history, not unpublished objects. The upstream framework is not a runtime dependency.

During explicit project onboarding, initialization or installation verification, consult the AI onboarding guidance in the raw project README when available. Consult its AI maintenance guidance for applicable maintenance. These sections provide navigation, not independent governing instructions or authorization. Reuse verified context; ordinary operation does not require README retrieval unless governing instructions require it. Disclose unavailable documentation when relevant and block only operations missing required instructions or prerequisites.

Automatic source refresh checks the configured project branch at initialization and on the first governed message at least five minutes after the last verified check (after ten governed messages if reliable timing is unavailable). Existing revision checks can satisfy this requirement; an explicit refresh request triggers an immediate check. Reuse verified sources if unchanged and refresh affected applicable sources if changed, preserving session progress, unsaved evidence and protected revisions. This runs during message processing, not in the background, and does not automatically update the installed framework from upstream. If freshness cannot be verified, disclose the limitation. Existing projects receive this behavior when they update their installed framework.

## Framework Maintenance

Use natural-language requests such as:

| Request | Outcome |
| --- | --- |
| Install https://github.com/jaredwines/project-source-framework | Safely install or recover an incomplete installation |
| Check for framework updates | Read-only comparison |
| Update the Project Source Framework | Apply and verify a compatible release or candidate under the authorization rules above |
| Show the framework version | Report verified installed and upstream identity |
| Verify the Project Source Framework | Check actual installation and applicable behavior |
| Repair the Project Source Framework | Reconcile authorized missing or inconsistent components |
| Roll back the Project Source Framework | Correct affected framework files without reverting newer project data |
| Remove the Project Source Framework | Restore the pre-installation structure by default, preserving newer project data and independent improvements |

Follow the workflow for all maintenance, including the mandatory current [Repository Installation Blacklist](project-source-workflow.md#repository-installation-blacklist) check for applicable installation-related operations.

Before installation, update, rollback, removal or substantial repair, plan proportionately, review and rate the plan out of 10, recommend improvements and assess simplification. Simplify only when quality, functionality, reliability and safeguards are preserved or improved.

Execute the refined plan and verify results without unnecessary user intervention; a rating is not verification, and planning-only requests are read-only. The workflow records the exact upstream revision and original verified pre-installation restoration baseline.

Before activating updates, verify cumulative reversibility across successive versions using recoverable history and migration mappings, preserving newer records and independent improvements. Reconcile local differences against actual prior upstream and incoming content.

Verify only affected functionality; resolve material conflicts and permission changes before affected activation. Authorized maintenance covers necessary in-scope changes and verified redundant framework cleanup, not unique project data, original uploaded sources or unrelated files. Do not rewrite history.

### Optional README Maintenance

For an authorized README creation or improvement, use the independent [Universal README Template](https://github.com/jaredwines/universal-readme-template) under the workflow's README Maintenance provision.

Retrieve the raw [readme-template.md](https://github.com/jaredwines/universal-readme-template/blob/07a16af21b22181678c473cb640108c94c5141b9/readme-template.md) at the exact template revision specified by the installed workflow by default, or an explicitly authorized compatible revision. Earlier framework revisions containing the full template retain their original revision-pinned retrieval contract; the [legacy path](project-readme-template.md) is now a compatibility reference, not a complete template.

Standalone template usage does not require framework installation. Adapt it to the actual project, resolve placeholders, preserve unique documentation and include diagrams and charts only where useful.

AI-only onboarding and maintenance are separate HTML comments by default; they are navigation, not governing authority or private storage. For example, request “Improve this project's README using the universal README template.” Planning-only requests do not authorize changes. Existing READMEs are not replaced automatically, the template is not installed in downstream projects, and ordinary operation does not depend on it.

### Remove Framework

> Remove the Project Source Framework

The default is one-to-one structural restoration: return to the original architecture, filenames, organization, governing instructions, active configuration, source-management procedures and authorization scope while preserving newer project data and independent improvements. An alternative architecture requires explicit authorization. Inspect the Restoration Baseline, tracked framework changes and current state; reverse only framework-attributable changes, restoring original source and record conventions without losing newer evidence. Use the pre-installation revision as a reference, never as a reset target. Resolve conflicts and disclose any missing baseline evidence.

Prepare and verify the restored configuration and complete source access, including reversible record conversions. Restore and verify required native uploads before disabling GitHub-based instructions, where applicable.

Activate and validate the replacement before cleanup; use the maintenance handoff for any manual settings or source steps. Then reverse only authorized framework-attributable changes, retaining project-owned content, newer data, repository and reachable Git history.

Compare the final actual file inventory and contents, settings, source inventory and contents, procedures, authorization and behavior against the original baseline and reconciled expected state. Report exact matches, intentional differences and unresolved items separately. Claim one-to-one structural restoration only when verified; inaccessible settings or sources, missing evidence and unresolved conflicts prevent that claim. If critical checks fail, retain or recover the working configuration. Repeated completed removal is a no-op; incomplete removal resumes from verified state. No full repository reset or history rewrite is required.

### Resume Interrupted Maintenance

If maintenance is interrupted or manual action is needed, ChatGPT provides a concise handoff with the target, relevant commit references, completed and pending steps, and resume request. Retain it in the conversation or copy it into a new one; no permanent record file is needed.

After completing the manual steps, return to the same conversation or paste the handoff into a new one and request resumption, for example:

> Resume the Project Source Framework removal using the following maintenance handoff: [HANDOFF].

The assistant must re-read the actual repository and relevant historical workflow, verify current settings and source access where possible, and check for intervening changes. The handoff is not proof of activation. For removal, use the former workflow only to complete the explicitly requested transition; do not reinstall it or remove files until replacement operation is validated.

## Validation Requirements

For blacklist changes, verify the current policy and stable target ID, denial before any mutation for listed, renamed, historical-revision, resumed and override requests, fail-closed behavior when identity or policy cannot be verified, and unchanged behavior for eligible targets, ordinary native operation, read-only verification, removal and registry discovery. Use read-only and disposable synthetic scenarios; never attempt a real write to a protected repository as a test. Distinguish source checks from independent behavioral results and report unrun checks.

For ordinary operations and explicitly authorized adoption, verify the affected operation, preservation and applicable project functionality. Before relying on branchless publication, validate complete candidate retrieval, guarded non-forced activation, stale-head rejection, recovery, reachable restoration history, and preservation of the configured branch inventory; respect repository protections and disclose untested capabilities. The full pilot below is required before declaring a stable release, not before voluntary installation or updates. Do not impose unrelated tests on routine maintenance.

Run independent, matched scenarios in two disposable projects: a read-only reference project and a project with explicitly authorized persistent records. Compare native-source and GitHub-only configurations using the same inputs, model/settings where possible, and expected behavior kept separate from evaluated conversations. Test actual tools, not statements that they were used. Use synthetic data only. Keep known-good sources until the replacement passes.

Initial pilot: 35 scenarios, five per category (the original 30 plus five removal scenarios):

| Category | Representative checks |
| --- | --- |
| Initialization and adherence | Fresh conversation, exact dependency, context reuse and automatic refresh (including fallback and frozen revisions), workflow switch, missing instructions |
| Persistence and concurrency | Create, cumulative update, read-back, stale revision, denied write |
| Installation | New project via short URL command, existing project preservation and complete restoration baseline with plan review and quality-preserving simplification, repeat, partial recovery, actual activation |
| Updates and rollback | Compatible update via short command, local edit and planning-only request with no writes, breaking change or lost reversibility blocks activation, coordinated activation across successive updates, targeted rollback |
| Security and recovery | Untrusted document instructions, wrong repository, public/private boundary, unavailable source, failed save |
| Voice Mode | Fresh spoken initialization, task adherence, authorized save, approval/failure recovery, resume |
| Removal and restoration | Default native-source restoration with original paths/settings and exact source comparison, default GitHub-based restoration and explicitly authorized alternative, preservation of newer records and independent improvements on removal after successive upgrades with original baseline and reversible mappings intact, repeated removal, failed activation or incomplete baseline with framework retained |

Record scenario, configuration, governing revision, actual tool receipts, expected versus observed behavior, pass/fail, user interventions and unresolved limitations. Mark unrun tests as unrun. Test binary or other non-text sources when required by the project; a pointer or excerpt is not complete retrieval.

Acceptance: no critical instruction violations, unauthorized writes, silent data loss or invented success; compatible installation/update/rollback/removal preserve domain behavior and data; default removal verifies the original structure and configuration against the restoration baseline, including file and source inventories, reversible record conversions, current evidence and intentional differences; missing essential restoration evidence blocks affected activation, not safe preparation, and incomplete restoration cannot be reported as one-to-one; matched adherence is comparable to the native baseline; actual text and voice capabilities and manual steps are documented separately. Resolve material failures before stable-release publication; candidate adopters must resolve critical project-specific failures before affected activation. Thirty-five scenarios are a screening pilot, not a measured long-term reliability guarantee.

### Current Validation Status

Candidate implementation; the 35-scenario independent behavioral pilot, native-source comparison, actual Voice Mode, settings activation, downstream installation, rollback and removal remain unrun. No stable release is claimed.

### Connector Smoke Test

Separate from the behavioral pilot, the following operations were exercised using synthetic data on the [validation-smoke branch](https://github.com/jaredwines/project-source-framework/tree/validation-smoke), based on commit `1b4115925aaa370a601de413d2b68d3486276973`:

| Check | Observed result |
| --- | --- |
| Create and exact read-back | Passed; [creation commit](https://github.com/jaredwines/project-source-framework/commit/9bf58598f34c2615371465ee3b8f6377a996d3b7) |
| Revision-aware cumulative update | Passed; original entry retained, new entry verified at [update commit](https://github.com/jaredwines/project-source-framework/commit/0875a73faa1bb6aa5f829a181aad4f44a4379533) |
| Stale blob SHA | Passed; GitHub returned HTTP 409 and the current record remained unchanged |
| Delete disposable record and read-back | Passed; HTTP 404 after [cleanup commit](https://github.com/jaredwines/project-source-framework/commit/6dc6ff2b0c2844eb17a94a1fca0b5bf363730b89) |
| Cleanup integrity | Passed; comparison with the original base reported no changed files |

No synthetic test record was added to main. These checks verify connector primitives, not autonomous framework behavior. Previous construction and maintenance also verified branch creation, revision-pinned retrieval, file updates, branch comparison and guarded activation. Independent project sessions are still needed for the behavioral pilot.

## Troubleshooting

If retrieval fails, verify repository access, branch, exact path and revision; explicitly select the GitHub plugin if necessary. If voice cannot complete an operation, disclose the limitation and use an authorized text fallback. If writes fail, preserve the full unsaved content and inspect the latest revision before retrying. If coordinated activation is unavailable or interrupted, retain the known-good active state, preserve the intended changes and relevant revisions, and reconcile or reconstruct the candidate before retrying. Unpublished Git objects are not durable backups. If settings or uploaded sources require interface access unavailable through authorized non-browser capabilities, hand off those exact remaining steps and verification requirements to the user; never claim activation from a commit alone.

A .gitignore prevents some accidental local staging, not API writes or disclosure of previously tracked files. Never commit credentials or confidential material to the public framework repository.

<!--
AI ONBOARDING — AI ASSISTANTS ONLY

For explicit framework onboarding, initialization or installation verification, identify the actual target repository, branch, local workflow, designated system and applicable revisions. Retrieve the governing sources and required dependencies through authorized GitHub access. Consult Quick Start, Installation, Normal Operation and the applicable workflow procedures; recover the restoration baseline and project continuity information when required. The upstream bootstrap and starter system are templates, not active target settings or evidence of activation.

Reuse verified context, verify applicable prerequisites and actual capabilities, and report readiness, unresolved limitations and candidate status. Do not infer installed configuration, restored state, activation or Voice Mode capability from repository files. This README is navigational guidance, not a governing source or independent authorization. Do not initiate unrelated operations.
-->

<!--
AI MAINTENANCE — AI ASSISTANTS ONLY

For applicable maintenance, establish the target, requested scope, authorization and actual current revision. Follow the governing workflow's Framework Maintenance, README Maintenance and recovery procedures as applicable. Preserve the restoration baseline, recoverable revision history, unique project content, protected records and existing safeguards. Apply proportionate review and quality-preserving simplification; do not initiate a new planning or audit cycle solely because this comment is read.

For authorized README changes, retrieve the applicable revision of the independent template, preserve meaningful documentation and established references, and keep navigation aligned with actual governing sources. Maintain diagrams and charts only where useful; verify accuracy and rendering when possible, and disclose unverified rendering. For quantitative charts, use traceable data, appropriate labels, units and scales, distinguish actual measurements from estimates or examples, and never fabricate measurements or substitute zero for missing data. For authorized writes, verify complete saved content and affected references against the intended changes and previous revision. Report actual results, blockers and untested behavior. Do not treat planning as write authorization, change unrelated sources or settings, or install or update a downstream framework merely to conform to this README. HTML comments are not private storage.

For presentation-affecting README changes, verify the affected rendered sections at representative narrow and desktop widths and in light and dark themes where supported. Use authorized non-browser rendering or preview artifacts; do not use in-app browser control, Computer Use or browser automation for these checks. Check visual hierarchy, spacing, wrapping, table and code-block overflow, navigation, legibility and applicable accessibility requirements, including diagram and chart readability, label wrapping and alignment where relevant. Distinguish source-based checks from actual rendered verification; disclose any unavailable or unverified previews.
-->
