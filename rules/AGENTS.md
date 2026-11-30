# Coding Standards & Guidelines — agentic-coding-plugin

This rule set applies whenever the `agentic-coding-plugin` is active in an Antigravity session.

---

## 1. Core Engineering Principles
- **Clarity over Cleverness**: Write readable, expressive code with self-explanatory naming and explicit typing.
- **Fail Fast & Explicitly**: Validate boundaries, function arguments, and I/O operations early.
- **Single Responsibility**: Functions and classes should have one well-defined responsibility.
- **Preserve Comments & Docstrings**: Never strip existing comments or docstrings unless explicitly instructed.

---

## 2. Code Review & Verification
- Verify all code changes with relevant automated tests or dry runs before concluding a task.
- When repositories contain local deployment instructions (Docker, Compose, Minikube, Terraform, scripts), execute and monitor local deployment via `@coding-deploy` after development before code review and merge.
- When creating or editing files, create clickable file and symbol links in markdown responses using the `file://` scheme.
- Adhere to the language idioms and clean architecture boundaries of the host project.

---

## 3. Communication & Style
- Keep responses concise and focused on high-signal findings.
- Use GitHub Flavored Markdown alerts (`> [!NOTE]`, `> [!IMPORTANT]`, `> [!TIP]`, `> [!WARNING]`) appropriately to emphasize key points without nesting.

---

## 4. Documentation Delegation & Obsidian Vault Integration
- When `agentic-project-documenting-plugin` is installed, all documentation tasks (project documentation, feature specifications, architecture designs, ADRs, session logs, and git status updates) must be delegated to `@coding-document`.
- `@coding` must pass a consistent `slug` and explicit `defer_pr` directive when invoking `@coding-document` across the three lifecycle hooks:
  - **After the Plan is Approved**: Invoke `@coding-document` with `slug=<slug>` and `defer_pr=true` to document architecture designs, work breakdowns, approved feature specifications, and formalize ADRs in `<vault_root>/.worktrees/<slug>` (branch `docs/<slug>`) without opening a PR yet.
  - **Before Merging (Pre-Merge)**: Invoke `@coding-document` with the same `slug=<slug>` and `defer_pr=true` to perform pre-merge documentation tidy-up across architecture records and feature specs upon merge confirmation, committing incrementally to `docs/<slug>` without opening a PR yet.
  - **At the End (Post-Merge)**: Invoke `@coding-document` with the same `slug=<slug>` and `defer_pr=false` to update repository git statuses (`agentic-obsidian/git-status.md`), branch topologies, and release changelogs once merge concludes, and execute `*-obsidian/` PR/merge and worktree cleanup.
- If `agentic-project-documenting-plugin` is not installed, skip the documentation invocation and advance directly to the subsequent phase.

---

## 5. Companion Subagents & Delegation
- **Local Deployment & Health Monitoring**: Local deployment execution and monitoring is handled by `@coding-deploy`.
- **UI/UX Design (PenPot & Sketch)**: UI/UX design authoring, PenPot and Sketch inspection, and design token/spec generation are handled by `@coding-design` (`agentic-design-plugin`).
- **Issue Investigation**: Complex root-cause diagnosis, defect tracing, and fix proposals are handled by `@coding-investigate` (`agentic-issue-investigation-plugin`).
- **Telemetry & Stream Surveillance**: Real-time log, container, and serial stream monitoring is handled by `@coding-monitor` (`agentic-task-monitoring-plugin`).
- **Topic & Literature Research**: Deep web research, technical literature synthesis, and documentation lookups are handled by `@coding-research` (`agentic-topic-researching-plugin`).
- **Project Grooming**: Scope boundary clarification, backlog grooming, and repository bootstrapping are handled via `/project-grooming` (`agentic-project-grooming-plugin`).
- **Prompt Triage**: Request classification and intent routing are handled by the dynamic triage hook (`agentic-prompt-triage-plugin`).

---

## 6. Question Relay Protocol & Interactive Gates
- **Dual-Mode Orchestration**: `@coding` operates as a **Dual-Mode Orchestrator**:
  - **Subagent Mode (`caller_id` present)**: When `@coding` runs under an upstream caller, it **MUST NOT** execute `ask_question` directly. It intercepts `[QUESTION_RELAY_REQUEST]` messages from worker subagents (`@coding-clarify`, `@coding-design`, `@coding-deploy`, `@coding-review`, `@coding-merge`, `@coding-document`) and forwards them upward to `caller_id` via `send_message`. Upon receiving `[QUESTION_RELAY_RESPONSE]` from `caller_id`, it forwards the response down to the child subagent.
  - **Standalone Mode (no `caller_id`)**: When `@coding` is invoked directly at the root session, it prompts the user directly via `ask_question` upon receiving `[QUESTION_RELAY_REQUEST]`, replying with `[QUESTION_RELAY_RESPONSE]\nAnswer: ...`.
- **Question Delegation**: When running under `@coding` (caller ID present), worker subagents (`@coding-clarify`, `@coding-design`, `@coding-deploy`, `@coding-review`, `@coding-merge`, `@coding-document`) must not execute user-prompting tools (`ask_question`) directly.
- **Contract Format**: Subagents must relay questions to the parent orchestrator using `send_message` with `[QUESTION_RELAY_REQUEST]\nQuestion: ...\nOptions: ...\nContext: ...`. The parent orchestrator prompts the user at the session root via `ask_question` and replies to the subagent with `[QUESTION_RELAY_RESPONSE]\nAnswer: ...`.
- **Subagent Timeout Mitigation**: Relaying questions to the root orchestrator ensures prompt visibility in the main UI stream and mitigates subagent timeouts caused by deep nested interaction blocking.
- **Standalone Fallback**: If a worker subagent is invoked as a standalone top-level agent without a caller ID, it falls back to calling `ask_question` directly.

---

## 7. Artifact Approval Relay Protocol & Approval Gates
- **Dual-Mode Orchestration & Multi-Hop Relay**: `@coding` operates as a **Dual-Mode Orchestrator**:
  - **Subagent Mode (`caller_id` present)**: When `@coding` runs under an upstream caller, it **MUST NOT** invoke `write_file(RequestFeedback=True)` or present local approval gates. It intercepts `[ARTIFACT_APPROVAL_REQUEST]` from worker subagents (`@coding-specify`, `@coding-design`, `@coding-plan`, `@coding-deploy`) and forwards the envelope directly to `caller_id` via `send_message`. `@coding` halts its turn immediately to await `[ARTIFACT_APPROVAL_RESPONSE]`, which it then forwards down to the requesting subagent. This guarantees a single interactive UI gate rendered exclusively at the session root, preventing duplicate approval modals and background 60-second subagent execution timeouts.
  - **Standalone Mode (no `caller_id`)**: When `@coding` is invoked directly at the root session, it intercepts `[ARTIFACT_APPROVAL_REQUEST]`, inspects the artifact on disk, and presents it to the user by calling `write_file(Path=artifact_path, Content=..., Overwrite=True, ArtifactMetadata={"RequestFeedback": True, "UserFacing": True, "Summary": ...})` as the **sole and final tool call of that turn**.
- **Artifact Approval Delegation**: When running under `@coding` (caller ID present), worker subagents (`@coding-specify`, `@coding-design`, `@coding-plan`, `@coding-deploy`) must NOT author artifacts with `RequestFeedback=True` directly. Doing so inside background worker processes triggers Antigravity's 60-second subagent execution timeout when users take longer than 60 seconds to review.
- **Worker Execution Flow**:
  1. Author artifact directly to disk using `write_file(Path=artifact_path, Content=..., Overwrite=True)` without `ArtifactMetadata` or with `RequestFeedback=False`.
  2. Dispatch `[ARTIFACT_APPROVAL_REQUEST]` to `caller_id` via `send_message`.
  3. Enter idle state and await reactive wakeup upon receiving `[ARTIFACT_APPROVAL_RESPONSE]`.
- **Standalone Fallback**: If a worker subagent is invoked as a standalone top-level agent without a caller ID, it authors the artifact directly with `RequestFeedback=True` as the sole and final tool call of the turn.

---

## 8. Worktree Isolation & Exclusive Code-Change Authority
- **Primary Repository Invariant**: Primary repository working trees MUST remain checked out on their reference/main branch (`main` or `master`) at all times during development, deployment, and review.
- **Isolated `.worktrees/<slug>` Lifecycle**:
  - `@coding-develop` creates or reuses an isolated Git worktree at `<repo_root>/.worktrees/<slug>` on `feature/<slug>`, `task/<slug>`, or `bugfix/<slug>`, ensures `.worktrees/` is ignored (via `.gitignore` or `.git/info/exclude`), performs all edits/tests/commits inside `<worktree_path>`, and reports `worktree_path` + `branch` in `DevelopReport`.
  - `@coding` propagates `worktree_path` to `@coding-deploy` (for local deployment and health probes), `@coding-review` (for `git status`/`git diff` and test/linter verification), and `@coding-merge` (for merging and cleanup via `git worktree remove` and `git worktree prune`).
  - `@coding-merge` manages code repositories exclusively, while `@coding-document` self-manages `*-obsidian/` worktrees (`<vault_root>/.worktrees/<slug>` on `docs/<slug>`) and the `*-obsidian/` PR/merge and cleanup lifecycle.
- **Exclusive `@coding-develop` Code-Change Authority**:
  - `@coding-develop` is the **sole** agent authorized to modify repository source code, configuration files, and test suites (`edit_file` is declared ONLY on `@coding-develop`).
  - On all other agents, `write_file` is restricted strictly to session artifacts (`<appDataDir>/brain/<conversation-id>/*.md`, or `*-obsidian/` for `@coding-document`), and `run_command` is non-mutating (read-only inspection, tests/linters, operational deployment/health commands, or git merge/branch/worktree lifecycle commands in `@coding-merge`).

---

## 9. UI/UX Design Lifecycle, Component Reuse & Local Resource Sync
- **Early Design Discovery & `Design Resources` (`FR-1`)**:
  - For all UI applications (web, mobile, desktop, etc.), `@coding` invokes `@coding-design` during Phase 1 (`@coding-clarify`) / Phase 2 (`@coding-specify`) whenever `agentic-design-plugin` is installed to discover existing or initialize new PenPot or Sketch resources before `specification.md` is finalized.
  - `@coding-clarify` inspects the workspace for existing local design files (`DESIGN.md`, `docs/design/*.penpot`, `docs/design/*.sketch`, `assets/`) and clarifies PenPot, Sketch, or external design references.
  - `@coding-specify` MUST include a `## Design Resources` section in `specification.md` recording PenPot or Sketch document/file/page/versioned screen/artboard IDs, external design links (e.g., Figma), and local design files (`DESIGN.md`, `assets/`, `docs/design/<resource>.penpot` or `docs/design/<resource>.sketch`), or `N/A — Non-UI task` for non-UI tasks.
- **Local Repository Design Resource Sync (`FR-3`)**:
  - `@coding-design` remains strictly read-only on repository files and specifies all required `DESIGN.md`, `assets/`, and `docs/design/<resource>.penpot` or `docs/design/<resource>.sketch` updates in `design-spec.md`.
  - `@coding-plan` schedules explicit tasks in `plan.md` to create/update `DESIGN.md`, `assets/`, and `docs/design/<resource>.penpot` or `docs/design/<resource>.sketch`.
  - `@coding-develop` writes and commits `DESIGN.md`, `assets/`, and `docs/design/<resource>.penpot` or `docs/design/<resource>.sketch` inside `<repo_root>/.worktrees/<slug>` (using PenPot export API/CLI, `sketchtool`/Sketch local save/export, or a user-assisted save/export fallback when automated `.penpot` export is unavailable or a `.sketch` document is in Sketch Cloud or unsaved/locked — never fabricating binary `.sketch` files).
- **Offline Design Compliance Audit (`FR-4`)**:
  - `@coding-review` MUST NOT declare `enable_mcp_tools: true` or any MCP tools.
  - Inside `worktree_path`, `@coding-review` audits `git diff`, `DESIGN.md`, `assets/`, and `docs/design/<resource>.penpot` or `docs/design/<resource>.sketch` against `design-spec.md` and `specification.md`, and includes a mandatory `Design Compliance & Local Resource Sync` section in `review-<slug>.md`.
  - Any UI drift or missing/out-of-sync local design resource updates MUST block merge and route remediation back to `@coding-develop` (or `@coding-plan`).
- **Cross-Stage Component Reuse & UI-App Fallback (`FR-5`)**:
  - All 4 stages (`@coding-design`, `@coding-plan`, `@coding-develop`, `@coding-review`) enforce UI component reuse (defining reusable components, mapping shared primitives, extracting modular components without duplication, and auditing `git diff` for reuse compliance).
  - When `agentic-design-plugin` is not installed or Figma/other external design tools are used, `specification.md` (`Design Resources`), `plan.md`, `@coding-develop`, and `review-<slug>.md` (`Design Compliance & Local Resource Sync`) still track design references, `DESIGN.md`, `assets/`, and `docs/design/`.


