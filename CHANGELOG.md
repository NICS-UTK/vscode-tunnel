# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-12-07

Initial public release of the generic Open OnDemand Batch Connect VS Code Remote Tunnel application.

### Added
- Open OnDemand Batch Connect app launching the official `code tunnel` CLI inside a single-node batch job, with **Open in Desktop IDE** (`vscode://`), **Open in Browser** (`vscode.dev`), and inline **Remote Explorer** manual fallback instructions.
- Pure server-rendered `connection.yml` session card (`view.html.erb`) requiring zero inline JavaScript for strict Content Security Policy (CSP) compatibility, plus post-job failure diagnostics in `completed.md.erb`.
- GitHub and Microsoft (work/school) device-code sign-in orchestration cached in owner-only `~/.vscode/cli-master` (`0700`) across compute nodes, with automatic detection and re-prompting for expired tokens.
- Optional `memory_gb` request (default `8` GB, overridable via `OOD_VSCODE_DEFAULT_MEM_GB`) wired across Slurm (`--mem`), PBS Pro, Torque, and LSF to prevent cgroup OOM kills from language servers.
- Optional `data_dir` scratch/work path selector (pre-populatable via `OOD_VSCODE_DATA_DIR`) redirecting `--server-data-dir`, `--extensions-dir`, CLI sandboxes, and downloaded CLI binaries off `$HOME`.
- Architecture-namespaced CLI binary caching (`cli-bin/x64/code` and `cli-bin/arm64/code`) with fast 15-second connection timeouts for mixed `x86_64` / `aarch64` clusters.
- Quota-safe deterministic tunnel slot reuse (`ood-<user>-2` .. `ood-<user>-9`) for concurrent sessions plus `SIGTERM`/`EXIT` `code tunnel unregister` cleanup for ephemeral fallback tunnels.
- Zero-edit site policy environment variables (`OOD_VSCODE_AUTH_PROVIDERS`, `OOD_VSCODE_DATA_DIR`, `OOD_VSCODE_DEFAULT_MEM_GB`, `OOD_VSCODE_ALLOW_CLI_DOWNLOAD`, `OOD_VSCODE_SLURM_GPU_FLAG`) and `0700` staged session directory permissions.
- Appverse catalog metadata (`appverse.yml`), MIT license, and GitHub Actions validation workflow (YAML, ERB, Bash, ShellCheck `-S info`, and Redcarpet/CSP safety).
