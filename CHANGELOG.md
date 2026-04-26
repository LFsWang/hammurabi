# Changelog
## 0.1.4 (2026-04-26)

### Features

- scaffold project with CLI and config loading
- add SQLite database layer with schema and CRUD
- implement pure state machine with transition rules
- add GitHub API client trait with octocrab impl
- add Claude CLI integration with stream-json parsing
- implement git worktree management
- implement approval gate checking logic
- implement state transition handlers
- implement polling loop, daemon orchestration, and CLI commands
- add configurable AI effort level for Claude CLI invocations
- add GitHub App authentication for bot identity
- add PR feedback loop for implementation revisions
- add agent timeout, stall detection, and automatic retry
- add concurrent issue processing and priority dispatch
- add dynamic config reload and workspace lifecycle hooks
- add dispatch preflight validation and blocker-based gating
- add Fixes #N to PR body for auto-closing issues on merge
- add multi-repository monitoring support
- add bypass mode to skip spec approval for maintainer-filed issues
- multi-agent prompt architecture with auto-review gate (#2)
- add ACP client module
- add AcpAgent and fake-agent test harness
- per-repo and per-task agent_kind selection
- per-agent instruction file seeding
- stream ACP tool calls as live GitHub comments
- add DiscordClient trait, config, and publishers
- end-to-end Discord-sourced lifecycle
- serenity-backed runtime behind `discord` feature
- add --config and --data-dir flags for container-friendly paths
- fetch hammurabi.toml from https:// URL
- single ${VAR} expansion funnel across all string fields
- *_file sibling fields for Secret-as-file mounts
- graceful SIGTERM/SIGINT shutdown with ACP subprocess fanout
- per-agent Dockerfiles (base/claude/gemini/codex)
- Kubernetes raw manifests and Helm chart
- container image + helm chart publishing workflows

### Fixes

- add prompt injection boundaries around untrusted content
- add label authorization gate to issue discovery
- use GIT_ASKPASS to avoid exposing GitHub token in process args
- use relative dir name for bare clone destination in worktree manager
- reconfigure bare clone refspec so origin/* refs resolve
- use absolute paths in worktree manager to prevent cwd-relative resolution bugs
- add --verbose flag required for stream-json output in print mode
- surface actual GitHub API error details instead of bare variant name
- set Claude CLI working directory to worktree path
- add daemon-side commit step after AI agent runs
- ensure remote default branch exists before creating worktrees
- prevent CLAUDE.md leak in PRs and enable agent file writes
- capture stdout in git error messages for nothing-to-commit detection
- force English locale for git commands (LC_ALL=C)
- add missing hooks field to completion test config
- disable stall detection by default to avoid killing healthy agents
- parse assistant content from nested message field in stream-json
- log AI output and handle no-changes case in implementation
- replace .to_str().unwrap() with safe error propagation
- eliminate shell injection in GIT_ASKPASS by passing token via env var
- hash token in auth_fingerprint to prevent credential leak
- return Result from row_to_tracked_issue instead of panicking
- eliminate all compiler and clippy warnings
- scope RUSTFLAGS="-D warnings" to check/clippy jobs only
- use Template struct syntax for knope CreatePullRequest fields
- cfg-gate libc::kill liveness probe for non-Unix builds
- kebab-case agent_kind everywhere to match AgentKind enum
- correct docker/build-push-action v6.18.0 SHA pin

## 0.1.3 (2026-04-24)

### Fixes

- kebab-case agent_kind everywhere to match AgentKind enum
- correct docker/build-push-action v6.18.0 SHA pin

## 0.1.2 (2026-04-24)

### Features

- add ACP client module
- add AcpAgent and fake-agent test harness
- per-repo and per-task agent_kind selection
- per-agent instruction file seeding
- stream ACP tool calls as live GitHub comments
- add DiscordClient trait, config, and publishers
- end-to-end Discord-sourced lifecycle
- serenity-backed runtime behind `discord` feature
- add --config and --data-dir flags for container-friendly paths
- fetch hammurabi.toml from https:// URL
- single ${VAR} expansion funnel across all string fields
- *_file sibling fields for Secret-as-file mounts
- graceful SIGTERM/SIGINT shutdown with ACP subprocess fanout
- per-agent Dockerfiles (base/claude/gemini/codex)
- Kubernetes raw manifests and Helm chart
- container image + helm chart publishing workflows

### Fixes

- use Template struct syntax for knope CreatePullRequest fields
- cfg-gate libc::kill liveness probe for non-Unix builds

## 0.1.1 (2026-04-24)

### Features

- add ACP client module
- add AcpAgent and fake-agent test harness
- per-repo and per-task agent_kind selection
- per-agent instruction file seeding
- stream ACP tool calls as live GitHub comments
- add DiscordClient trait, config, and publishers
- end-to-end Discord-sourced lifecycle
- serenity-backed runtime behind `discord` feature
- add --config and --data-dir flags for container-friendly paths
- fetch hammurabi.toml from https:// URL
- single ${VAR} expansion funnel across all string fields
- *_file sibling fields for Secret-as-file mounts
- graceful SIGTERM/SIGINT shutdown with ACP subprocess fanout
- per-agent Dockerfiles (base/claude/gemini/codex)
- Kubernetes raw manifests and Helm chart
- container image + helm chart publishing workflows

### Fixes

- use Template struct syntax for knope CreatePullRequest fields
- cfg-gate libc::kill liveness probe for non-Unix builds
