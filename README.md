# mise-socket-npm-shim

A [mise](https://mise.jdx.dev/) / asdf plugin that makes [`socket npm`](https://github.com/SocketDev/socket-cli)
work when your node is managed by mise.

## The problem

Run `socket npm install` under a mise-managed node and it crashes:

```
/Users/you/.local/share/mise/installs/node/24.18.0/bin/npm:2
set -euo pipefail
         ^^^^^^^^
SyntaxError: Unexpected identifier 'pipefail'
```

**Why:** socket-cli scans your dependency tree by spawning
`node --require <inject> <resolved-npm-bin>`. It assumes the resolved `npm` is a
JavaScript file (the stock npm bin is `#!/usr/bin/env node … npm-cli.js`). But mise
does **not** ship npm that way — it replaces `node/<v>/bin/npm` with a **bash**
wrapper that runs `mise reshim` after global installs. node then tries to parse
`set -euo pipefail` as JavaScript and dies. socket-cli handles mise's install
*directory* but not its *executable*, so the shadow scanner is fed a bash script.

## The fix

This plugin drops two symlinks — `npm` → `npm-cli.js` and `npx` → `npx-cli.js` —
into a stable directory, then you point socket at that directory **only when socket
runs**, via a scoped `PATH` in your shell alias. node can execute `npm-cli.js`
directly, and socket realpaths the symlink back into mise's node tree so it still
discovers the npm install dir automatically.

Because the shims are scoped to the alias (not on mise's global PATH), your bare
`npm` / `npm -g` calls still go through mise's reshim wrapper — nothing else changes.

## Install

```sh
mise plugin add socket-npm-shim https://github.com/ecoutu/mise-socket-npm-shim.git
mise use -g socket-npm-shim@latest
```

Then add the aliases to your shell rc (`.zshrc` / `.bashrc`):

```sh
alias npm='PATH="$HOME/.local/share/socket-npm-shim:$PATH" socket npm'
alias npx='PATH="$HOME/.local/share/socket-npm-shim:$PATH" socket npx'
```

Open a new shell and `socket npm install` works.

## How it stays current

The symlinks target the npm belonging to whatever node `mise which node` resolves,
preserving mise version aliases (e.g. `.../installs/node/lts/...`) so they follow
patch upgrades on their own. After a node **major** switch, refresh them:

```sh
mise install socket-npm-shim
```

## Notes

- Requires a mise-managed node (`mise use -g node@lts`) and `socket` on your PATH.
- The stable link path defaults to `~/.local/share/socket-npm-shim`; override with
  `SOCKET_NPM_SHIM_LINK` before install.
- Nothing is downloaded — the shim is generated locally from your active node.

## Releasing

Releases are automated with [semantic-release](https://semantic-release.gitbook.io/).
On every push to `main`, the `Release` GitHub Actions workflow lints the shell hooks
(`shellcheck`) and — based on the [Conventional Commits](https://www.conventionalcommits.org/)
in the new commits — determines the next version, then:

- creates a GitHub release with generated notes,
- updates `CHANGELOG.md`,
- writes the version to `VERSION` (which `bin/list-all` reports to mise), and
- commits and tags the release.

Commit messages drive the bump (`fix:` → patch, `feat:` → minor, `feat!:` /
`BREAKING CHANGE:` → major). `chore:` / `docs:` / `ci:` produce no release. Nothing
is published to npm — this is a git-cloned mise plugin, not an npm package.

**Repository secret (optional):**

- `GH_PAT` — a fine-grained PAT (Contents + Pull requests: read/write) owned by a
  user in the `main` branch ruleset's bypass list. Only needed if you protect
  `main`: the changelog/version commit is pushed to `main`, which the default
  `GITHUB_TOKEN` (`github-actions[bot]`) cannot do on a protected branch (it is
  rejected with `GH013`). If `main` is unprotected, the workflow falls back to the
  built-in `GITHUB_TOKEN` automatically.

## License

MIT
