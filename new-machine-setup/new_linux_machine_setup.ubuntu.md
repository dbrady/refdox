# New Linux Machine Setup (Ubuntu)

Last Updated On: 2026-10-15

## General/Scratch

In the installer, choose Dvorak layout.

## Caps as Ctrl

$ sudo apt install build-essential curl wget git gnome-tweaks
$ gnome-tweaks

## SSH key and github

$ ssh-keygen -t ed25519
$ cat ~/.ssh/id_ed25519.pub

Login to Github and add the key

## Initial Repos

$ git clone git@github.com:dbrady/bin.git && \
  git clone git@github.com:dbrady/private_bin.git && \
  git clone git@github.com:dbrady/dotfiles.git && \
  git clone git@github.com:dbrady/prelude.git .emacs.d && \
  (cd ~/Documents && git clone git@github.com:dbrady/refdox.git)

# Link up dotfiles
$ for f in .aliases .bash_functions .bash_profile .emacstiny.el .irbrc .nav .nav.home .tmux.conf; do echo $f; rm $f; ln -s ~/dotfiles/$f; done

## Git config, global ignore, global hooks

COPY .gitconfig, don't symlink it: it has absolute home paths, and those are
/Users/dbrady on the Mac. The sed swaps them to /home/dbrady.

$ sed -e 's#/Users/dbrady#/home/dbrady#g' ~/dotfiles/dotgitconfig > ~/.gitconfig
$ ln -s ~/dotfiles/dotgitignore ~/.gitignore
$ ln -s ~/dotfiles/dotgithooks ~/.githooks

The global pre-commit hook is Ruby, and it calls git-current-branch and
git-main-branch from ~/bin. So commits fail until Ruby is installed (see
below) and ~/bin is cloned. It also blocks commits to main/master. For a
one-off, use `ALLOW_MAIN=true git commit ...`. To allow it permanently in a
repo, run `touch .git-allow-commits-to-main` there.

## Now Install a Very Nearly Complete Operating System

(...all it lacks is a simple text editor)

$ sudo apt install emacs

## Development, Finally

$ mkdir -p ~/devel/ai
$ (cd ~/devel && git clone git@github.com:dbrady/scrapbin.git && cd ~/devel/ai && git clone git@github.com:dbrady/cadaver.git)

### Ruby

--> go to https://rvm.io and follow along. (Note: they say gpg2. I always have
to just run `gpg` instead.)

$ source .rvm/scripts/rvm
$ rvm install ruby-3.4.9 # or latest
$ ~/bin/gems_i_always_want   # moved to the bin repo

### Python, Node, et al

#### Node via nvm

Use nvm, not `apt install nodejs`: some projects require nvm, and nvm can
do everything apt's node does.

--> go to https://github.com/nvm-sh/nvm and run the install script. Then:

$ nvm install --lts
$ nvm alias default 'lts/*'    # once; it persists in ~/.nvm/alias/default

The installer appends an nvm block to ~/.bashrc. Delete it. ~/dotfiles/.bash_profile
already sources nvm.sh, and these terminals start login shells, which never read
.bashrc. (Any bash started from inside one already has node on PATH.)

Do NOT put `nvm use` or `nvm alias` in a startup file. Both print a line on
every new shell. nvm.sh already switches to the `default` alias silently when
it loads. `NVM_SILENT=1` won't quiet them either, because `nvm use` declares
its own `local NVM_SILENT` that hides the exported one.

#### direnv + uv (Python projects, e.g. cadaver)

direnv auto-activates a project's venv on `cd` and deactivates it on the way
out. No more `source .venv/bin/activate`.

$ sudo apt install direnv

The hook already lives at the END of ~/dotfiles/.bash_profile. These
terminals (gnome-terminal and tmux) start login shells, and login shells
never read .bashrc, so don't follow direnv's docs and put it there. It has to
stay below ps1_set, because ps1_set overwrites PROMPT_COMMAND and that's
where direnv hooks in.

Python projects use uv to get a pinned Python (3.12) no matter what the
system Python is:

$ curl -LsSf https://astral.sh/uv/install.sh | sh
$ cd ~/devel/cadaver && direnv allow    # .envrc runs bin/setup on first entry

Sanity check: `cd` in should print "direnv: loading .envrc", and
`which python` should show .venv/bin/python.

Also nice for CAD: `sudo apt install f3d` (a spin-it-around STL viewer:
`f3d build/gudgeon.stl`).

Clipboard: ~/bin/pbcopy shims to xclip on Linux, so run `sudo apt install xclip`.

### bat - colorized cat

$ sudo apt install bat

Ubuntu installs it as `batcat` (another package already owns the name `bat`),
so add `alias bat=batcat`.
