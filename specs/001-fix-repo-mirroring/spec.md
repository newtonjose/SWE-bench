# Feature Specification: Vendor-Neutral Repository Mirroring & Collection Guide Fix

**Feature Branch**: `[001-fix-repo-mirroring]`

**Created**: 2026-12-27

**Status**: Ready for Planning

**Input**: User description: "So I want to fix one problem that I'm having in the make repository, so I'm trying to follow the 
SWE-bench constructs task instances from issues and pull requests documentation to try select a repository and create some tasks.
But I've been having some problem with this repository. The first of all, I want to redesign where it's necessary to put 
the script files. For example, that is hosted in collect make repository. I don't know if it's necessary to do this change. 
But at first moment, let's create a new at the root scripts and fix the make repository to work as a vendor without vendor 
locking by using the GH concept and update the documentation that I'm trying to follow but that's not working. - SWE-bench/SWE-bench/edit/main/docs/assets/collection.md // swebench/collect/make_repo/make_repo.sh"

**Clarifications Applied (2026-12-27)**:
- **Q1 (Vendor-Neutral Design)**: Eliminate all hosting-provider CLI lock-in (no `gh` or other vendor-specific CLI commands). Use standard **Git over SSH** exclusively with user-configurable source and destination remotes. Because standard Git over SSH does not create remote repositories on most hosting platforms, the workflow expects an existing empty destination repository (or writable bare SSH remote) and reports clear, actionable guidance when the destination is missing or inaccessible.
- **Q2 (Legacy `swebench/collect/make_repo/` Disposition — Option A)**: Retain `swebench/collect/make_repo/make_repo.sh` and `swebench/collect/make_repo/call_make_repo.py` as thin forwarding wrappers with a deprecation notice pointing to the canonical entry points in root `scripts/`. All other `swebench/collect/` scripts remain in their current locations for this feature.
- **Q3 (Documentation & Cross-Reference Scope — Full Alignment)**: Update `docs/assets/collection.md`, `swebench/collect/README.md`, `README.md`, `docs/other_languages/README_JP.md`, `docs/other_languages/README_CN.md`, `docs/other_languages/README_TW.md`, and `mkdocs.yml` navigation so all collection cross-references match the new paths and vendor-neutral Git-over-SSH mirroring workflow.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Mirror a Source Repository Without Vendor Lock-In (Priority: P1)

A researcher or developer selecting an open-source repository to build SWE-bench evaluation tasks runs the repository mirroring workflow from the repository root's `scripts/` location using standard Git over SSH—no vendor-specific hosting CLI (such as `gh`) and no hardcoded organization. The user specifies the source repository and their own destination SSH host/owner (or full SSH remote). Instead of failing with opaque access errors or forcing mirrors into a hardcoded third-party organization, the workflow checks prerequisites and SSH reachability up front, clearly explains any access, missing-destination, or authentication problem, mirrors the repository into the user's chosen empty destination, optionally cleans up repository automation files, and leaves the local workspace clean even if a step fails.

**Why this priority**: This is the core blocking defect preventing the user from mirroring a selected repository (such as `grpc/grpc`) and starting task creation. Removing `gh`/organization lock-in and fixing preflight checks and error diagnostics delivers immediate standalone value.

**Independent Test**: Can be fully tested in an isolated environment by running the mirroring workflow against simulated or local bare SSH-style source and destination repositories, verifying that: (1) missing prerequisites, bad inputs, or unreachable remotes produce actionable diagnostics before any remote mutation, (2) no vendor-specific CLI (`gh`) or hardcoded organization is required or invoked, (3) mirrors and cleanup behave as requested, and (4) failed runs do not leave leftover temporary directories.

**Acceptance Scenarios**:

1. **Given** a user has SSH read access to a source repository and SSH write access to an empty destination repository on their chosen Git host, **When** they run the mirroring workflow, **Then** the full repository history is mirrored to the user's chosen destination using standard Git over SSH without invoking any vendor-specific CLI.
2. **Given** a user targets a valid repository (such as `grpc/grpc`) but lacks required local tooling, SSH authentication, key configuration, or network access, **When** they run the mirroring workflow, **Then** the workflow stops before creating any local clone or pushing to the destination and reports the exact failing prerequisite and underlying Git/SSH error cause (not a generic "cannot access repository" message).
3. **Given** a user supplies a missing or malformed repository identifier or non-SSH remote when SSH mode is required (for example, omitting the owner or repository name, or passing path traversal sequences), **When** they run the mirroring workflow, **Then** it fails fast with clear usage guidance and a non-zero exit status without creating files or calling remote services.
4. **Given** the destination repository does not yet exist or already contains commits/refs, **When** the user runs the mirroring workflow without an explicit overwrite/reuse option, **Then** the workflow stops safely before pushing and clearly explains whether the destination must be created first or is already non-empty.
5. **Given** a user runs the mirroring workflow in preview/dry-run mode, **When** inputs and prerequisites are valid, **Then** it displays the planned source SSH remote, destination SSH remote, and cleanup actions without pushing commits, mutating remotes, or deleting files.
6. **Given** a mirror operation fails mid-way (for example, during clone, push, or cleanup), **When** the workflow exits, **Then** temporary local working directories are cleaned up and the user receives a clear failure message identifying which stage failed.
7. **Given** a mirror repository contains automated workflow or configuration files (such as continuous integration workflows, dependency-update configs, dev-container configs, or repository governance templates), **When** cleanup is enabled (or explicitly skipped), **Then** those files are removed and committed only when cleanup is enabled, and left untouched when skipped.

---

### User Story 2 - Consolidate Operational Script Placement Under Root `scripts/` (Priority: P2)

A contributor or operator looking for standalone operational scripts (starting with repository mirroring) finds a clear, documented entry point under a new repository-root `scripts/` directory, while existing documented or automated callers using the previous location remain predictable according to the repository's compatibility policy.

**Why this priority**: The user explicitly asked to start organizing standalone operational scripts under a root `scripts/` directory and resolve confusion around where `make_repo` lives. Doing this cleanly avoids duplicated, diverging copies of the same workflow.

**Independent Test**: Can be fully tested by verifying that the canonical mirroring entry point lives under root `scripts/`, running it from any working directory, and confirming that the legacy `swebench/collect/make_repo/` files forward to root `scripts/` with a deprecation notice and contain no duplicated mirroring logic.

**Acceptance Scenarios**:

1. **Given** a user runs the mirroring workflow from the root `scripts/` directory, **When** they invoke it from either the repository root or another working directory, **Then** it resolves its internal resources reliably and completes without assuming the caller's current directory.
2. **Given** a user or existing script invokes a legacy entry point under `swebench/collect/make_repo/`, **When** it executes, **Then** it emits a clear deprecation notice naming the new canonical location under root `scripts/` and delegates directly to it with no duplicated mirroring logic.
3. **Given** a user invokes batch repository mirroring for multiple repositories, **When** running the batch helper, **Then** it accepts repository targets explicitly (rather than hardcoded placeholders), handles failures per repository clearly, and safely passes arguments without command-injection risk.

---

### User Story 3 - Follow Accurate, Working Task-Collection Documentation (Priority: P3)

A user following the SWE-bench task collection tutorial (`docs/assets/collection.md`) or navigating from `README.md`, `swebench/collect/README.md`, translated READMEs, or the documentation site navigation can execute every step in the "Selecting a Repository" and mirroring workflow exactly as written—with accurate script paths, SSH prerequisite checks, vendor-neutral examples, and troubleshooting notes—without hitting dead links or stale instructions tied to `gh` or the SWE-bench organization.

**Why this priority**: The user explicitly reported trying to follow `docs/assets/collection.md` and failing due to stale paths, wrong assumptions, and missing troubleshooting guidance, and requested fixing all cross-references to follow the new paths and collection workflow. Accurate docs make Stories 1 and 2 usable end-to-end.

**Independent Test**: Can be fully tested by auditing every command, path, and internal cross-reference in `docs/assets/collection.md`, `swebench/collect/README.md`, `README.md`, `docs/other_languages/README_*.md`, and `mkdocs.yml` against the actual repository layout, confirming zero broken paths or references to required `gh` / `swe-bench-repos` destinations, and verifying the documentation site builds cleanly when documentation tooling is available.

**Acceptance Scenarios**:

1. **Given** a user reads the repository-selection and mirroring section of `docs/assets/collection.md`, **When** they copy and execute the documented commands from the repository root, **Then** every referenced script path exists and matches the actual CLI arguments and Git-over-SSH behavior.
2. **Given** a user is not a member of the `swe-bench-repos` organization or uses another Git host, **When** they follow the tutorial, **Then** the documentation clearly instructs them to create an empty destination repository on their chosen host, configure SSH authentication, and pass their own destination target without requiring `gh`.
3. **Given** a user hits an SSH authentication, permission, missing-destination, or repository-access error (like the `grpc/grpc` lookup failure), **When** they consult the tutorial's troubleshooting section, **Then** they find clear diagnostic steps matching the workflow's error messages.
4. **Given** a user clicks collection-guide links from `README.md`, `swebench/collect/README.md`, translated READMEs (`docs/other_languages/README_JP.md`, `README_CN.md`, `README_TW.md`), or the documentation site navigation (`mkdocs.yml`), **When** they follow each link, **Then** it resolves to an existing, accurate guide with no broken paths.
5. **Given** a user follows collection pipeline commands after mirroring, **When** they copy paths for task collection scripts referenced on the same page, **Then** those paths accurately reflect the actual repository layout (no missing `swebench/` prefix).

---

### Edge Cases

- What happens when the user omits required arguments or passes a repository name/remote with invalid characters, path traversal sequences (`..`), extra slashes, unsupported URL schemes (when SSH is required), or leading/trailing whitespace?
- What happens when the source repository is private, does not exist, was renamed/transferred, is archived, or is temporarily unreachable due to network or SSH connectivity issues?
- What happens when the destination repository does not yet exist on the remote host (since standard Git over SSH cannot create remote repositories on most hosts)?
- What happens when the destination repository already exists and is **non-empty** (must not overwrite or force-push destructively without explicit user opt-in)?
- What happens when the destination repository exists and is **empty** (no branches/refs yet — normal expected state before mirror push)?
- What happens when local SSH authentication is missing, an SSH key lacks repository read/write access, `ssh-agent` has no loaded key, or host-key verification fails?
- What happens when the mirrored repository uses a non-default branch name (not `main` or `master`), is completely empty (no commits/HEAD), or contains none of the targeted automation files?
- What happens when the mirror workflow is interrupted (e.g., Ctrl+C) or fails after creating a local working directory (local temp state must still be cleaned up)?
- What happens when the user runs the workflow on a repository with a very large history (like `grpc/grpc`)—should progress remain visible and avoid silently hanging or hiding remote errors?
- What happens when a repository name contains special characters valid on the host (dots, hyphens, underscores) when flattened for the destination mirror name?
- What happens when the user wants to disable automation-file cleanup (for example, to preserve original repository contents verbatim)?
- What happens when documentation links are viewed via the published docs site versus directly on GitHub or locally (relative paths and cross-references must remain accurate in both contexts)?

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The repository MUST provide a canonical, standalone repository-mirroring entry point located under a new repository-root `scripts/` directory, executable from any working directory.
- **FR-002**: The mirroring workflow MUST eliminate hardcoded vendor and organization lock-in: users MUST be able to specify the destination host, destination owner/organization (or full destination SSH remote), and destination repository name (defaulting to a safe flattened form of `<owner>__<repo>`) as well as the source host or full source SSH remote without editing source files.
- **FR-003**: The mirroring workflow MUST rely exclusively on standard Git over SSH for remote inspection, cloning, and pushing, with NO dependency on or invocation of `gh` (GitHub CLI) or any other vendor-specific hosting CLI or API. When constructing remotes from `<owner>/<repo>` shorthand, the workflow MUST support configurable SSH host settings rather than hardcoding a single hosting provider or organization.
- **FR-004**: Before performing any local clone or remote push, the mirroring workflow MUST validate all user inputs (source repository/remote, destination repository/remote, and optional flags) and verify required prerequisites (availability of standard Git/SSH tools, source repository reachability via Git/SSH, and destination repository reachability/state via Git/SSH). Any failure MUST report the specific failing check, the underlying Git/SSH error cause (fixing the opaque `grpc/grpc` access failure), and actionable remediation guidance (including reminding users to create an empty destination repository on their host when the destination does not exist, since standard Git over SSH does not create remote repositories).
- **FR-005**: The mirroring workflow MUST validate that the source and destination identifiers and remotes cannot cause path traversal, unintended directory deletion, or command injection when constructing local paths or invoking external tools.
- **FR-006**: The mirroring workflow MUST perform all temporary cloning and cleanup inside an isolated temporary workspace that is automatically removed on normal completion, error, or interruption, without deleting unrelated files in the caller's current directory.
- **FR-007**: The mirroring workflow MUST NOT silently destroy or overwrite a non-empty destination repository; if the destination remote already contains refs/commits, it MUST fail safely with an explanatory message unless an explicit overwrite/sync option is requested. An existing empty destination repository MUST be accepted as the normal mirror target.
- **FR-008**: The mirroring workflow MUST support a preview/dry-run mode that validates inputs and prerequisites and displays planned source remote, destination remote, and cleanup actions without pushing commits, mutating remotes, or deleting files.
- **FR-009**: The mirroring workflow MUST allow users to control whether repository automation files (such as CI workflows, dependency-update configs, dev-container configs, and standard community/automation templates) are removed from the mirrored repository, and MUST handle empty repositories, missing automation files, and non-default branch names gracefully.
- **FR-010**: The mirroring workflow MUST detect and report failures at every step accurately without unreachable/dead error-handling branches, preserving underlying failure context (stderr/exit reason) while never printing or persisting credentials, private keys, tokens, or secrets in output or logs.
- **FR-011**: The existing `swebench/collect/make_repo/make_repo.sh` and `swebench/collect/make_repo/call_make_repo.py` entry points MUST be retained as thin forwarding wrappers that print a deprecation notice pointing to the canonical root `scripts/` entry points and delegate all execution to them with zero duplicated mirroring logic. Other scripts and modules under `swebench/collect/` MUST remain in their current locations for this feature.
- **FR-012**: The batch mirroring helper under root `scripts/` (with `swebench/collect/make_repo/call_make_repo.py` forwarding to it) MUST accept repository targets and destination configuration explicitly as inputs rather than hardcoded placeholders, pass arguments safely without shell interpolation, and report per-repository success or failure clearly.
- **FR-013**: `docs/assets/collection.md` MUST be updated so that:
  - all script paths and example commands accurately match the real repository structure (including the new root `scripts/` mirroring entry point and the actual `swebench/collect/...` paths for downstream collection scripts);
  - mirroring instructions are vendor-neutral and Git-over-SSH based (no requirement to install/authenticate `gh` or push to the `swe-bench-repos` organization);
  - prerequisites (including creating an empty destination repository on the user's chosen Git host and configuring SSH access), optional flags (such as dry-run and skipping cleanup), and troubleshooting steps for SSH/repository-access errors (including the `grpc/grpc` scenario) are documented clearly.
- **FR-014**: All repository cross-references and companion docs pointing to the collection guide or legacy mirroring scripts MUST be aligned with the new paths and vendor-neutral Git-over-SSH workflow, specifically:
  - `swebench/collect/README.md` (documenting canonical root `scripts/` entry points and noting the deprecated forwarding wrappers in `swebench/collect/make_repo/`);
  - `README.md` (fixing the broken link to `docs/guides/collection.md` so it resolves to the existing collection guide);
  - translated READMEs (`docs/other_languages/README_JP.md`, `docs/other_languages/README_CN.md`, `docs/other_languages/README_TW.md`) fixing stale `assets/collection.md` links to the actual collection guide path;
  - `mkdocs.yml` navigation exposing the collection guide so it is reachable in the built documentation site.
- **FR-015**: Automated verification tests MUST cover input validation (including malformed identifiers and non-SSH inputs), prerequisite/SSH reachability failure diagnostics (including simulated `grpc/grpc` access failure), non-empty vs empty vs missing destination handling, dry-run behavior, vendor-neutral target configuration (confirming no `gh` invocation), cleanup opt-out and workspace teardown on failure, safe argument handling (no command injection), and backward-compatibility forwarding with deprecation notices—all running deterministically and offline without real credentials or live remote mutations.

### Key Entities *(include if feature involves data)*

- **Source Repository**: The upstream repository selected for task collection, identified by an SSH remote URL or configurable `<host>` + `<owner>/<repo>` shorthand.
- **Destination Mirror Target**: The user-controlled pre-created empty repository (or writable bare SSH remote) where the mirror is pushed, identified by an SSH remote URL or configurable `<host>` + `<owner>/<repo>` shorthand (default repository name flattened to `<owner>__<repo>`).
- **Mirroring Options**: User-supplied runtime configuration controlling preview/dry-run mode, automation-file cleanup toggle, configurable SSH host/owner defaults, and optional explicit overwrite/reuse behavior.
- **Mirror Operation Result**: Structured outcome reporting whether each stage (validation, preflight Git/SSH check, clone, mirror push, automation cleanup, workspace teardown) succeeded, was skipped, or failed, with actionable, secret-free diagnostic details.
- **Automation Cleanup Profile**: The documented set of repository automation/configuration paths removed from the mirror by default to prevent unintended workflows or notifications (configurable to skip).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Users can mirror a selected repository over SSH to any pre-created empty destination repository on any Git host (with zero dependency on `gh` or a hardcoded organization) using a single documented command without editing any script source file.
- **SC-002**: 100% of simulated prerequisite, SSH authentication, missing-argument, malformed-identifier, missing-destination, non-empty-destination, and remote-access failures (including the `grpc/grpc` failure scenario) stop before cloning or pushing and surface the specific root cause and remediation step.
- **SC-003**: 0 temporary clone or working directories remain in the caller's working directory after either successful completion, failure, or interruption of the mirroring workflow.
- **SC-004**: 100% of command examples, script paths, and collection-guide cross-references across `docs/assets/collection.md`, `swebench/collect/README.md`, `README.md`, `docs/other_languages/README_*.md`, and `mkdocs.yml` resolve accurately against the repository layout, with zero dead paths.
- **SC-005**: 0 secrets, private keys, access tokens, or hardcoded credentials appear in workflow logs, error messages, test fixtures, or documentation examples.
- **SC-006**: Automated unit/integration tests for the mirroring workflow achieve 100% pass rate offline (without network access, `gh`, or real credentials) while keeping overall project test coverage at or above the repository's `45%` threshold.

## Assumptions

- Target users are researchers, contributors, and developers creating SWE-bench-style evaluation tasks from open-source Git repositories on Linux (primary supported platform per the constitution) with standard Git and SSH tooling available locally.
- Because the user explicitly chose standard Git over SSH without vendor-specific CLIs (`gh`), creating a brand-new empty destination repository (and setting its visibility, e.g., private or public) is performed beforehand by the user on their chosen Git host (or via a self-hosted bare SSH remote). The mirroring script never creates remote repositories via vendor APIs or CLIs.
- The user does **not** need to belong to the official `swe-bench-repos` GitHub organization to collect tasks from mirrored repositories; default naming (`<owner>__<repo>`) is preserved as a convention compatible with downstream SWE-bench tooling while allowing overrides.
- `swebench/inference/make_datasets/utils.py` (which still constructs URLs pointing at `swe-bench-repos` for inference dataset loading) is **out of scope** for this feature and will not be changed unless separately requested.
- Automated execution of actual remote mirroring against `grpc/grpc` or any third-party organization will **not** be performed during automated tests or validation without explicit user authorization; tests will isolate/mock remote operations (e.g., local bare repositories or fake Git/SSH shims).
- The existing historical notice in `docs/assets/collection.md` (dated 03/02/2025) regarding maintainer support policy will be preserved unless the user asks to revise or remove it.
- Other `swebench/collect/` data-collection modules (`print_pulls.py`, `build_dataset.py`, `get_tasks_pipeline.py`, `get_top_pypi.py`, `cleanup/`) are unchanged in location and behavior in this feature (aside from fixing wrong documented paths pointing to them).
- No new heavy runtime dependencies will be added to core package dependencies; any packaging or dependency changes are out of scope unless proven necessary during planning.
- Note on `mkdocs.yml` verification: running `mkdocs build` requires the optional `.[docs]` extra to be installed in the environment; if unavailable, that check must be explicitly reported as unverified during implementation.
