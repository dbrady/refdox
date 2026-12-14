# Overmind Primer

## TL;DR: start it, check it, fix it, watch it

```bash
start services                             # from ~: all of services + more, in this iTerm. Ctrl-C stops them all.
start server                               # in merchant_portal (work window 5 does it): MP on 3000, then tails the log
cd ~/acima/devel && overmind start         # every service: start them all up (start services from home dir does this)
cd ~/acima/devel && overmind status        # every service: running or dead
cd ~/acima/devel && overmind connect       # one window per service: C-j n / C-j p to cycle, C-j d to leave
cd ~/acima/devel && overmind restart ams   # ...then restart just that one
```

Retired: `mux start services`, `mux start more`, and `start server` inside a
service's own directory (it would fight overmind's copy for the port). Inside
one of your own tmux panes, double the prefix: `C-j C-j n`, `C-j C-j d`.

Careful: Ctrl-C in a connected window kills that service; detach with `C-j d`.
A bare `overmind stop` stops every service, and an unknown name does nothing.

## What overmind is

Overmind is a process manager for development. You list your processes in a
Procfile, and overmind runs each one in its own window of a private tmux
server. Because every process lives in tmux, you can attach to any one of them
(for a `binding.pry`, or just to watch its log), and you can stop or restart
one process without touching the others.

- Project and README: https://github.com/DarthSim/overmind
- Procfile format (Heroku's spec, which overmind follows):
  https://devcenter.heroku.com/articles/procfile
- tmux manual, for grouped sessions and `destroy-unattached`:
  `man tmux`, or https://man.openbsd.org/tmux
- Installed version: overmind 2.5.1 (Homebrew), on tmux 3.8a.

## The Procfile

A Procfile is one process per line, `name: command`. Each command runs under
`sh -c` from the Procfile's directory.

```
web: bin/rails s -p 3000
kipper: cd kipper && ~/.rvm/bin/rvm in . do bin/rails s -p 3002
```

## The two overmind instances on this laptop

The directory you run `overmind` from decides which instance you talk to.
Each instance keeps its control socket, `.overmind.sock`, next to its
Procfile.

1. **Backing services**, in `~/acima/devel`.
   - Procfile: `~/acima/devel/Procfile`. It holds the twelve processes that
     used to live in `~/.tmuxinator/services.yml` and
     `~/.tmuxinator/more.yml`: `ams`, `amq`, `mpq`, `anycable`,
     `anycable-go`, `kipper`, `gc`, `rewards-fake`, `amc`, `basic-access`,
     `aperture7777`, `aperture7778`.
   - Options: `~/acima/devel/.overmind.env`.
   - Start it with `start services` from your home directory. That runs
     `cd ~/acima/devel && overmind start` in the foreground, with every
     process's output interleaved and color-coded by name. Ctrl-C stops all
     of them.
   - Keycloak, Vite, and bigboard are not in it. `more.yml` only echoed their
     commands, and Keycloak runs in a container that stays up on its own.

2. **The MP web server**, in `~/acima/devel/merchant_portal`.
   - Procfile: `~/acima/devel/merchant_portal/Procfile`, one line:
     `web: bin/rails s -p 3000`. The repo's `.gitignore` already ignores
     `Procfile`; `.overmind.sock` is ignored in `.git/info/exclude`, which is
     local to your clone and never shared.
   - Start it with `start server` in the checkout (window 5 of the `work`
     tmuxinator layout does this). That runs
     `overmind start -D -N -c web; tail -F log/development.log`. `-D` runs
     overmind as a background daemon, and the tail shows the development log
     in color.
   - Ctrl-C in window 5 stops only the tail. The server keeps running. Stop
     the server with `overmind quit` from the checkout.

## Everyday commands

Run these from the directory of the instance you mean.

| Command | What it does |
|---|---|
| `overmind start` | Start every process in the Procfile, in the foreground. |
| `overmind start -D` | Start as a background daemon. |
| `overmind status` | List each process with its PID and state. |
| `overmind restart kipper` | Restart one process (or several: `overmind restart ams amq`). |
| `overmind stop web` | Stop one process. Overmind itself keeps running, so `overmind restart web` brings it back. |
| `overmind connect ams` | Attach to that process's tmux window. Detach with your tmux prefix, then `d`. |
| `overmind echo` | Stream the combined output of a daemonized instance. |
| `overmind quit` | Stop everything gracefully, and stop overmind. |
| `overmind kill` | Kill everything, ungracefully. |
| `overmind run <cmd>` | Run a one-off command with the instance's environment. |

## When a service won't start

1. Run `overmind status` in `~/acima/devel`. A crashed service shows `dead`.
   The others keep running, because `.overmind.env` sets
   `OVERMIND_ANY_CAN_DIE=1`.
2. Run `overmind connect <name>`, or a bare `overmind connect` and then cycle
   with `C-j n`. A dead service's window still shows its last output (the
   stack trace) and ends with `Pane is dead (status 1, <time>)`.
3. A dead window has no bash prompt. To troubleshoot, detach with `C-j d` and
   open any ordinary shell in that service's directory. Run whatever fixes
   it, such as `git pull && bundle`.
4. Run `overmind restart <name>` from `~/acima/devel`. Then run
   `overmind status` or `overmind connect <name>` to see whether it stayed up.
   If it died again, repeat from step 2.

## Options in .overmind.env

Overmind reads `~/.overmind.env` and then `./.overmind.env` before it parses
flags, so options that belong to one instance go in that instance's directory.
Every flag has an `OVERMIND_*` variable; `overmind help start` lists them.

The backing-services instance sets:

- `OVERMIND_NO_PORT=1` (same as `-N`). By default overmind sets `PORT` for
  each process: 5000, 5100, 5200, and so on. BasicAccess reads its port from
  `PORT=3034` in its own `.env`, and dotenv never overrides a variable that is
  already set, so overmind's `PORT` would silently move BasicAccess to port
  5000-something. The MP web instance passes `-N` on its command line for the
  same reason.
- `OVERMIND_ANY_CAN_DIE=1`. By default, when one process exits, overmind
  stops all the others. With this set, a crashed Kipper stays down by itself
  and `overmind restart kipper` brings it back. The MP web instance gets the
  same effect from `-c web`.

Other options worth knowing:

- `OVERMIND_AUTO_RESTART=kipper,gc` restarts the named processes whenever
  they die (`all` for everything).
- `OVERMIND_TITLE=services` names the tmux session and socket. Without it,
  the title is the directory name.
- `OVERMIND_PROCESSES=ams,amq` starts only those; `OVERMIND_IGNORED_PROCESSES`
  starts all but those.

## Ruby versions

Overmind runs each command with plain `sh`, so rvm's `cd` hook never fires and
every process would get whichever Ruby the launching shell had. Each Ruby line
in the backing-services Procfile therefore runs through
`~/.rvm/bin/rvm in . do <command>`, which uses the `.ruby-version` (and
`.ruby-gemset`) of the directory it was `cd`'d into. Today that gives AMS
3.3.14, Kipper 3.4.5, GC 3.3.10, BasicAccess 3.2.2, and MP 3.4.13.

## tmux and detaching

- Overmind runs its own tmux server, separate from yours, on a socket under
  `/private/tmp/tmux-502/` named `overmind-<title>-<random>`. The random
  suffix changes on every start. Old socket files can linger after a quit, so
  when finding the live one by hand, take the newest:
  `ls -t /private/tmp/tmux-502/ | grep '^overmind-<title>-' | head -1`.
- `overmind connect <name>` launches its own tmux client and attaches it to
  that server. You do not need to start tmux first.
- Overmind's tmux reads your `~/.tmux.conf`, so its prefix is your prefix,
  `C-j`. To detach from `overmind connect` in a plain terminal: `C-j d`.
- Inside one of your own tmux panes, the connect is a tmux inside a tmux.
  `C-j` goes to your outer tmux. Your config binds `C-j C-j` to send a literal
  `C-j` through, so `C-j C-j d` detaches the inner one, and `C-j C-j [` enters
  copy mode in the inner one.

## Watching each service in its own pane

Every window of an overmind instance belongs to one tmux session, and every
client attached to a tmux session shows that session's one current window.
So if several panes each run `overmind connect <name>`, they all end up
showing whichever process connected last. That was tested here: two panes
connected to `alpha` and `beta` both showed `beta`.

The fix is a grouped session per pane. A grouped session shares the windows
of the original session but keeps its own current window.
`destroy-unattached` removes the grouped session when its pane goes away, and
overmind's own session is left alone. Run this in each pane, replacing
`<socket>`, `<title>`, and `<name>`:

```bash
env -u TMUX tmux -L <socket> new-session -t <title> -s view-<name> \; \
  set-option destroy-unattached on \; select-window -t <name>
```

This was tested with two dummy processes. Each pane showed only its own
process's output, and closing the panes left overmind's session running.

## Handing port 3000 to a review worktree

Because the MP web server runs under overmind, port 3000 can be borrowed and
given back from any shell:

```bash
cd ~/acima/devel/merchant_portal && overmind stop web     # frees port 3000
# ... run the review worktree's server on port 3000 ...
cd ~/acima/devel/merchant_portal && overmind restart web  # your server is back
```
