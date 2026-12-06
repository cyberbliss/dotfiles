# Machine: mint

## Intent
Second personal dev machine: a Linux Mint 22 laptop, migrated from the legacy
Dotbot ("original") dotfiles to chezmoi. Same deterministic flow as the
chromebook: clone → install → `chezmoi apply` → `doctor.sh` passes, with no
hand-editing of files in `$HOME`.

## Identity
- Machine name: `mint` (hostname `steve`)
- Legacy Dotbot profile this maps to: `ubuntu-coder` (apt + gcloud + docker +
  `zsh-client` + linuxbrew `Brewfile-ubuntu`)
- zsh target type: `fullfat` (base + oh-my-posh prompt + `brew`, `plugins`,
  `gcloud`, `kubernetes` modules) — see `home/.chezmoidata.toml`
- Homebrew: **linuxbrew** at `/home/linuxbrew/.linuxbrew` (amd64 Linux is
  supported, unlike the chromebook's arm64).

## Verified environment facts
Last verified: **2026-12-06** on branch `agent-harness` (post-migration).

| Fact | Value | How verified |
|---|---|---|
| OS | Linux Mint 22 (Ubuntu 24.04 base) | `cat /etc/os-release` |
| Ubuntu codename | `noble` | `UBUNTU_CODENAME` in `/etc/os-release` |
| Mint codename | `wilma` (`VERSION_CODENAME`) | `cat /etc/os-release` |
| Package arch | `amd64` | `dpkg --print-architecture` |
| Homebrew | linuxbrew at `/home/linuxbrew/.linuxbrew` | `brew --version` |
| Login shell | `/bin/zsh` | `getent passwd` |

## Package strategy
- Baseline: `packages/common.txt` + `packages/debian.txt` via apt (same
  `run_onchange_install-packages.sh.tmpl` as every Linux machine).
- Homebrew: `home/run_onchange_install-brew.sh.tmpl` runs `brew bundle` with
  `Brewfile-ubuntu` (selected by `.chezmoi.os`), because `brew = true` for this
  machine (fullfat).
- Optional (agent asks first): `scripts/install-extras.sh mint --with
  gcloud,docker`. The legacy `ubuntu-coder` profile installed both.
- Derive apt codename dynamically; **prefer `UBUNTU_CODENAME`** (see Quirks).

## Quirks
- **Mint codename vs Ubuntu codename:** third-party apt repos (Docker, etc.)
  publish per *Ubuntu* codename, but Linux Mint sets `VERSION_CODENAME` to the
  Mint name (`wilma`). `scripts/install-extras.sh` resolves this via
  `apt_codename()` (prefers `UBUNTU_CODENAME`), and `doctor.sh`'s `os` check
  accepts either `VERSION_CODENAME` or `UBUNTU_CODENAME`.
- **linuxbrew on amd64 Linux only:** supported here; the chromebook (arm64) has
  no Homebrew, which is why the brew module and client assets are gated on the
  `brew` data value rather than on OS alone.
- **Migrated from Dotbot (2026-12-06):** the old `meta/` Dotbot tree and the
  `$HOME` symlinks it created (`~/.zshrc`, `~/.zsh_plugins.txt`,
  `~/.dir_colours`, `~/.gitconfig`, `~/Brewfile`,
  `~/.config/stevejudd-full.omp.json`) were removed before `chezmoi apply`, which
  now owns those targets. Rollback is `git checkout main` + re-running the old
  `install-profile` / `make install profile=ubuntu-coder`.
- **Brewfile-ubuntu drift (fixed 2026-12-06):** current Homebrew rejects the
  deprecated `homebrew/bundle` tap, refuses to load formulae from untrusted taps,
  and no longer ships a bare `terraform` formula. `Brewfile-ubuntu` now drops
  `homebrew/bundle`, adds `hashicorp/tap`, and uses
  `brew "hashicorp/tap/terraform"`. The `jandedobbeleer/oh-my-posh`,
  `derailed/k9s` and `hashicorp/tap` taps must be trusted once per machine
  (`brew trust jandedobbeleer/oh-my-posh derailed/k9s hashicorp/tap`); trust lives
  in `~/.homebrew/trust.json`, not the repo. The macOS `Brewfile` has the same
  drift (`homebrew/bundle`, `homebrew/cask-fonts`, bare `terraform`) and should be
  fixed when that machine is next configured.
- **tmux clipboard:** `set -g set-clipboard on` was added to
  `home/dot_tmux.conf` (OSC 52) so copy/paste works without X11/xsel.
- **zsh module ordering (fixed 2026-12-06):** `home/dot_zshrc.tmpl` included the
  prompt module *before* the `brew` module. On a Linuxbrew machine that made the
  prompt module's `command -v oh-my-posh` run before `brew shellenv` put
  linuxbrew on `PATH`, so the oh-my-posh prompt was silently skipped (plain zsh
  prompt) while aliases and antidote plugins still loaded. Fixed by rendering
  `zsh-mod-brew` before the prompt.

## Manual steps after bootstrap (cannot be automated / require secrets)
- `gh auth login` (git credential helper depends on it).
- `gcloud init` (GCP auth) if the `gcloud` stack is installed.
- SSH key generation/authorisation for GitHub.

## Doctor checks
`require_*` gates (non-zero exit on failure); `warn_*` is reported only.
All checks are now `require_*` — the optional stacks (docker, gcloud) and the
tmux clipboard setting are installed and verified.

```doctor
require_os noble
require_arch amd64
require_cmd git
require_cmd curl
require_cmd gh
require_cmd chezmoi
require_cmd mise
require_cmd shellcheck
require_cmd zsh
require_shell zsh
require_git_identity
require_cmd brew
require_cmd tmux
require_cmd oh-my-posh
require_file ~/.profile
require_file ~/.gitconfig
require_file ~/.zshrc
require_file ~/.dir_colours
require_file ~/.zsh_plugins.txt
require_file ~/.config/stevejudd-full.omp.json
require_file ~/.tmux.conf
require_tmux_clipboard ~/.tmux.conf
require_cmd gcloud
require_cmd docker
require_pkg docker-ce
```

## Verification
- `scripts/doctor.sh mint` exits 0 (25 passed, 0 failed, 0 warnings), verified
  2026-12-06 on branch `agent-harness`.
