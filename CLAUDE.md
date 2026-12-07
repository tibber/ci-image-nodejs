# ci-image-nodejs

The CircleCI build images for Tibber's Node.js repos, built by Docker Hub as `tibber/ci-image-nodejs:<major>`. Each is
CircleCI's `cimg/node` plus pnpm, Bun, Kiota and `gettext-base`. `README.md` is the consumer-facing page: the tag table,
and why pnpm and Bun are installed where they are. Claude Code loads Tibber's shared plugins from
`.claude/settings.json`.

## This repository is public

Anyone can read this repository, its history and its pull requests. Keep internal detail out of code, docs, ADRs,
commit messages and pull request bodies: no internal hostnames, internal service or repository names, ticket ids or
links to internal tools, and no internal process (how deploys or reviews work elsewhere at Tibber, chat channels).
Describe a change in terms of this repository and the public tools it uses. The plugin marketplace in
`.claude/settings.json` is the one internal reference kept here.

## Layout

| Path | What it is |
|---|---|
| `<major>/Dockerfile` | One image per Node.js line (`24/`, `26/`), published as tag `<major>`. `24/` enables pnpm through Corepack into `~/bin`; `26/` uses the pnpm that `cimg/node:26` ships, because Node 25 dropped Corepack |
| `.github/renovate.json` | Renovate (the Mend cloud app): the `cimg/node` pin, and a regex manager for the `# renovate: datasource=… depName=…` comment above each `ENV <NAME>_VERSION=` line (Kiota, Bun) |
| `README.md` | Tag table, and how pnpm and Bun are installed and why |

## Build and publish

There is no CI in this repo and nothing to run before pushing: Docker Hub's automated build rebuilds every tag from
`main` on each merge and reports a `ci/dockercloud-stage (/<major>)` status on the merge commit. Pull requests get no
build, so a broken Dockerfile shows up only after merge, in those statuses: build a changed directory locally with
Docker before merging it. The image layers run as the `circleci` user, so anything written outside its home needs
`sudo` or a directory `chown`ed to `circleci` first, as the Bun install does.

Renovate opens pull requests for digest, patch and minor bumps and does not automerge them; majors stay disabled.

## Conventions

- **ADR before architecture.** A change to what every image installs, a different base than `cimg/node`, or a change to the tag scheme needs an ADR in `docs/decisions/`, committed in the same PR as the code. Routine Renovate bumps and a new Node.js line copied from the last one need none.
- **A new Node.js line** needs more than a folder: the folder-to-tag mapping lives in Docker Hub, which builds a new
  folder only once someone with admin on the `tibber` Docker Hub organisation adds its build rule. Add the folder, its
  row in the README's tag table, and check what the new `cimg/node` dropped against its sibling (Corepack, for 26).
