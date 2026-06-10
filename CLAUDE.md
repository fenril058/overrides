# CLAUDE.md

Guidance for working in this repository.

## What this is

`overrides` is a collection of Emacs Lisp build overrides for
[twist.nix](https://github.com/emacs-twist/twist.nix). It provides an overlay
(`overlays.twistScope`) that patches packages which fail to build with default
settings (native dependencies, patched sources, custom build steps, etc.).

Usage in a flake:

```nix
(emacsTwist { ... }).overrideScope inputs.twist-overrides.overlays.twistScope
```

## Fork / branch model

This is a fork of `emacs-twist/overrides`.

- **`master`** — a pure mirror of `upstream/master`. Do **not** commit here;
  only fast-forward it from upstream.
- **`develop`** — personal integration branch carrying all local changes
  (private overrides, experiments). Rebase onto `master` when upstream moves.
- **topic branches** (`fix/...`, `feat/...`) — branched off `master`, one
  package/change each, kept PR-ready for upstream. Merged into `develop`.

`upstream` remote: `https://github.com/emacs-twist/overrides`.

## Layout

| Path       | Contents                                              |
|------------|-------------------------------------------------------|
| `elisp/`   | One `.nix` file per overridden package                |
| `flake.nix`| Exports `overlays.twistScope = import ./elisp`        |

## Conventions

- Each override lives in its own file under `elisp/` named after the package.
- `elisp/default.nix` assembles the scope overlay from all individual files.
- Nix files follow `nixfmt-rfc-style`.
