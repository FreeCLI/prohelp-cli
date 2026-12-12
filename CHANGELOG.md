# Changelog

## 2026-12-12

- Help comes from prohelp 0.4.1 (DUB `~>0.4.1`): section summaries line up and wrap instead of being cut off, long usage lines wrap with a hanging indent, a docs link that only repeats the repository is hidden, and `?` / `?:i` are not help triggers (use `help`, `-help`, or `-help/i`).

## 2026-12-05

* Renamed for FreeCLI: OpenShellOrg is now FreeCLI (freecli.org) and open-shell is now Plus Shell (`plush`); links point to github.com/FreeCLI and docs.freecli.org.

## 2026-11-15

The README contents list now sits under the header inside the expander.

## Unreleased

* Bridge Config Lifecycle Management via `prohelp_cli.config_keys` (path dep on sibling `config-lifecycle`, formerly `config-key-sanitation`).
* Demo: `prohelp-cli-demo check-config` scans the sibling fixture catalog.

## 0.1.2 (2026-08-07)

* CI/Release pin `openshellorg/prohelp` to `v0.2.3` (UTF-8 console + consistent dim frames).

## 2026-07-31

* Multi-OS CI (library + `prohelp-cli-demo`).
* Dedicated Release workflow ships demo binaries for Linux/Windows/macOS on `v*` tags.
* Clarified library-vs-binary role in README.

## 2026-07-25

* Published under OpenShellOrg (`openshellorg/prohelp-cli`); depends on sibling `openshellorg/prohelp`.
* Scaffold previously lived locally under Dev-Centr without a remote.
* CI: build library against `openshellorg/prohelp`; tag releases publish GitHub Release notes.

## Unreleased (historical)

* Initial repository scaffold: documentation for Prohelp + arsd.cli integration and package layout for future bridge code.
