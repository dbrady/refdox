# New Linux Machine Setup (VPS / headless Ubuntu)

Last Updated On: 2026-12-12

Companion to new_linux_machine_setup.ubuntu.md. Follow that doc, but use this
for the differences that matter on a headless, scratchable VPS (first written on
vapor, Ubuntu 26.04 "resolute"). The main differences: no GUI, sudo is
passwordless, and the box is an AI dev/hack lab, so it gets a bigger toolchain.

## Skip (GUI-only)

- Dvorak layout in the installer, Caps as Ctrl, gnome-tweaks
- xclip (no clipboard), f3d (no display)

## Base packages

$ sudo apt install build-essential curl wget git

## SSH key and github

Same as the desktop doc.

## Initial Repos

Same as the desktop doc.

## Link up dotfiles

The desktop doc's list misses .ps1_functions, and .bash_profile needs it
(otherwise you get "ps1_set: command not found"). On a fresh box none of
these exist yet, so you don't need the `rm`:

$ cd ~ && for f in .aliases .bash_functions .bash_profile .bash_env .emacstiny.el .irbrc .nav .nav.home .ps1_functions .tmux.conf; do ln -s ~/dotfiles/$f; done

## Git config, global ignore, global hooks

dotgitconfig now uses `~/` paths (git expands a leading `~/` in pathname
settings like core.excludesFile and core.hooksPath; it does NOT expand $HOME),
so SYMLINK it now instead of copying and running sed:

$ ln -s ~/dotfiles/dotgitconfig ~/.gitconfig
$ ln -s ~/dotfiles/dotgitignore ~/.gitignore
$ ln -s ~/dotfiles/dotgithooks ~/.githooks

Note: some tools write to ~/.gitconfig (e.g. `gh auth setup-git`). With the
symlink, those writes land in the dotfiles repo. Check `git -C ~/dotfiles diff`
before you commit.

## Editor

On a headless box, install the terminal-only emacs, not the default `emacs`
package (which pulls in emacs-gtk and X libraries):

$ sudo apt install emacs-nox

## Shell startup: ~/.bash_env (READ THIS)

Coding agents run commands in NON-interactive bash, which reads neither
.bash_profile nor .bashrc, only the file $BASH_ENV points to. So
environment setup (PATH, nvm, rvm, cargo, go, bun, grok) lives in
~/dotfiles/.bash_env (Linux-only for now; TODO split into .bash_env.vps /
.bash_env.osx), and every kind of shell gets it:

- .bash_profile sources ~/.bash_env, then (Linux only) ~/.bashrc, both at the TOP
  so ps1_set etc. still win
- ~/.bashrc sources ~/.bash_env on its first line, ABOVE Ubuntu's
  "not interactive? return" guard (add this by hand on a new box):

    [ -f ~/.bash_env ] && . ~/.bash_env

- .bash_env exports BASH_ENV=~/.bash_env for non-interactive shells (agents,
  scripts). A non-interactive child of a shell that already loaded it skips
  the slow rvm/nvm loads, since PATH is inherited.

Installers (rustup, bun, grok, antigravity, nvm, ...) keep appending to
~/.bashrc. Pass their "don't touch my dotfiles" flag where one exists (noted
below). If an installer adds a PATH line anyway, move it into .bash_env; leave
completions in .bashrc.

~/bin goes first on PATH on purpose, so silence rvm's complaint about it:

$ echo 'rvm_silence_path_mismatch_check_flag=1' >> ~/.rvmrc

## Ruby (rvm)

$ curl -sSL https://rvm.io/mpapis.asc | gpg --import -
$ curl -sSL https://rvm.io/pkuczynski.asc | gpg --import -
$ curl -sSL https://get.rvm.io | bash -s stable --ignore-dotfiles

--ignore-dotfiles: .bash_profile already has the rvm block, and it's a symlink
into the dotfiles repo, so the installer would otherwise edit the repo.

$ source ~/.rvm/scripts/rvm
$ rvm install ruby-4.0.10 # latest 4.0.x as of 2026-12. Waiting on 4.1.1+.
$ rvm alias create default ruby-4.0.10
$ ~/bin/gems_i_always_want   # moved from refdox to the bin repo

GOTCHA: rvm 1.29.12 (current "stable") does not know Ruby 4.x short names.
`rvm use 4.0.10` fails with "Unknown ruby interpreter version". Always use
the full name: `rvm use ruby-4.0.10`, `rvm ruby-4.0.10 do ...`. Same for
CURRENT_RUBY_DEV_VERSION in .bash_profile (it's still 3.4.13 for Linux).

## System dev packages (apt)

$ sudo apt install pkg-config libssl-dev direnv ripgrep fd-find jq unzip zip \
    tmux htop tree python3-venv python3-dev sqlite3 shellcheck

fd-find installs as `fdfind`; alias fd=fdfind.

## Node (nvm)

Same reasons as the desktop doc. PROFILE=/dev/null stops the installer from
editing dotfiles, since ~/.bash_env already loads nvm:

$ curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.42.0/install.sh | PROFILE=/dev/null bash
$ . ~/.nvm/nvm.sh
$ nvm install --lts
$ nvm alias default 'lts/*'
$ npm i -g npm@latest pnpm   # per Node version; redo after each new `nvm install`

Node 25+ doesn't ship corepack, so pnpm comes from npm. npm 12 blocks install
scripts by default (pnpm works anyway). Allow a package's scripts with
`npm config set allow-scripts=<pkg> --location=user`.

## Python (uv)

$ curl -LsSf https://astral.sh/uv/install.sh | sh

## Rust

$ curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y --no-modify-path

~/.bash_env puts ~/.cargo/bin on PATH.

## Go

Official tarball. apt lags behind (1.26 vs 1.27.5 at time of writing).

$ curl -fsSLO https://go.dev/dl/go1.27.5.linux-amd64.tar.gz   # check the sha256 on go.dev/dl
$ sudo rm -rf /usr/local/go && sudo tar -C /usr/local -xzf go1.27.5.linux-amd64.tar.gz

~/.bash_env adds /usr/local/go/bin and ~/go/bin. NOTE: ~/bin/go (git checkout
helper) comes first on PATH by design, so golang's go is shadowed in login
shells. Use /usr/local/go/bin/go or alias it.

## Bun

$ curl -fsSL https://bun.sh/install | bash   # appends to .bashrc; delete it (.bash_env has it)

## Docker (official repo, not docker.io)

$ sudo install -m 0755 -d /etc/apt/keyrings
$ sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
$ echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release; echo $VERSION_CODENAME) stable" | sudo tee /etc/apt/sources.list.d/docker.list
$ sudo apt update && sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
$ sudo usermod -aG docker $USER   # log out/in. docker group == root, fine on a scratch box

## gh (official repo; apt's is ~1 year stale)

$ sudo curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg -o /etc/apt/keyrings/githubcli-archive-keyring.gpg
$ echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list
$ sudo apt update && sudo apt install gh

## AI agent CLIs

All land in ~/.local/bin. Logins are manual afterward. On a headless box, use
API keys or device-code login.

- Claude Code: claude
- Antigravity: agy
- Grok Build: `curl -fsSL https://x.ai/cli/install.sh | bash`. It also creates
  `agent` and `gork` aliases and appends a block to .bashrc. Keep its
  completions there; delete its PATH line.
- OpenAI Codex: with no node, grab the musl binary from
  github.com/openai/codex/releases and `install -m 755` it as ~/.local/bin/codex.
  With node: `npm i -g @openai/codex`.
- GitHub Copilot CLI: `curl -fsSL https://gh.io/copilot-install | bash`
- Hermes Agent (Nous): `curl -fsSL https://hermesagent.com/install.sh | bash -s -- --non-interactive --skip-computer-use`
  Self-contained under ~/.hermes (it pins its own python/node/uv). Then run
  `hermes setup`. It installs qqbot/weixin plugins by default; remove them
  with `hermes plugins`.

## Dev dirs

$ mkdir -p ~/devel/ai   # all AI-centric dev lives here
