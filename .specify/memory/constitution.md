<!--
SYNC IMPACT REPORT
==================
Version change: (unratified template) → 1.0.0
Bump rationale: Initial concrete constitution for the SWE-bench (`swebench`) repository,
  derived from authoritative project evidence (`pyproject.toml`, `README.md`, `CHANGELOG.md`,
  `mkdocs.yml`, `.pre-commit-config.yaml`, `codecov.yml`, `.github/workflows/`, and folder
  architecture) and aligned with Spec Kit v1.5.1.

Modified principles:
  - [PRINCIPLE_1_NAME] → I. Architecture, Modularity & Backward Compatibility
  - [PRINCIPLE_2_NAME] → II. Python Quality & Explicit Resource Discipline
  - [PRINCIPLE_3_NAME] → III. Security, Evaluation Integrity & Privacy
  - [PRINCIPLE_4_NAME] → IV. Dependencies & Supply Chain Discipline
  - [PRINCIPLE_5_NAME] → V. Test-Backed Changes & Documentation Parity

Added sections:
  - Operational & Platform Constraints
  - Quality Gates & Unresolved Governance Decisions
  - Governance (populated from template)

Removed sections: none.

Templates & companion artifacts reviewed:
  - .specify/templates/plan-template.md: generic "Constitution Check" gate aligns with
    Principles I–V; no template file edit required.
  - .specify/templates/spec-template.md: compatible; no change required.
  - .specify/templates/tasks-template.md: compatible; no change required.
  - AGENTS.md: created at repository root with operational agent instructions aligned
    with this constitution.

Follow-up TODOs / deferred maintainer decisions:
  - TODO(RATIFICATION_DATE): Confirm initial ratification date and approving maintainer(s).
  - [DECISION REQUIRED] Official security vulnerability disclosure channel (`SECURITY.md`).
  - [DECISION REQUIRED] CI enforcement of Ruff, static type checking, dependency auditing,
    and a Python 3.10–3.13 test matrix.
  - [DECISION REQUIRED] Whether `.agents/logging/verification/` templates stay gitignored
    (current `.gitignore` ignores `.agents/`) or should be tracked in Git.
-->

# SWE-bench Constitution

SWE-bench (`swebench`) is a Python package, CLI, and containerized evaluation harness for
benchmarking language models on real-world GitHub software engineering tasks. These
principles codify durable engineering, security, and verification gates derived from the
repository's established architecture and tooling. Operational agent workflows live in
`AGENTS.md`.

## Core Principles

### I. Architecture, Modularity & Backward Compatibility

Changes MUST preserve clear subsystem boundaries, minimal coupling, and stable user
interfaces across the repository.

- **Respect package boundaries.** Keep responsibilities separated across existing modules:
  `swebench/cli/` (Typer CLI surface), `swebench/harness/` (evaluation, grading, reporting,
  log parsers, Modal integration), `swebench/image_builder/` (container image builds),
  `swebench/task/` (task repo loading, checks, publishing), `swebench/inference/`
  (model inference and dataset creation), `swebench/collect/` (data collection), and
  `swebench/submit/` (submission packaging and publishing).
- **Keep CLI modules thin.** Command handlers in `swebench/cli/` MUST delegate core logic
  to importable library modules so orchestration and domain logic remain testable without
  invoking the CLI layer.
- **Preserve lazy package startup.** Top-level `swebench/__init__.py` MUST maintain lazy
  loading of heavy runtime or optional dependencies (such as `docker`, `datasets`, `modal`,
  and `beautifulsoup4`) so importing `swebench` stays fast and lightweight.
- **Keep changes focused and compatible.** Introduce new abstractions only when they
  clarify concrete responsibilities. Preserve public Python APIs, the `swebench` CLI, and
  legacy entry points (such as `python -m swebench.harness.run_evaluation`) unless a
  breaking change is explicitly approved and recorded in `CHANGELOG.md`.

**Rationale:** SWE-bench combines lightweight CLI orchestration with heavyweight Docker,
dataset, and ML ecosystems. Clean boundaries and lazy loading prevent dependency bloat and
keep evaluation behavior predictable across releases.

### II. Python Quality & Explicit Resource Discipline

All Python code MUST be readable, explicitly typed at boundaries, and disciplined about
errors and resources.

- **Target supported Python versions.** Code MUST support the Python version range
  declared in `pyproject.toml` (`>=3.10, <3.14`).
- **Follow repository formatting and linting.** Changes MUST conform to the Ruff lint and
  formatting rules configured in `.pre-commit-config.yaml` (`ruff` and `ruff-format`).
- **Type and document public interfaces.** New and modified public functions, classes, and
  module boundaries MUST include modern Python 3.10+ type annotations (e.g., `str | None`,
  `list[str]`, `dict[str, Any]`) and SHOULD avoid `Any` unless justified. Public APIs MUST
  use Google-style docstrings compatible with `mkdocstrings` (`mkdocs.yml`).
- **Handle errors and resources explicitly.** Raise specific exceptions and chain causes
  (`raise ... from exc`) where appropriate. Code MUST NOT use bare `except:` clauses,
  silently swallow failures, use mutable default arguments, or rely on `assert` for
  runtime input validation or production safety checks.
- **Manage paths and lifecycle cleanly.** New and refactored code SHOULD use
  `pathlib.Path` for filesystem operations and MUST use context managers (or explicit
  `try`/`finally` cleanup) for files, temporary directories, Docker clients/containers,
  subprocesses, and network sessions.

**Rationale:** Containerized evaluation and long-running inference jobs are prone to
leaked resources and opaque failures. Explicit typing, error propagation, and deterministic
cleanup make failures diagnosable and maintainable.

### III. Security, Evaluation Integrity & Privacy

All external data MUST be treated as untrusted, evaluation grading MUST remain tamper-
resistant, and secrets MUST never leak.

- **Validate at boundaries.** Model-generated patches, dataset records, task repositories,
  container logs, CLI arguments, environment variables, and remote API responses MUST be
  treated as untrusted input and validated before use.
- **Protect grading and evaluation integrity.** Evaluation grading MUST verify execution
  markers and test command exit codes rather than trusting arbitrary text emitted by a
  candidate patch, and MUST distinguish infrastructure failures from resolved or failed
  test runs.
- **Prevent injection, unsafe deserialization, and path escapes.**
  - Filesystem, asset, and archive paths derived from external or task-repo inputs MUST be
    validated against path traversal and unsafe symlink escapes.
  - Subprocess execution MUST prefer argument lists and MUST NOT pass untrusted input to
    `shell=True`.
  - Code MUST NOT deserialize untrusted data with `pickle` or unsafe YAML loaders (use
    `yaml.safe_load()` or JSON).
  - If database access is introduced in the future, queries MUST be parameterized; SQL
    MUST NOT be constructed by concatenating untrusted input.
  - Security-sensitive tokens, if generated, MUST use `secrets` rather than `random`.
- **Protect secrets and sensitive data.** Credentials, API keys, tokens, `.env`,
  `.api_key`, and `.keys` files MUST NOT be hard-coded or committed. Logs, exceptions,
  reports, and test fixtures MUST NOT expose secrets or unnecessary personal data.
- **Apply least privilege and bounded I/O.** Network requests (GitHub, HuggingFace, Modal,
  LLM providers) MUST use HTTPS with certificate verification and explicit timeouts.
  Container execution, file reads, and worker concurrency SHOULD enforce sensible bounds
  and safe defaults.
- **No unsubstantiated security claims.** Documentation and governance artifacts MUST NOT
  claim a formal threat model, container-escape immunity, or regulatory compliance status
  unless backed by explicit repository evidence and maintainer review.

**Rationale:** SWE-bench executes untrusted model patches and third-party repository test
suites while interacting with Docker and cloud APIs. Boundary validation, secret hygiene,
and grading integrity are essential for both host safety and benchmark validity.

### IV. Dependencies & Supply Chain Discipline

Dependency additions and packaging changes MUST be deliberate, minimal, and reproducible.

- **Use modern `pyproject.toml` packaging.** All package metadata, entry points, and
  dependencies MUST be declared in `pyproject.toml` (`setuptools.build_meta`); deprecated
  direct `setup.py` commands MUST NOT be introduced.
- **Justify and scope new dependencies.** New dependencies MUST be justified by clear
  value relative to maintenance and security risk. Heavy or specialized dependencies MUST
  be placed in the appropriate optional extra (`datasets`, `inference`, `test`, `docs`) or
  `[dependency-groups]` rather than core runtime dependencies.
- **Maintain lockfile parity.** Any dependency change in `pyproject.toml` MUST be
  accompanied by a reviewed update to `uv.lock`, inspecting both direct and transitive
  changes.
- **Use trusted sources only.** Contributors and agents MUST NOT execute unreviewed
  downloaded scripts or install packages from untrusted sources.

**Rationale:** SWE-bench serves both lightweight local evaluation users and ML inference
workflows. Keeping core dependencies lean and locked in `uv.lock` reduces breakage and
supply-chain exposure.

### V. Test-Backed Changes & Documentation Parity

Behavioral changes MUST be verified by automated tests and reflected in user-facing
documentation.

- **Require regression and boundary tests.** Every behavioral change and bug fix MUST add
  or update automated tests under `tests/`, covering normal paths, edge cases, and
  relevant failure modes (including grading integrity and invalid-input cases where
  applicable).
- **Keep unit tests deterministic and isolated.** Unit tests MUST NOT depend on real
  credentials, live third-party APIs, or uncontrolled working-directory state; external
  services and container boundaries SHOULD be mocked or isolated with temporary paths.
- **Honor repository quality gates.** Applicable repository checks MUST pass before
  claiming completion or merging: the pytest suite (`pytest` / CI `pytest --exitfirst
  --cov`), Ruff linting and formatting via `.pre-commit-config.yaml`, and `mkdocs build`
  when documentation or public docstrings change. Total test coverage MUST NOT drop below
  the repository's `45%` Codecov project gate (`codecov.yml`).
- **Never conceal failures.** Contributors and agents MUST NOT weaken assertions, skip
  failing checks without justification, or report unrun checks as passed.
- **Keep documentation in sync.** User-facing documentation (`README.md`, `docs/`, and
  `CHANGELOG.md`) MUST be updated whenever CLI commands, setup prerequisites, artifact
  paths, or public behavior change.

**Rationale:** Grading regressions, log-parser bugs, and CLI drift silently invalidate
benchmark results. Automated regression tests and accurate docs protect reproducibility.

## Operational & Platform Constraints

- **Supported platforms.** CI runs on `ubuntu-latest` with Python 3.10
  (`.github/workflows/pytest.yaml`); `pyproject.toml` declares Python `>=3.10, <3.14`.
  `x86_64` Linux with Docker is the primary evaluation environment; `arm64` is
  experimental and Windows CI is not currently supported.
- **Evaluation artifacts and caching.** Evaluation and inference outputs belong under
  `logs/` (e.g., `logs/evaluation/<run_id>/results.json`, `logs/inference/<run_id>/`).
  Changes MUST preserve documented result-caching semantics (`run_id` + `instance_id`) and
  MUST NOT leave generated logs, patches, or run summaries untracked in the repository
  root.
- **Reviewability of AI-assisted work.** AI-generated and human-authored changes are
  subject to identical architectural, testing, security, and MIT licensing standards.
  Every change MUST be small, understandable, and reviewable by a human maintainer.

## Quality Gates & Unresolved Governance Decisions

Active repository gates derived from configuration (see `AGENTS.md` for exact commands):

- **Unit & coverage tests:** `.github/workflows/pytest.yaml` (`pytest --exitfirst --cov`,
  Python 3.10 on `ubuntu-latest`) and `codecov.yml` (`45%` project coverage target).
- **Linting & formatting:** `.pre-commit-config.yaml` (`ruff --fix --diff` and
  `ruff-format`, `rev: v0.9.6`).
- **Documentation build:** `.github/workflows/deploy-docs.yml` (`mkdocs build` with
  `.[docs]` on pull requests).

Unresolved governance choices requiring maintainer confirmation:

- `[DECISION REQUIRED: Ratification & Approver]` Confirm the official initial ratification
  date and the designated maintainer(s) authorized to approve constitution amendments and
  exceptions.
- `[DECISION REQUIRED: Security Disclosure Policy]` No root `SECURITY.md` currently exists
  in this repository. Decide on an official vulnerability disclosure contact and policy for
  SWE-bench.
- `[DECISION REQUIRED: Expanded CI Gates]` Decide whether to add Ruff lint/format checks,
  static type checking (e.g., `mypy`), dependency CVE auditing (e.g., `uv audit` /
  `pip-audit`), and a multi-version Python 3.10–3.13 matrix to `.github/workflows/`.
- `[DECISION REQUIRED: Agent State Template Tracking]` `.gitignore` currently ignores
  `.agents/`. Decide whether `.agents/logging/verification/state-template.md` should stay
  local/untracked or be explicitly un-ignored and version-controlled.

## Governance

This constitution supersedes ad-hoc conventions where they conflict. Operational coding-
agent rules are maintained in `AGENTS.md` and MUST remain consistent with this document.

- **Enforcement.** Spec Kit plans MUST evaluate `## Constitution Check` against Principles
  I–V, and `/speckit-analyze` MUST treat violations of `MUST` / `MUST NOT` rules as
  blocking defects resolved by updating the spec, plan, tasks, or implementation rather
  than weakening a principle.
- **Exceptions.** Any deviation from a `MUST` / `MUST NOT` rule MUST document: (1) written
  rationale, (2) bounded scope (and expiration where practical), (3) risk assessment, and
  (4) explicit maintainer approval, recorded with the PR/change and (for Spec Kit work) in
  `plan.md` under `## Complexity Tracking`.
- **Amendments.** Amending this constitution requires a documented rationale, explicit
  maintainer approval, a semantic version bump, and synchronized updates to `AGENTS.md`
  and any affected templates in the same change.
- **Versioning policy (SemVer).**
  - `MAJOR`: Backward-incompatible governance changes, principle removals, or
    redefinitions.
  - `MINOR`: New principles/sections or materially expanded binding obligations.
  - `PATCH`: Clarifications, wording improvements, and non-semantic refinements.
- **Compliance review.** Pull requests and reviews MUST verify adherence to these
  principles and ensure verification results are factual and reproducible.

**Version**: 1.0.0 | **Ratified**: TODO(RATIFICATION_DATE) — pending maintainer confirmation | **Last Amended**: 2026-12-27
