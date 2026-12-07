# VS Code Remote Tunnel

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

## Overview

**VS Code Remote Tunnel** is an [Open OnDemand](https://openondemand.org/) Batch Connect interactive application that launches Microsoft's official [`code tunnel`](https://code.visualstudio.com/docs/remote/tunnels) CLI inside an HPC compute job. Researchers, developers, and students connect directly from their local **Visual Studio Code Desktop IDE** (`vscode://vscode-remote/tunnel+...`) or in a web browser via **[vscode.dev](https://vscode.dev/)** over an outbound encrypted tunnel—without requiring inbound compute-node ports or Open OnDemand reverse-proxy (`node`/`rnode`) configuration.

- Upstream software: [Visual Studio Code Remote Tunnels](https://code.visualstudio.com/docs/remote/tunnels)

### How This App Differs from Existing VS Code / Code Server Apps

Unlike existing Open OnDemand apps that run third-party [`code-server`](https://github.com/coder/code-server) (`OSC/bc_osc_codeserver`, `CSCfi/ood-vscode`) or Azure CycleCloud `code serve-web` (`CycleCloudCommunity/bc_vscode`) behind an HTTP proxy:

1. **Native Desktop IDE Connectivity**: Connects your local VS Code desktop client directly to the compute node with full local keybindings, profiles, and UI responsiveness (alongside a one-click `vscode.dev` browser option and inline Remote Explorer fallback instructions).
2. **Official Microsoft Marketplace Support**: Runs the official VS Code Server backend, enabling extensions restricted from `code-server` (Remote - Tunnels, C/C++, Pylance, GitHub Copilot, Jupyter, CUDA debuggers).
3. **Outbound-Only Networking**: Establishes outbound HTTPS (`443`) connections from the compute node to the tunnel relay, requiring zero open inbound ports on compute nodes.

## Features

- **In-Card Device-Code Orchestration**: Guides first-time users through **GitHub** or **Microsoft** device verification directly inside a pure server-rendered, CSP-compatible Open OnDemand session card, then surfaces **Open in Desktop IDE** and **Open in Browser (`vscode.dev`)** buttons once the tunnel is live.
- **Scratch-Friendly Storage Isolation**: Optional `data_dir` path selector (and `OOD_VSCODE_DATA_DIR` site default) redirects VS Code Server binaries (`--server-data-dir`), extensions (`--extensions-dir`), active CLI sandboxes, and auto-downloaded CLI binaries off `$HOME` into an owner-only `.vscode-tunnel` folder on scratch or work storage—preventing `$HOME` disk/inode quota exhaustion.
- **Persistent Credential Caching & Self-Healing Tokens**: Caches OAuth tokens in owner-only `~/.vscode/cli-master` (`0700`) so subsequent sessions skip login across compute nodes, while automatically detecting expired/revoked tokens and re-prompting seamlessly.
- **Quota-Safe Deterministic Tunnel Slots & Auto-Cleanup**: Reuses bounded slot names (`ood-<user>`, `ood-<user>-2` .. `ood-<user>-9`) across concurrent jobs and automatically unregisters one-off fallback tunnels on job termination (`SIGTERM`/`EXIT`) so Microsoft's 10-tunnel-per-account registration limit is never exhausted.
- **Multi-Scheduler & Heterogeneous Architecture Support**: Emits native core, memory (`memory_gb`), and GPU requests for **Slurm** (`--gpus` or `--gres=gpu`), **PBS Pro**, **Torque**, and **LSF**, and caches auto-downloaded CLI binaries per CPU architecture (`x64` vs. `arm64`) for mixed `x86_64` / Grace Hopper (`aarch64`) clusters sharing `$HOME`.
- **Zero-Edit Site Policy Hooks**: Administrators can restrict authentication providers (for example, hiding Microsoft Entra ID when campus IT blocks OAuth device-code flows), disable runtime CLI downloads, prefill scratch storage, or switch Slurm GPU syntax purely via `/etc/ood/config/ondemand.d/` environment variables.

## Screenshots

![VS Code Remote Tunnel running session card in Open OnDemand](docs/images/session-card.jpg)

## Requirements

### Compute Nodes

- **Outbound HTTPS (`443`) network access** to GitHub/Microsoft authentication and Azure Dev Tunnels relay endpoints (see [VS Code Remote Tunnels network requirements](https://code.visualstudio.com/docs/remote/tunnels#_what-are-the-network-requirements-for-tunnels)).
- **Memory**: At least **8 GB RAM** is recommended when running language servers (Pylance, `clangd`, Rust Analyzer, GitHub Copilot); the launch form defaults `memory_gb` to `8` GB (configurable or clearable to use the cluster default).
- **VS Code CLI (`code`)** available via at least one of:
  - An Lmod / Environment Module (e.g., `module load code` or `vscode`),
  - A central installation on `PATH` or `VSCODE_CLI_PATH`, **or**
  - `curl` and `tar` on the compute node (when `auto_download_cli` is enabled, which downloads the official standalone CLI to `<data_dir_or_home>/cli-bin/<arch>/code`).
- Linux (`x86_64` or `aarch64`/`arm64`) with `bash` 4.0+.

### Open OnDemand

- **Open OnDemand** 3.1+ (the form uses the `path_selector` widget introduced in 3.1).
- **Resource Manager / Scheduler**: Slurm is fully supported. `submit.yml.erb` also emits single-node core, memory, and GPU requests for PBS Pro, Torque, and LSF, though Open OnDemand only auto-populates `auto_accounts` on Slurm and HTCondor clusters. On other schedulers, override those fields as shown in [Site Overrides](#site-overrides-without-editing-the-repository).

### Client Workstation

- **Desktop IDE**: [Visual Studio Code](https://code.visualstudio.com/) with the [Remote - Tunnels](https://marketplace.visualstudio.com/items?itemName=ms-vscode.remote-server) (`ms-vscode.remote-server`) extension installed, signed in with the same GitHub or Microsoft account selected on the launch form.
- **Accounts**: A GitHub account, or a Microsoft **work or school (Entra ID)** account. The VS Code CLI signs in through Microsoft's `organizations` endpoint, so personal Microsoft accounts (`outlook.com`, `hotmail.com`) are not accepted. Note that many universities block OAuth device-code sign-in on institutional Entra ID tenants; use GitHub sign-in (or hide Microsoft via `OOD_VSCODE_AUTH_PROVIDERS=github`) if blocked.
- **Browser Option**: Any modern Chromium-, Firefox-, or Safari-based browser via `https://vscode.dev`.

## Installation

### 1. Clone the repository

Place the app in your Open OnDemand system apps directory (production) or developer sandbox directory:

```bash
# Production system-wide deployment
cd /var/www/ood/apps/sys
git clone https://github.com/NICS-UTK/vscode-tunnel.git vscode-tunnel
cd vscode-tunnel
git checkout v1.0.0
```

For personal sandbox testing (when developer mode is enabled on your OOD account):

```bash
cd ~/ondemand/dev
git clone https://github.com/NICS-UTK/vscode-tunnel.git vscode-tunnel
```

### 2. Verify

No Passenger or PUN restart is required for Batch Connect apps. Open the Open OnDemand dashboard and locate **VS Code Remote Tunnel** under **Interactive Apps > Servers**.

## Configuration

The app runs across sites without editing repository files (`cluster: "*"`, `auto_accounts`, `auto_queues`, no hardcoded site paths). Site-specific policies can be configured through `/etc/ood/config/ondemand.d/` environment variables, job environment variables, or Open OnDemand sub-app overrides.

### `form.yml.erb` Attributes

| Attribute | Widget | Default | Description |
| :--- | :--- | :--- | :--- |
| `cluster` | *(top-level)* | `"*"` | Matches all job-submitting clusters configured in `/etc/ood/config/clusters.d/`. |
| `auto_accounts` | `select` | *(OOD dynamic)* | Scheduler accounts for the user (populated for Slurm and HTCondor clusters only). |
| `auto_queues` | `select` | *(OOD dynamic)* | Queues/partitions on the target cluster. |
| `auth_provider` | `select` | *(first option / cached)* | Identity provider (`"github"` or `"microsoft"`). Automatically hidden when restricted to a single provider via `OOD_VSCODE_AUTH_PROVIDERS`. |
| `working_dir` | `path_selector` | `$HOME` | Project folder opened when connecting to the tunnel. |
| `data_dir` | `path_selector` | `OOD_VSCODE_DATA_DIR` or `""` | Optional scratch/work directory storing VS Code Server binaries, extensions, and CLI cache (in `<data_dir>/.vscode-tunnel`) off `$HOME`. |
| `tunnel_name` | `text_field` | `""` (`ood-<user>`) | Optional custom tunnel name (letters, digits, hyphens; max 20). |
| `vscode_module` | `text_field` | `""` | Optional environment module providing the `code` CLI. |
| `extra_modules` | `text_field` | `""` | Space-separated list of additional modules to load into the session. |
| `auto_download_cli` | `check_box` | `"1"` | Downloads the standalone VS Code CLI when `code` is not on `PATH` (hidden and forced to `"0"` when `OOD_VSCODE_ALLOW_CLI_DOWNLOAD=false`). |
| `bc_num_hours` | `number_field` | `1` | Session walltime in hours. |
| `num_cores` | `number_field` | `2` | CPU cores requested on a single node (`min: 1`, `required: true`). |
| `memory_gb` | `number_field` | `8` (`OOD_VSCODE_DEFAULT_MEM_GB`) | Optional RAM request in GB (leave blank to use the scheduler's default memory allocation). |
| `num_gpus` | `number_field` | `0` | GPUs requested on a single node (`min: 0`, `required: true`). |

### Zero-Edit Site Policy via `ondemand.d` Environment Variables

Administrators can set PUN environment variables in `/etc/ood/config/ondemand.d/vscode-tunnel.env` (and optionally in the cluster `script_wrapper`) without touching repository files:

```ini
# Example /etc/ood/config/ondemand.d/vscode-tunnel.env
OOD_VSCODE_AUTH_PROVIDERS="github"
OOD_VSCODE_DATA_DIR="/scratch/%u"
OOD_VSCODE_DEFAULT_MEM_GB="8"
OOD_VSCODE_ALLOW_CLI_DOWNLOAD="true"
OOD_VSCODE_SLURM_GPU_FLAG="gpus"
```

| Variable | Scope | Default | Description |
| :--- | :--- | :--- | :--- |
| `OOD_VSCODE_AUTH_PROVIDERS` | Dashboard PUN & Job | `github,microsoft` | Comma-separated allowed providers (`github`, `microsoft`). Set to `github` on campuses that disable Microsoft Entra ID device-code OAuth. |
| `OOD_VSCODE_DATA_DIR` | Dashboard PUN | `""` (`$HOME`) | Default value pre-filled into `data_dir` (`%u` expands to the logged-in username, e.g., `/scratch/%u`). |
| `OOD_VSCODE_DEFAULT_MEM_GB` | Dashboard PUN | `8` | Default `memory_gb` on the form. Set to `0`, `none`, or `cluster` to leave blank by default. |
| `OOD_VSCODE_ALLOW_CLI_DOWNLOAD` | Dashboard PUN & Job | `true` | Set to `false` (or `0`) on air-gapped clusters to hide `auto_download_cli` and forbid runtime binary downloads. |
| `OOD_VSCODE_SLURM_GPU_FLAG` | Dashboard PUN | `gpus` | Slurm GPU directive syntax when `num_gpus > 0`: `gpus` emits `--gpus=<N>`, `gres` emits `--gres=gpu:<N>`. |
| `OOD_VSCODE_TUNNEL_PREFIX` | Job | `ood` | Prefix for default tunnel names (`<prefix>-<user>`, sanitized to 20 chars). |
| `VSCODE_CLI_PATH` | Job | *(unset)* | Central directory prepended to `PATH` containing a site-installed `code` CLI binary. |
| `VSCODE_DATA_DIR` | Job | *(unset)* | Job-side fallback for `data_dir` (e.g., `export VSCODE_DATA_DIR="$SCRATCH"` in `script_wrapper`). |
| `VSCODE_CLI_BIN_DIR` | Job | `<base>/cli-bin` | Parent directory where architecture-specific CLI binaries (`<dir>/<x64\|arm64>/code`) are cached. |
| `VSCODE_CLI_MASTER_DIR` | Job | `~/.vscode/cli-master` | Owner-only (`0700`) directory holding the persistent `token.json` (`0600`). |
| `VSCODE_CLI_ACTIVE_DIR` | Job | `<base>/cli-active` | Owner-only (`0700`) parent directory for per-job CLI state and `.heartbeat` files. |
| `VSCODE_SERVER_DATA_DIR` | Job | `<data_dir>/server-data` | Explicit path passed to `--server-data-dir` (defaults to `~/.vscode-server` when `data_dir` is unset). |
| `VSCODE_EXTENSIONS_DIR` | Job | `<data_dir>/extensions` | Explicit path passed to `--extensions-dir` (defaults to `~/.vscode-server/extensions` when `data_dir` is unset). |

Job-side variables can be exported in `/etc/ood/config/clusters.d/<cluster>.yml`:

```yaml
batch_connect:
  basic:
    script_wrapper: |
      export VSCODE_CLI_PATH="/opt/vscode-cli/bin"
      %s
```

### Site Overrides Without Editing the Repository

Open OnDemand also merges YAML files from `/etc/ood/config/apps/<app-directory-name>/` into this app's form as [sub apps](https://osc.github.io/ood-documentation/latest/how-tos/app-development/interactive/sub-apps.html). For example, `/etc/ood/config/apps/vscode-tunnel/mycluster.yml`:

```yaml
cluster: "mycluster"
attributes:
  vscode_module: "vscode"
  auto_download_cli: "0"
```

On PBS Pro, Torque, or LSF clusters where `auto_accounts` is not populated, replace `auto_accounts`/`auto_queues` with `bc_account`/`bc_queue` by overriding the `form:` list in the sub-app file.

## Architecture & Security

### Session Lifecycle & Info Panel

1. **Pre-launch (`info.md.erb`, `template/before.sh.erb`)**: Displays quick-start instructions and the VS Code Server license/relay notice. `before.sh` resolves initial paths on the compute node and seeds `connection.yml` via `conn_params` without altering the shell `umask`.
2. **Directory hardening & CLI discovery (`template/script.sh.erb`)**: Enforces `chmod 0700` on the staged job directory (protecting `connection.yml`, `raw_login.log`, and `tunnel.log`), prepares optional `<data_dir>/.vscode-tunnel` (`0700`), loads requested modules, and locates or downloads the architecture-matched `code` CLI (`x64` / `arm64`) with a 15-second connect timeout.
3. **Quota-safe slot assignment (`template/script.sh.erb`)**: Prunes `~/.vscode/cli-active/*` (or `<data_dir>/.vscode-tunnel/cli-active/*`) sandboxes whose `.heartbeat` is older than 5 minutes. Concurrent jobs reuse bounded deterministic slot names (`ood-<user>-2` .. `ood-<user>-9`), and an `EXIT`/`SIGTERM` trap automatically runs `code tunnel unregister` on overflow or random fallback names so Microsoft's 10-tunnel account limit is preserved.
4. **Authentication & readiness (`template/script.sh.erb`, `view.html.erb`)**: Checks `~/.vscode/cli-master` (`0700`) and surfaces one-time device codes in a pure server-rendered ERB card (zero inline JavaScript, strict-CSP safe). Restores the user's original `umask` before starting `code tunnel` so project files created inside VS Code keep normal group/site permissions.
5. **Post-job diagnostics (`completed.md.erb`)**: Reads the final `tunnel_state` from `connection.yml` to explain storage, module, CLI, authentication, OOM/walltime, or relay errors after a job exits.

### Security & Compliance Considerations (For Site Administrators & CISOs)

- **Cloud Relay Data Path**: All editor traffic is encrypted end-to-end and relayed outbound over HTTPS (`443`) through Microsoft's Azure Dev Tunnels infrastructure. Sites operating regulated enclaves (**HIPAA, ITAR, CUI, or export-controlled clusters**) should review institutional cloud-relay policies before enabling this app on restricted partitions.
- **Credential Storage & Revocation**: To allow seamless job scheduling across different compute-node hostnames, the job exports `VSCODE_CLI_USE_FILE_KEYCHAIN=1` and `VSCODE_CLI_DISABLE_KEYCHAIN_ENCRYPT=1` (upstream release builds otherwise key file obfuscation to `gethostname()`, which provides no secret entropy while breaking multi-node reuse). Tokens are stored mode `0600` inside `0700` `~/.vscode/cli-master`, and staged job directories holding device-code logs are locked to mode `0700`. Users or administrators can revoke cached tokens at any time by deleting `~/.vscode/cli-master` and revoking **Visual Studio Code** / **GitHub** OAuth grants in [GitHub Applications Settings](https://github.com/settings/applications) or [Microsoft My Sign-Ins](https://mysignins.microsoft.com/).
- **Institutional Offboarding**: Because tunnel authentication uses external GitHub or Microsoft Entra ID identities, compute access remains gated by the HPC scheduler and Open OnDemand UNIX account: disabling a departed user's cluster/scheduler account immediately blocks new batch jobs and terminates running jobs regardless of external OAuth tokens.

## Troubleshooting

### Session ended unexpectedly after connecting (Out of Memory)

VS Code Server plus language servers (Pylance, C/C++ IntelliSense, Rust Analyzer, Copilot) typically consume 4–8+ GB of RAM. On clusters that enforce strict per-core cgroup memory limits (such as `DefMemPerCPU=1G` or `2G`), increase **Memory (GB)** on the launch form to `8` or `16`.

### `$HOME` disk or inode quota exceeded

VS Code Server binaries and Marketplace extensions create tens of thousands of small files. Select a scratch or work folder in **VS Code Data & Extensions Directory** (or ask your administrator to set `OOD_VSCODE_DATA_DIR="/scratch/%u"`) so server binaries and extensions live off `$HOME`.

### Desktop "Open in Desktop IDE" button does not open VS Code

If your operating system or browser blocks `vscode://` protocol links:

1. Open VS Code Desktop and ensure the **Remote - Tunnels** (`ms-vscode.remote-server`) extension is installed.
2. Click the **Accounts** icon (bottom-left) &rarr; **Turn on Remote Tunnel Access**, and sign in with the **same GitHub or Microsoft account** used on the session card.
3. Open **Remote Explorer** in the sidebar, switch the dropdown to **Tunnels**, and click your tunnel name (shown on the session card).

### Microsoft sign-in is rejected or blocked by campus IT

Personal Microsoft accounts are not supported by the VS Code CLI's Microsoft provider, and many institutions disable Microsoft Entra ID OAuth device-code flows. Select **GitHub** as the authentication provider instead (administrators can hide the Microsoft option cluster-wide with `OOD_VSCODE_AUTH_PROVIDERS="github"`).

### Slurm GPU submission fails with invalid `--gpus` option

Set `OOD_VSCODE_SLURM_GPU_FLAG="gres"` in `/etc/ood/config/ondemand.d/vscode-tunnel.env` so [`submit.yml.erb`](submit.yml.erb) emits `--gres=gpu:<N>` instead of `--gpus=<N>`.

### Closing VS Code did not stop my batch job

Disconnecting or closing VS Code Desktop leaves the compute job running (allowing background calculations inside VS Code terminals to continue across network drops). Always click **Delete** on the Open OnDemand session card when finished to release allocated CPUs/GPUs.

## Testing

| Environment | OOD Version | Adapter | Status |
| :--- | :--- | :--- | :--- |
| Open OnDemand Container (`open-ondemand-demo`) | 4.2 | `localhost` / Batch Connect | Verified end-to-end (form rendering, CLI download, device-code flow, session card) |
| Multi-Adapter ERB & Redcarpet Matrix | 3.1+ / 4.x | `slurm`, `pbspro`, `torque`, `lsf` | Verified in automated CI |

The repository's GitHub Actions workflow validates YAML schemas, ERB rendering across `ENV` site-policy permutations, Bash syntax, ShellCheck (`-S info`), and connection-view Redcarpet/CSP safety on every push.

To verify a new deployment:

1. Launch **VS Code Remote Tunnel** from the Open OnDemand dashboard with default settings (`2` CPU cores, `8` GB RAM, `0` GPUs).
2. Complete the one-time **GitHub** (or **Microsoft**) device verification on the session card.
3. Confirm the card transitions to **VS Code Tunnel Ready** and that **Open in Desktop IDE** (or **Open in Browser**) opens the requested working directory on the compute node.
4. End the session and launch another session to confirm the cached sign-in in `~/.vscode/cli-master` is reused without prompting for a new device code.

## Known Limitations

- **Single-node execution**: Each tunnel session runs on a single compute node (`nodes=1`).
- **Outbound internet requirement**: Compute nodes must allow outbound HTTPS (`443`) to GitHub/Microsoft sign-in endpoints and the Dev Tunnels relay; nodes without internet access (or an HTTPS proxy) cannot register tunnels.
- **Data path and license**: Editor traffic is relayed through Microsoft's Dev Tunnels service, and launching the app accepts the [VS Code Server license terms](https://aka.ms/vscode-server-license) on the user's behalf.
- **Non-Slurm schedulers**: `auto_accounts` is only populated automatically on Slurm and HTCondor clusters; see [Site Overrides](#site-overrides-without-editing-the-repository).
- **20-character tunnel name limit**: Longer names are sanitized and truncated automatically.
- **Service limits**: Microsoft enforces a per-account cap on registered tunnels (typically 10); deterministic slot reuse and automatic fallback deregistration keep normal usage well within this cap.

## Contributing

Contributions are welcome:

1. Fork this repository (<https://github.com/NICS-UTK/vscode-tunnel/fork>).
2. Create a feature branch (`git checkout -b feature/my-improvement`).
3. Commit your changes and open a pull request.

For bug reports or feature requests, please [open an issue](https://github.com/NICS-UTK/vscode-tunnel/issues).

This app is contributed to the [Open OnDemand Appverse](https://openondemand.connectci.org/affinity-groups/ood-appverse).

## References

- [Visual Studio Code Remote Tunnels](https://code.visualstudio.com/docs/remote/tunnels) — official documentation for the `code tunnel` CLI
- [Open OnDemand](https://openondemand.org/) — HPC web portal framework

### Software Installation

Administrators who wish to deploy a central standalone `code` CLI binary on a shared filesystem (so compute nodes do not download per-user copies) can install it with:

```bash
# Use os=cli-alpine-x64 for x86_64 or os=cli-alpine-arm64 for ARM64
mkdir -p /opt/vscode-cli/bin
curl -fsSL -o /tmp/vscode_cli.tar.gz \
  "https://code.visualstudio.com/sha/download?build=stable&os=cli-alpine-x64"
tar -xzf /tmp/vscode_cli.tar.gz -C /opt/vscode-cli/bin
chmod 0755 /opt/vscode-cli/bin/code
rm -f /tmp/vscode_cli.tar.gz
```

Expose `/opt/vscode-cli/bin` via an Lmod modulefile or set `VSCODE_CLI_PATH="/opt/vscode-cli/bin"`.

## License

Released under the [MIT License](LICENSE).

*Visual Studio Code and Microsoft are trademarks of Microsoft Corporation. GitHub is a trademark of GitHub, Inc.*
