# cofiswarm-docs

Documentation, layout conventions, and migration/sign-off records for the Cofiswarm multi-agent stack. Role name: `docs`.

## What it does

This repository is a **docs module**, not a runtime service. It stores:

- **Layout and packaging conventions** for every `keepdevops/cofiswarm-*` repo ([REPO-STANDARD-LAYOUT.md](./REPO-STANDARD-LAYOUT.md)), including the XDG-shaped `test/standalone/` tree used across the family.
- **Architecture and operator reference** carried over from the legacy monorepo and from sibling components (for example [architecture-flow.md](./architecture-flow.md), [observer-zmq-topology.md](./observer-zmq-topology.md), [CAPABILITIES.md](./CAPABILITIES.md), [HELP.md](./HELP.md), [configuration.md](./configuration.md), [model-management.md](./model-management.md)).
- **Migration and scale sprint notes** under [MIGRATION-SPRINTS.md](./MIGRATION-SPRINTS.md) and [sprints/](./sprints/).
- **Historical sign-off sheets** (`*-SIGNOFF.md`, [MIGRATION-HANDOFF.md](./MIGRATION-HANDOFF.md)) that record gates run against `cofiswarm-deploy` and related repos during the multi-repo cutover.
- A **layout smoke test** (`Makefile` → `test/scripts/assert-layout.sh`) that checks the empty `test/standalone/` directory skeleton for role `docs`.

There is no application binary, Go module, Node package, or installable CLI in this tree.

## Part of Cofiswarm

Cofiswarm is a larger multi-repo application. The Go repos are self-supporting modules of that stack; this repo is the shared documentation / conventions home for the `docs` role.

**Part of Cofiswarm:** [https://keepdevops.github.io/cofiswarm-desktop/](https://keepdevops.github.io/cofiswarm-desktop/)

Author: Bret Kuhne, Coficube LLC.

## Requirements

To run the layout check documented below:

- `bash`
- `make` (optional; you can invoke the script directly)

No language toolchain, Docker, or network access is required for the check in this repo.

## Install / build

There is nothing to install or build. Clone the repository:

```bash
git clone https://github.com/keepdevops/cofiswarm-docs.git
cd cofiswarm-docs
```

## Usage

The only executable target is the standalone layout assertion for role `docs`.

```bash
make test
```

Equivalent:

```bash
./test/scripts/assert-layout.sh docs
```

Verified output:

```text
ok: standalone layout for docs
```

`make` with no arguments runs the same `test` target. There is no `make help` target.

`test/scripts/env.sh` exports `COFISWARM_TEST_ROOT` and the XDG `*_HOME` variables pointing at `test/standalone/` so other Cofiswarm integration harnesses can source a sandbox root. Source it if you need those paths locally:

```bash
source test/scripts/env.sh
echo "$COFISWARM_TEST_ROOT"
# → …/test/standalone
```

## Configuration

This repo **reads no runtime config, state, or log paths of its own**.

The layout test only asserts that these directories exist under `test/standalone/`:

| Path | Purpose in the Cofiswarm convention |
|------|-------------------------------------|
| `opt/cofiswarm/docs/` | Role binary tree (empty here; `.gitkeep` only) |
| `config/cofiswarm/docs/` | XDG config sandbox (`XDG_CONFIG_HOME/cofiswarm/docs`) |
| `share/cofiswarm/docs/` | XDG data sandbox (`XDG_DATA_HOME/cofiswarm/docs`) |
| `state/cofiswarm/docs/` | XDG state/log sandbox (`XDG_STATE_HOME/cofiswarm/docs`) |
| `run/cofiswarm/` | Pidfile / runtime dir |

Markdown under this repo describes configuration for **other** Cofiswarm components (swarm config files, MLX flags, ZMQ ports, and so on). Those files and scripts live in sibling repos such as `cofiswarmdev` / `cofiswarm-deploy`, not here.

## Status / limitations

Be aware of what this checkout actually contains today:

- **Docs-only.** No service process starts from this repository.
- **Layout dirs are empty skeletons.** `test/standalone/**` holds `.gitkeep` files only; there is no `init-standalone.sh`, fixtures, or built `docs` binary despite comments in `env.sh` / [REPO-STANDARD-LAYOUT.md](./REPO-STANDARD-LAYOUT.md) describing that pattern for service repos.
- **Legacy / cross-repo content.** Files such as [HELP.md](./HELP.md), [CAPABILITIES.md](./CAPABILITIES.md), [configuration.md](./configuration.md), and [README-monorepo-legacy.md](./README-monorepo-legacy.md) document the product and monorepo workflows. They reference scripts and manuals (`scripts/brewctl`, `SETUP.md`, `USER_MANUAL.md`, …) that are **not present** in this repository.
- **Sign-off commands are historical.** `*-SIGNOFF.md` and [MIGRATION-HANDOFF.md](./MIGRATION-HANDOFF.md) tell you to `cd ~/cofiswarm/repos/cofiswarm-deploy` and run `make …` gates there. Re-running those gates requires that deploy checkout, not this repo.
- **No CI in-tree.** There is no `.github/workflows` directory in the current tree (a prior workflow was removed).

## License

Apache License 2.0. See [LICENSE](./LICENSE).

Copyright 2026 Bret Kuhne, Coficube LLC.
