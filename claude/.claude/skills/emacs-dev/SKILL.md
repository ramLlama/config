---
name: emacs-dev
description: Use when developing, testing, debugging, or reproducing behavior in Emacs Lisp packages (e.g. baton, monet) or anything that needs a live Emacs. Covers running an isolated Emacs in its own tmux session and server socket instead of the user's running Emacs.
---

# Emacs development: never touch the user's running Emacs

Do not `emacsclient` into the user's Emacs (default server socket), and do not
eval, load, or spawn anything there. Run your own Emacs in a dedicated tmux
session with its own server socket and poke at that.

## Setup

Placeholders below (shell state does not persist between calls, so substitute literally, including inside elisp strings):

- `$S`: the session scratchpad's absolute path. Put all files there.
- `$N`: a tmux session and server name unique to this Claude session, e.g. `emacs-dev-<scratchpad basename>`. Concurrent Claude sessions must not share one. Check `tmux has-session -t $N` before creating it.

Bare instance (package under test plus its elpa deps):

```elisp
;; $S/dev-init.el
;;; -*- lexical-binding: t -*-
(setq package-user-dir (expand-file-name "~/.emacs.d/elpa"))
(package-initialize)
(add-to-list 'load-path "/path/to/repo")
(require 'the-package)
;; Set server-name BEFORE server-start.
(setq server-name "$N")
(server-start)
```

```bash
tmux new-session -d -s $N -x 200 -y 50 "emacs -Q -nw -l $S/dev-init.el"
emacsclient -s $N --eval '(featurep (quote the-package))'
```

Full user config (when the bug may depend on it): copy the config files into
the scratchpad and symlink the heavy directories, so history/savehist/recentf
writes go to the copy, not `~/.emacs.d`:

```bash
D=$S/userconf; mkdir -p $D
cp -r ~/.emacs.d/{init.el,early-init.el,local-init.el,extras} $D/
ln -sfn ~/.emacs.d/elpa $D/elpa; ln -sfn ~/.emacs.d/eln-cache $D/eln-cache
ln -sfn ~/.emacs.d/tree-sitter $D/tree-sitter
tmux new-session -d -s $N -x 200 -y 50 \
  "emacs -nw --init-directory=$D --eval '(progn (setq server-name \"$N\") (server-start))'"
```

## Driving it

The server takes a moment to start. Before the first real call, poll `emacsclient -s $N --eval t` (a few tries, short sleeps).


- Evaluate: `emacsclient -s $N --eval '(...)'`.
- Look at the screen: `tmux capture-pane -p -t $N`.
- Real keystrokes (exercise keymaps): `tmux send-keys -t $N C-c C-t`.
- Mouse wheel in a tty frame: enable `(xterm-mouse-mode 1)`, then send SGR
  sequences, e.g. wheel-up at col 20 row 20:
  `tmux send-keys -t $N -l $'\e[<64;20;20M'` (65 = wheel-down).
- Dump a buffer for inspection:
  `(with-current-buffer "NAME" (write-region (point-min) (point-max) "$S/buf.txt"))`.
- Resize behavior: `split-window-right` / `delete-other-windows` via eval.

A tty frame cannot exercise GUI-only code paths (`display-graphic-p`
branches, pixel vscroll). Say so when a finding might depend on them.

## Tests

Batch ERT runs (`make test`) are already isolated; run them as usual.
Interactive ERT goes in the dev instance, never the user's Emacs.

## Cleanup

`tmux kill-session -t $N` when done (this also kills child processes
such as agent terminals started inside it).
