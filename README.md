# Tau Agent Isolation Environment

Per-project isolation for the [Tau coding agent](https://github.com/huggingface/tau) and the official [Codex CLI](https://github.com/openai/codex) using [microsandbox](https://github.com/superradcompany/microsandbox) microVMs.

Each project runs in its own hardware-isolated microVM. The microVM has persistent home, session, and log volumes. Installed tools, sandbox-only Tau config, and shell customizations survive across runs. Tau sessions and diagnostics stay isolated per project.

The launcher synchronizes host Tau config into the sandbox at every start. The host files are never modified. Each sandbox keeps its own `credentials.json` inside the persistent project volume. The host `~/.tau/credentials.json` is never mounted. The host helper `tau-login-openai PROJECT_PATH` runs the Codex login on the host and writes the credential into the project volume. API credentials configured as [protected project secrets](#protected-project-secrets) reach the guest only as placeholders. The runtime substitutes the real values only for explicitly allowed destinations.

## The Problem

AI coding agents execute arbitrary shell commands, read files, and install packages. Running them directly on the host means:

- An agent on `project-a` can read secrets from `project-b`.
- A compromised npm package can access SSH keys, dotfiles, and every project on the machine.
- Sessions, installed tools, and config are lost every time the sandbox exits.

This project solves all three problems with a microVM-per-project model. Persistent named volumes back the model. Containers share the host kernel. Every Tau session here runs inside a hardware-isolated microVM with its own kernel and network stack.

## Quick Start

```bash
git clone https://github.com/naripok/tau-sandbox.git ~/tau-sandbox
cd ~/tau-sandbox && ./install.sh
```

The setup requires the [microsandbox](https://docs.microsandbox.dev/quickstart) CLI (`msb`). podman is only for image builds.

Add the printed alias to your `~/.bashrc` or `~/.zshrc`. Then use it from any project:

```bash
cd ~/Projects/my-project
tau-sandbox tau -p "Review this codebase"   # run tau in one-shot mode
tau-sandbox tau                             # start the Tau TUI
tau-sandbox codex login --device-auth        # independent Codex login
tau-sandbox codex                           # start Codex in the same project VM environment
tau-sandbox bash                            # interactive shell
tau-sandbox npm test                        # any command inside
tau-sandbox --reset                         # wipe per-project persistent state
```

The first run of `tau-sandbox` builds the Arch Linux image. It loads the image into the microsandbox cache. Subsequent runs boot in less than a second.

## Per-Project System Dependencies

The sandbox image ships with a fixed set of tools: Python, uv, Node.js, git, gh (github-cli), gcc, and more. If your project needs additional system-level packages (CMake, libffi, ffmpeg), declare them in a `.tau-packages` file in the project root:

```
# Build tools
cmake
pkgconf

# Cryptography
libffi
```

**How it works:**

1. Create `.tau-packages` in your project root. Use one Arch package per line. `#` starts a comment.
2. On the next `tau-sandbox` run, the launcher finds the file. Then it prompts you to approve the packages.
3. On approval, the launcher builds a per-project image with those packages. The launcher loads the image into the microsandbox cache.
4. The image name includes hashes of `.tau-packages` and of the sandbox base inputs (`Containerfile` and `config/`). Changes to the packages or the base, for example Tau upgrades, trigger a new approval and rebuild.

Projects without `.tau-packages` use the shared base image. No extra rebuild is needed.

**Security:** Every change to `.tau-packages` requires explicit user approval before the launcher rebuilds the image. The agent can write `.tau-packages` but cannot bypass the approval gate. Non-interactive mode (pipes, CI) refuses to rebuild without approval.

The same gate covers base updates. Per-project images embed a hash of the base inputs. A base rebuild invalidates these images. The next interactive run asks for approval again.

Rebuilds prune superseded images of the current package content from the microsandbox cache. Images of other package contents, for example same-image-name projects or earlier `.tau-packages` contents, are kept.

**Override:** Set `TAU_IMAGE=my-image-ref` to bypass `.tau-packages` and automatic image management. Use a specific image. Load it yourself, for example with `make build`.

## Updating

The image is the upgrade vehicle. System packages install at image build time, and the pinned Tau build compiles into the same image. After pulling sandbox changes that touch the `Containerfile` or `config/`, rebuild and load the shared base image:

```bash
make build   # podman build --no-cache + msb load
```

A rebuild also refreshes every component that supplies TLS trust anchors: the system `ca-certificates` bundle, `nss` (used by Chromium), Node.js, and the trust roots compiled into the image's `uv` binary. The image pins tau's `certifi` dependency to a patched floor (currently `>=2026.10.19`, which rejects the compromised eMudhra intermediate CA certificates disclosed in October 2026), so tau's bundled CA bundle is patched on every fresh build. The image also configures pip globally (`/etc/pip.conf`) to verify against the system CA bundle, because pip's vendored bundle lags trust-store updates and still trusted the compromised intermediates at the time of that disclosure.

The launcher rebuilds the image only when the image reference is missing from the microsandbox cache. An existing image stays until you rebuild it. Projects with `.tau-packages` are the exception: their image names embed a hash of the base inputs, so an updated base triggers the approval-gated rebuild on the next run.

## Codex

The image installs official `@openai/codex@0.180.0` under `/opt/codex`, including its architecture-specific optional native package and resources. The thin `codex` launcher forwards all arguments unchanged; `run.sh` remains command-agnostic.

```bash
tau-sandbox codex login --device-auth
tau-sandbox codex
tau-sandbox codex exec "Review this codebase"
tau-sandbox codex --sandbox read-only --ask-for-approval on-request
```

Device authentication prints a URL and code to use in your host browser, avoiding an inbound guest callback. This documents the supported upstream login flow, not a completed authentication smoke test. Codex authentication and API requests through protected-secret substitution, including TLS trust and Responses WebSocket compatibility with the runtime proxy, have not yet been smoke-tested. Enable device-code login in your ChatGPT account security settings if required. Codex stores its own `~/.codex/auth.json` in the persistent project home (file credential storage by default), independently of Tau's `~/.tau/credentials.json`. `tau-login-openai` logs **Tau** in, not Codex. Host user Codex config is sourced from `~/.codex`; `TAU_CODEX_CONFIG_DIR` overrides this source. Project config is discovered directly in `/workspace` by Codex and is not copied into the sandbox home. The launcher snapshots supported resources with symlinks dereferenced. It imports the host `config.toml` into writable `~/.codex` and applies host updates or removal while the guest file still matches the last import. Once the guest file changes, it takes precedence over later host changes and persists across restarts. To import the current host file again, move the guest file aside before restarting. Host copies of `AGENTS.md`, `AGENTS.override.md`, `instructions.md`, `skills`, `rules`, `prompts`, and `agents` are refreshed on startup, including removals. Resources created only in the sandbox persist. Host Codex credentials, sessions, history, and other runtime state are never copied. Paths inside configuration must be valid inside the sandbox. Reset deletes both agents' local state.

The image enables `features.daemon_auto_start` for Codex's background app-server. After signing in to Codex with ChatGPT, run `codex remote-control start` inside a running sandbox, then select the sandbox in the Codex app. Keep the sandbox running while connected. Run `codex remote-control stop` to stop the server.

Tau and Codex are mutually trusted and run as the same UID in one project home. **Either can read or modify the other's credentials, sessions, and config.** Separate authentication formats do not isolate these agents from one another. The isolation boundary is between projects and the host, not between agents in a project.

`/etc/codex/config.toml` supplies low-precedence defaults: `sandbox_mode = "danger-full-access"`, `approval_policy = "never"`, `cli_auth_credentials_store = "file"`, and `check_for_update_on_startup = false`. The microVM supplies the outer sandbox; these defaults avoid requiring nested Linux sandbox support. Codex user/project config, profiles, and explicit CLI choices override them normally. Selecting only a sandbox mode leaves the approval default unchanged; set both when desired. An explicitly selected inner sandbox may fail if the VM lacks its required kernel facilities. The wrapper never injects a bypass flag or overrides your choices. These defaults do not relax VM mounts, guest UID, or network policy.

The default capability set is native shell/file work, multi-agent tasks, and your own skills:

- `shell_tool`, `unified_exec`, and `multi_agent` stay enabled. Codex is not Tau's four-tool API: it uses shell execution/read primitives and `apply_patch` for file work, plus task-agent equivalents such as `spawn_agent`, `send_input`, `wait`, and `close_agent`. Exact tool exposure depends on the selected model and Codex runtime. In particular, model-advertised `clock` (and experimental `send_message_to_user_async`/`test_sync_tool`, if advertised) can register independently of feature switches; this release has no separate supported disable setting for those model-only paths. The plan tool already defaults off. MCP resource tools require configured servers or an opted-in code-mode-only runtime.
- Web search is `disabled`. Apps/connectors, plugins (including remote discovery/sharing), browser/computer use, image generation/viewing, remote skill search, automatic skill MCP dependency installation, tool suggestions, structured user-input tools (`tools.experimental_request_user_input.enabled = false`), sleep, goals, hooks, workspace dependencies, and memories default off. Analytics, feedback uploads, and OTEL log/trace/metrics exporters default off. The removed `personality` flag is not configured; desktop-only UI flags and unrelated runtime/protocol flags retain upstream defaults.
- `skills.bundled.enabled = false` excludes **System-scope** skills, including the embedded skills installed under `~/.codex/skills/.system`. Your host `~/.agents/skills` is already mounted read-only at `/home/tau/.agents/skills`, a native Codex user-skill discovery path. Project `.agents/skills` and project-home `~/.codex/skills` also remain available; Tau-only `~/.tau/skills` is not a Codex discovery root. Existing cached bundled skills are excluded rather than deleted.

These are ordinary low-precedence defaults, **not** administrator feature restrictions or a strict tool allowlist. Shell commands can still access the network and installed utilities (including `browser`); the outer VM network/mount policy is unchanged. Upstream internal/runtime features remain enabled where needed. No MCP servers are preconfigured; projects may configure their own. To opt in, add only the desired settings to a **trusted** project's `.codex/config.toml`, for example:

```toml
web_search = "live"

[features]
apps = true
plugins = true

[skills.bundled]
enabled = true
```

Other opt-ins use the corresponding keys in `config/codex-config.toml`. No managed requirements prevent them. Rebuild the image to apply changed system defaults.

Sandbox context is installed as managed **additive** `additional_developer_instructions` in `/etc/codex/requirements.toml`. It stays separate from built-in model instructions and user developer instructions; normal `AGENTS.md` discovery is preserved and no project instructions file is written. Unlike Tau's runtime-mounted reference, Codex's copy is generated at image build time: rebuild after context changes.

Version updates: change `CODEX_VERSION` in `Containerfile`, verify the official npm package layout and the matching release's configuration/instruction semantics, update tests, then run `make build`. Startup update checks are disabled by default; use image rebuilds rather than `codex update`. Verified against [rust-v0.180.0](https://github.com/openai/codex/releases/tag/rust-v0.180.0): [config layering](https://github.com/openai/codex/blob/rust-v0.180.0/codex-rs/config/src/loader/README.md), [requirements schema](https://github.com/openai/codex/blob/rust-v0.180.0/codex-rs/config/src/config_requirements.rs), [separate managed developer context](https://github.com/openai/codex/blob/rust-v0.180.0/codex-rs/core/src/context/world_state/managed_developer_instructions.rs), [feature registry](https://github.com/openai/codex/blob/rust-v0.180.0/codex-rs/features/src/lib.rs), [bundled skill config](https://github.com/openai/codex/blob/rust-v0.180.0/codex-rs/config/src/skills_config.rs), and [system-skill filtering](https://github.com/openai/codex/blob/rust-v0.180.0/codex-rs/ext/skills/src/host_service.rs).

## Browser

The image includes a headless Chromium and a matching `browser` CLI. The CLI speaks the Chrome DevTools Protocol directly: it is a single zero-dependency script (`config/browser.mjs`, installed as `/usr/local/bin/browser`) with no npm or Python packages behind it.

The first command starts Chromium as a detached daemon. Each invocation connects, runs, and disconnects. The DevTools endpoint stays bound to `127.0.0.1` inside the VM. Cookies persist across sandbox runs in `~/.local/state/browser/profile` (the per-project home volume), so logged-in sessions survive restarts. A profile lock left by a previous VM instance is cleared at launch. At startup, the sandbox synchronizes microsandbox's runtime TLS CA into the user's NSS database so Chromium retains certificate verification while using the runtime's network proxy.

Chromium verifies server certificates with its built-in verifier and blocks revoked or compromised CA certificates through the CRLSet component, which the browser refreshes online shortly after start. A page loaded in the seconds before the first CRLSet refresh of a browser session is verified against the CRLSet from the previous session. Verifications outside the browser use the system CA bundle or, for tau, the pinned `certifi` floor, so a stale CRLSet does not affect them.

```bash
browser open https://example.com   # navigate, print title and URL
browser outline                    # numbered visible interactive elements
browser fill 0 "search terms"      # type into element 0
browser click 1                    # click element 1 (real mouse events)
browser press Enter
browser text                       # page text content
browser screenshot /workspace/page.png
browser eval "document.title"      # run JS in the page
browser close                      # stop the daemon
```

`browser --help` lists every command and flag. Click and fill targets come from the last `outline` run. Sites with bot detection — search engines especially — may challenge automated browsers; the tool reports whatever the page serves.

The browser runs inside the VM like any other guest process: no inbound ports, and the same network policy as the agent. Chromium ships in the base image (`chromium`, `ttf-liberation`); a per-project image built through `.tau-packages` inherits both.

## Protected Project Secrets

API credentials can reach a sandbox without their real values ever entering the guest. When a launch directory belongs to a projects root, the launcher looks for a paired `secrets.env` / `secrets.yaml` in a hidden host-only directory. The launcher sources the values into the runtime's environment. The launcher hands the policy file to the microsandbox runtime unmodified via `msb run --secret-conf`. The guest receives only placeholders. The runtime substitutes real values only for the destinations and request locations that each secret's policy allows.

### Mapping: launch directory → secret location

`TAU_PROJECTS_DIR` selects the projects root:

- Unset. The default is `${HOME}/Projects`. When the default root is absent or not usable, the launcher disables project-secret discovery.
- Explicitly set. An explicitly empty value is invalid. A relative value resolves from the launch directory. An explicit root that is dangling, a non-directory, unreadable, or unsearchable fails the launch.

A launch directory that is a proper descendant of the physical projects root maps to a hidden directory under your home. The launcher prefixes the first relative component with a dot:

| Launch directory | Secret directory |
| --- | --- |
| `$HOME/Projects/megali` | `$HOME/.megali` |
| `$HOME/Projects/megali/main` | `$HOME/.megali/main` |
| `$HOME/Projects/megali/main/api` | `$HOME/.megali/main/api` |

The mapping is exact. Nested launches never inherit the parent's secrets. Configurations never merge. Launching from the projects root itself, or from a directory outside it, selects no project secrets.

The secret directory must stay outside the projects root. The launcher rejects a mapped directory that physically resolves inside the projects root. This prevents a symlink escape. Secret sources can never live on mounted project data.

### Paired sources: `secrets.env` and `secrets.yaml`

Project secrets live in exactly two files in the mapped directory. `secrets.env` holds the values. `secrets.yaml` holds the policy. Both files must be present and readable, or both absent. An incomplete pair fails the launch.

The launcher sources `secrets.env` as shell. Like `.env`, it is trusted host config. Plain `NAME=VALUE` or `export NAME=VALUE` assignments are allowed. Shell quoting is allowed. The launcher exports every assigned name into the runtime's environment after it sources `TAU_ENV_FILE`. Secret values win over same-named ordinary assignments.

`secrets.yaml` uses the microsandbox runtime's native `--secret-conf` format. The launcher passes the file to the runtime unmodified. The launcher never parses, validates, or rewrites it. The `msb` runtime reports policy errors at launch.

Example `$HOME/.megali/secrets.env`:

```bash
OPENAI_API_KEY=sk-proj-REPLACE-WITH-REAL-KEY
STRIPE_API_KEY=sk-test-REPLACE-WITH-REAL-KEY
```

Example `$HOME/.megali/secrets.yaml`:

```yaml
OPENAI_API_KEY:
  value: "${OPENAI_API_KEY}"
  allow:
    - api.openai.com
  inject:
    - headers
STRIPE_API_KEY:
  value: "${STRIPE_API_KEY}"
  allow:
    - api.stripe.com
    - "*.stripe.com"
```

Each `value:` references the same-named variable from `secrets.env`. The runtime resolves the reference from its inherited environment. The runtime never forwards the value to the guest.

#### Reserved names

A declared secret name must not be one of the shell- and runtime-critical names (`HOME`, `SHELL`, `TERM`, `COLORTERM`, `USER`, `LOGNAME`, `PATH`, `IFS`, `PWD`, `OLDPWD`, `SHLVL`, `BASH_ENV`, `ENV`, `LD_PRELOAD`, `LD_LIBRARY_PATH`, `PYTHONHOME`, `PYTHONPATH`, `NODE_OPTIONS`) or begin with `BASH` or `TAU_`. The launcher rejects a reserved name before the sandbox is created.

### Runtime requirements

Protected project secrets need an `msb` runtime that supports `run --secret-conf`. A runtime without this flag fails on the unknown flag. The launcher does not detect the runtime version. Launching without a present pair never touches the secret machinery.

### Placeholders and substitution

For each active secret, the guest environment contains a runtime-generated placeholder of the form `$MSB_<NAME>`. The placeholder is never the real value. `env` shows the placeholder.

The sandbox runtime substitutes the real value only for HTTP(S) requests. The destination and the request location (header, basic-auth credential, or query parameter) of the request must be in the secret's policy. DNS observation, TLS identity, HTTP authority, and violation handling match the runtime's documented contract.

Allowing a destination for a secret never grants network access. The destination allowlist does not expand the sandbox network policy. `TAU_LAN_HOSTS` remains the only private-network exception.

### Interaction with env-file forwarding

`TAU_ENV_FILE` remains trusted executable host config. When a name is declared both in the env file and as a project secret, the launcher suppresses the ordinary value from raw forwarding. Source order does not matter. The protected source supplies the guest variable.

## How It Works

```
Host                              Sandbox (microVM)
─────────────────                 ─────────────────
~/Projects/my-project/   ───────► /workspace                  (read-write)
~/.tau/*                 ───────► /etc/tau-sandbox/bootstrap/tau/* (read-only)
                                      │ first project run
                                      ▼
msb home volume          ───────► /home/tau                  (includes rw .tau copy)
~/.agents/               ───────► /home/tau/.agents          (read-only, optional)
msb sessions volume      ───────► /var/lib/tau-sandbox/sessions (linked from ~/.tau)
msb logs volume          ───────► /var/lib/tau-sandbox/logs  (linked from ~/.tau)
(home volume state)      ───────► ~/.tau/credentials.json    (project-local rw)
(home volume state)      ───────► ~/.tau/trust.json          (read-write, isolated)
~/.megali/secrets.{env,yaml} ──► --secret-conf → msb (never mounted; guest sees $MSB_* placeholders)

podman image → msb run → boot microVM → entrypoint → tau wrapper → Tau
```

- **One project, one sandbox, isolated state.** Each project gets separate home, session, and diagnostic-log volumes. The resolved path of the project keys the volumes.
- **Ephemeral microVM.** The VM boots with a disposable writable root overlay. `/tmp` is a separate tmpfs. Both are discarded afterwards. Microsandbox has no container-style `--read-only` rootfs switch. The image runs unprivileged instead. The image has no setuid/setgid binaries. The disposable overlay contains root writes.
- **Hardware isolation.** The guest has its own kernel. The host is reachable only through explicit mounts. The host enforces the mounts.
- **Writable project config synchronized from the host.** The entrypoint mounts existing top-level `~/.tau` entries read-only at a bootstrap path. The entrypoint refreshes them into the persistent project home on every start. Tau can atomically update providers, model choices, thinking effort, and other local config during a run. These updates do not change the host. Host-managed entries return to the host version on restart. `~/.agents` remains read-only. `credentials.json` stays project-local in the persistent home. Rotated OAuth tokens remain valid inside the project volume.
- **Isolated sessions, logs, and trust.** Tau config, history, diagnostics, and project trust decisions persist per project. They do not modify host state.
- **Transparent pair-coding.** The project directory is a bind mount. Your host editor and the sandbox agent see the same files at the same time.
- **Protected project secrets never enter the guest.** The paired sources stay host-only. The launcher hands the runtime the policy file. The guest sees only `$MSB_<NAME>` placeholders. The runtime substitutes real values for policy-allowed requests.

## Architecture

| Component | Description |
| --- | --- |
| `Containerfile` | Arch Linux image with Python, uv, Node.js, tau, and the entrypoint |
| `config/entrypoint.sh` | Synchronizes host config and initializes the persistent sandbox home |
| `config/tau-wrapper.py` | Injects the invariant sandbox context for Tau |
| `config/codex-wrapper.py` | Forwards arguments to the image-pinned official Codex package |
| `config/codex-config.toml` | Overridable Codex system defaults; context is generated separately as managed requirements |
| `config/.bashrc` | Shell prompt, aliases, and persistent PATH config |
| `config/APPEND_SYSTEM.md` | Immutable agent environment reference |
| `run.sh` | Launch script — makes sure the image is present, mounts project and state, boots the VM |
| `install.sh` | Prerequisite checks, image build/load, and alias setup |
| `Makefile` | Convenience targets (`build`, `shell`, `tau`, `clean`, `reset`) |
| `tests/` | Pytest suite for build, filesystem, persistence, and integration |

## Agent Environment Awareness

The sandboxed agent knows it is in a microVM. It also knows exactly what it can and cannot do. The system prompt injection tells the agent this explicitly. Nothing is guessed or inferred.

`run.sh` mounts `config/APPEND_SYSTEM.md` read-only at `/etc/tau-sandbox/APPEND_SYSTEM.md`. The image's `tau` wrapper always prepends `--append-system-prompt` with that path. Project or user prompt files cannot shadow the sandbox reference. Host defaults are never overwritten.

Additional explicit `--append-system-prompt` options are combined in command-line order. Tau treats an explicit append input as higher precedence. Automatic user/project `APPEND_SYSTEM.md` discovery is suppressed. When you need another append file, pass it explicitly. The image also contains a fallback copy for direct image use.

## Configuration

All config is controlled via environment variables:

| Variable | Default | Description |
| --- | --- | --- |
| `TAU_IMAGE` | `tau-agent-isolated` | Full image reference used by msb. Bypasses `.tau-packages` and automatic build/load. |
| `TAU_CODEX_CONFIG_DIR` | `~/.codex` | Source for host Codex configuration imports and resource refreshes. |
| `TAU_CONFIG_DIR` | `~/.tau` | Host user Tau config refreshed at each start. `credentials.json` stays project-local. |
| `TAU_AGENTS_DIR` | `~/.agents` | Host `.agents` resources, mounted read-only at `/home/tau/.agents` |
| `TAU_ENV_FILE` | `~/.env` | Env file whose variables are forwarded into the sandbox |
| `TAU_PROJECTS_DIR` | `${HOME}/Projects` | Projects root for protected project-secret discovery. An explicitly empty value is invalid. A relative value resolves from the launch directory. |
| `TAU_CPUS` | `4` | Virtual CPUs for the sandbox |
| `TAU_MEM` | `8G` | Memory for the sandbox |
| `TAU_PIDS` | `8192` | Process (nproc) limit inside the sandbox |
| `TAU_LAN_HOSTS` | *(none)* | Comma-separated exact-IP LAN hosts allowed egress. When empty, all private addresses stay blocked. |

### Project-local config

The launcher syncs host user config from `~/.tau` and `~/.codex`, with explicit source overrides through `TAU_CONFIG_DIR` and `TAU_CODEX_CONFIG_DIR`. Project `.tau` and `.codex` directories remain in `/workspace` for native harness discovery; the launcher does not search ancestor directories or copy project config into the sandbox home. Config above the mounted project and symlink targets outside the available mounts are inaccessible unless supplied separately.

### Environment Variables

Variables defined in `~/.env` (or the path set by `TAU_ENV_FILE`) are automatically forwarded into the sandbox as real guest values. This suits ordinary config — feature flags, defaults, mirrors:

```
PIP_DEFAULT_TIMEOUT=60
UV_CONCURRENT_DOWNLOADS=4
```

> **Warning:** raw forwarding is the wrong tool for API keys you intend to protect. A raw-forwarded value is real plaintext inside the guest. Any command the guest runs can read it. Declare such credentials as [protected project secrets](#protected-project-secrets) instead. They reach the guest only as placeholders.

A name that is also declared as a project secret is suppressed from raw forwarding. The protected source supplies the guest variable. `TAU_ENV_FILE` itself remains trusted executable host config.

### Network Access

The launcher uses microsandbox's `public` network profile. Private-network addresses are blocked except for exact hosts listed in `TAU_LAN_HOSTS` (comma-separated IP addresses or hostnames, empty by default):

```bash
TAU_LAN_HOSTS=192.168.1.100 tau-sandbox tau
```

Each listed address is reachable on any port or protocol. All other private-network addresses remain blocked. No guest ports are published, so inbound connections to the sandbox are not possible.

Allowing a destination in a secret's policy never grants network access. Secret destinations do not expand the sandbox network policy. `TAU_LAN_HOSTS` remains the only private-network exception.

### Sandbox Environment Variables

In addition to forwarded host variables, the entrypoint sets sandbox-specific defaults on every boot:

| Variable | Description |
| --- | --- |
| `TAU_NO_UPDATE_CHECK` | Skips Tau's online version check (the image is the update vehicle) |

### Sandbox Filesystem

| Path | Source | Permissions |
| --- | --- | --- |
| `/workspace` | Current directory | Read-write |
| `/home/tau/.tau/*` | Per-project home volume | Read-write |
| `/etc/tau-sandbox/bootstrap/tau/*` | Existing host `~/.tau` entries | Read-only |
| `/home/tau/.tau/credentials.json` | Per-project home volume | Read-write |
| `/home/tau/.codex/` | Writable Codex config with persistent guest settings, auth, and sessions | Read-write |
| `/home/tau/.tau/sessions/` | Link to per-project volume | Read-write |
| `/home/tau/.tau/logs/` | Link to per-project volume | Read-write |
| `/var/lib/tau-sandbox/sessions/` | Sessions volume backing path | Read-write |
| `/var/lib/tau-sandbox/logs/` | Logs volume backing path | Read-write |
| `/home/tau/.tau/trust.json` | Per-project home volume | Read-write |
| `/home/tau/.agents/` | Host `~/.agents/` (if present) | Read-only |
| `/home/tau` | Per-project home volume | Read-write |
| `/home/tau/.local/` | User-level package installs | Read-write |
| `/tmp` | Per-run tmpfs | Read-write |

The `/workspace` mount uses `host-perms=mirror`. Files and directories created or chmod'd inside the sandbox keep their rwx bits on the host inode. Scripts stay executable. Git's exec-bit tracking stays consistent. Only ordinary rwx bits are mirrored. Ownership, file type, and setuid/setgid are not mirrored. An owner-access floor always applies.

Other exports keep the sandbox's default private metadata policy. Under this policy, guest-created files appear on the host as owner-only (`600`/`700`).

Project-secret sources (`~/.<project>/secrets.env` and `secrets.yaml`) are never mounted, copied, snapshotted, or built into the image. They stay host-only. Only the policy path reaches the runtime.

### Host Config and Isolated State

`run.sh` copies existing regular top-level host `~/.tau` files and directories into a temporary host-side snapshot. The snapshot excludes credentials, sessions, logs, trust-store files, and internal synchronization metadata. `run.sh` dereferences symlinks at every depth while the host paths are available. Linked skills, extensions, themes, prompts, and other config become ordinary snapshot files and directories. Dangling links cause startup to fail. They do not silently install broken resources.

Snapshot entries are mounted individually and read-only under `/etc/tau-sandbox/bootstrap/tau`. On every start, the entrypoint replaces host-managed project copies with the current host versions. The entrypoint also removes resources deleted from the host. Config created only inside the sandbox remains persistent. Sandbox edits to host-managed config are writable during a run. The next start replaces them from the host.

This separate source and destination layout is required for Tau's atomic config writes. Tau writes a sibling temporary file and renames it over files such as `providers.json`. A file bind mount is itself a mount point. Linux rejects the replacement with `EBUSY`. The project-local copy is on one writable filesystem, so atomic replacement works. Model, provider, scoped-model, and thinking-effort changes persist normally.

`credentials.json` is a plain file in the persistent home volume. Tau updates it with its stock atomic writer. A reader sees either the old or the new complete credential, never a partial file. The host file is never mounted.

#### Logging in

The guest cannot open a browser or receive the OAuth redirect. Run the host helper once per project:

```bash
tau-login-openai ~/Projects/my-project
```

The helper opens the Codex authorization flow in your host browser. On a headless host, or when the callback port is busy, it prints the authorization URL and accepts a pasted redirect URL. The helper writes `/home/tau/.tau/credentials.json` inside the project volume. Every sandbox for that project loads the same credential. `install.sh` links the helper to `~/.local/bin`. One login per project is enough; the credential persists until `./run.sh --reset` removes the volume.

The pinned Tau fork carries a cross-process OAuth refresh lock. Two sandboxes sharing one project volume spend a rotating refresh token at most once.

Microsandbox creates nested mount targets as root before launching the configured user. The launcher mounts the isolated session/log volumes at backing paths outside `/home/tau`. A new persistent `~/.tau` stays owned by UID 1000. The entrypoint creates links at Tau's normal paths. Mount setup cannot create an unwritable `~/.tau` before startup synchronization. Existing non-empty session or log directories from the earlier layout are merged into the named volumes. The merge does not overwrite canonical volume data.

Host sessions and logs are excluded and replaced by per-project named volumes. Trust-store files live in the per-project home. Tau needs a writable lock and atomic updates for them. Host trust paths do not match the guest's canonical `/workspace` path. `~/.agents` remains mounted read-only.

## Security Model

| Threat | Mitigation |
| --- | --- |
| Agent reads other projects | Only the current directory is mounted as `/workspace` |
| Agent modifies host Tau config | Tau config is exposed through read-only dereferenced snapshots. `.agents` is read-only. Writable config is project-local. `credentials.json` is project-local too; login runs on the host via `tau-login-openai`. |
| Agent modifies host history/trust | Sessions, diagnostic logs, and trust decisions use isolated per-project state |
| Agent escapes to host filesystem | Hardware-isolated microVM. Mounts are brokered host-side with path containment and identity virtualization. |
| Agent escalates to root in guest | Runs as unprivileged `tau` (UID 1000). Uses the `restricted` profile. Has no setuid/setgid image binaries. |
| Agent modifies the image rootfs | Root writes are permission-limited. The writable overlay is discarded after every run. `/tmp` is a separate tmpfs. |
| Network exfiltration | Public internet, gateway DNS, and hosts listed in `TAU_LAN_HOSTS` are allowed for egress. Other private addresses and all unpublished inbound traffic are denied. |
| Persistent volume as attack vector | The volume is microsandbox-managed, not a host bind mount. Intra-project persistence of malicious files is possible but contained. |
| Secrets leak through images | Credentials are never baked into the image. Protected project secrets reach the guest only as runtime placeholders. |
| Agent reads protected API keys | Project secrets appear in the guest only as `$MSB_<NAME>` placeholders. The runtime substitutes real values only for the policy-allowed destinations and request locations of each secret. |

## Reset

```bash
./run.sh --reset
```

This removes the project's home, session, and log volumes. Installed tools, isolated history, custom `.bashrc` edits, the project credential, and other per-project state are removed. Host `~/.tau` and `~/.agents` remain.

`--reset` bypasses secret discovery entirely. It removes the volumes without reading or validating the project-secret sources. Invalid secrets never block a reset.

## Testing

```bash
uv run pytest tests/
```

The test suite covers:

- **Unit tests** — script existence and syntax, Containerfile directives, Makefile targets, config files, run.sh flag generation, package-approval flow.
- **Integration tests** — image build/load, filesystem layout, host-config synchronization, atomic provider writes, project-local credential writes, isolated sessions/logs, persistence, and volume isolation.
- **Security tests** — security flags, mount allowlist, dangerous-character rejection.
- **Project-secret tests** — exact-directory mapping, paired-source sanity checks and reserved names, placeholder injection, and forwarding precedence.

An optional account-free test exercises the actual pinned CLI's app-server JSON-RPC `config/read`, `configRequirements/read`, and `skills/list`, plus evaluated `features list`. It checks system defaults, user/CLI precedence, trusted project opt-in, own-skill discovery under `HOME/.agents/skills`, bundled-skill exclusion/re-enablement, structured user-input defaults/project opt-in, and separately loaded managed instructions. The user-input setting is checked through raw config layers and effective origins because the pinned RPC's `ToolsV2` projection exposes only web-search settings. Download official `@openai/codex@0.180.0` outside the repository, then run:

```bash
CODEX_TEST_CLI=/absolute/path/to/codex uv run pytest tests/test_codex.py
```

The local probe requires Linux `bwrap` with usable user namespaces to bind temporary `/etc/codex` files without changing the host. It uses a fresh isolated `CODEX_HOME`, creates no account or model request, and skips unless explicitly enabled. The VM integration smoke runs the same RPC probe against the installed launcher automatically when VM prerequisites are available. These checks validate configuration loading, not authenticated API/TLS/WebSocket operation.

Integration tests build the image once per session. They require `msb` and podman. The tests are skipped automatically when either tool is not available.

## Requirements

- [microsandbox](https://docs.microsandbox.dev/quickstart) CLI. Linux needs KVM. macOS needs Apple Silicon. Protected project secrets need an `msb` runtime that supports `run --secret-conf`. This applies only when a `secrets.env`/`secrets.yaml` pair is present.
- podman. It is used only to build the OCI image.
- Bash 4+

## See Also

- [docs/SPEC.md](docs/SPEC.md) — Behavioral specification
- [microsandbox](https://github.com/superradcompany/microsandbox) — microVM runtime
- [Tau](https://github.com/huggingface/tau) — the coding agent
- [pi-sandbox](https://github.com/naripok/pi-sandbox) — the container-based predecessor this project mirrors
