# EnvyOS agent notes

EnvyOS is MeshEnvy's mesh OS distro: pinned packages (MeshCore firmware, OTAFIX bootloader, motatool, peaky, envybot, mcmt-gateway) built and released together through `./envyos` (`scripts/envyos`). Package checkouts live under `packages/` (gitignored); recipes live in `packages-meta/<pkg>/`. See [`README.md`](README.md) and [`docs/`](docs/).

## MEMORY.md: read first, update always

[`MEMORY.md`](MEMORY.md) is the living source of truth for EnvyOS. Use it for context and keep it current.

**Read (start of task).** Before planning or coding on firmware, OTA, motatool, build scripts, bootloader, mesh routing, distro git workflow, or bench/dev setup, read `MEMORY.md`. Prefer it over chat history or assumptions about older repo shapes. If `MEMORY.md` and the code disagree, trust the code and fix `MEMORY.md` in the same change set.

**Update (before marking done).** Update `MEMORY.md` in the same commit/PR when you change anything below. Do not defer.

| Area | Examples |
|------|----------|
| Distro git | `envyos/main`, remotes, feature-branch workflow, open upstream PRs, PR-to-branch sync |
| Versioning | `MANIFEST.json`, `packages-meta/<pkg>/VERSION` (upstream-evN), `scripts/version.sh`, `-DFIRMWARE_VERSION` stamping |
| Packaging | `packages-meta/<pkg>/` recipes (`build.sh`, `PACKAGE`, `CHANGELOG.md`, `RELEASED`), `./envyos build` dispatch |
| Firmware tree | `packages/meshcore/` layout, env names, variant boards, `ENABLE_OTA` flags |
| OTA protocol | LoRa OTA ads/blocks, `ota` CLI, in-place delta apply, ExtraFS |
| Build outputs | `build/<branch>/bench/`, `releases/vX.Y.Z/`, `build/bases/` |
| motatool | `packages/motatool/` checkout; staged bench binary; `packages/motatool/scripts/seeder.sh` |
| Bootloader | `packages/adafruit-nrf52-bootloader/` checkout vs stock BL, which boards need OTAFIX |
| Mesh / routing | Repeater behavior, next-hop retry, conflict hotspots (`Mesh.cpp`, `CommonCLI.*`) |
| Bench / dev | Tag roles (seeder/router/client), flash paths, `motatool serve` wiring |
| Agent skills | `.claude/skills/{envyos-ota,envyos-scripts,envyos-meshcore,motatool,ota-greenfield}` |
| Greenfield breaks | Removed APIs, renamed paths, invalidated `.mota` or hex bases |

**Style.** Current state only, not a roadmap. Tables over prose; delete obsolete rows when breaking changes land. "Active threads" holds in-flight cross-cutting work only.

**Self-check.** Did I read `MEMORY.md` first? Did I change how firmware builds, OTA works, artifacts land, or the distro is versioned? Then update it now. Did I break, remove, or rename something? Update it and drop stale references.

## Upstream PR sync

`MEMORY.md` § Open upstream PRs lists the current PRs.

| Layer | Branch | Role |
|-------|--------|------|
| Distro | `envyos/main` | All features merged; bench builds |
| PR head | `feature/<name>` on MeshEnvy `origin` | Single feature; feeds the cross-fork upstream PR |
| Upstream | `dev`, `feature/ota-lora`, etc. | PR base on meshcore-dev / vk496 |

While a PR is open:

- Commits for that feature land on `envyos/main` and `feature/<name>`; push both.
- Commits for a different feature go on a separate branch and PR. Never cross-contaminate.
- After the upstream merge, stop pushing to `feature/<name>` and integrate the base into `envyos/main`.

Full workflow: [`.claude/skills/envyos-meshcore/SKILL.md`](.claude/skills/envyos-meshcore/SKILL.md).

## Commits

When asked to commit (including `/commit`), follow [`.claude/skills/commit/SKILL.md`](.claude/skills/commit/SKILL.md). Do not improvise a different workflow.

## Skills

| Skill | Use for |
|-------|---------|
| `envyos` | What EnvyOS is, for prose about the product |
| `envyos-meshcore` | Distro git workflow, `envyos/main`, upstream PRs, remotes |
| `envyos-freshen` | MeshCore `repeater-v*` integrate (`/envyos-freshen`) |
| `envyos-scripts` | `./envyos build`, recipes, publish, bench sequence |
| `envyos-package` | Package CLI contract for repos joining the distro |
| `envyos-ota` | LoRa OTA, `.mota`, device CLI, OTAFIX apply |
| `motatool` | Building, verifying, and serving `.mota` files |
| `ota-greenfield` | OTA is pre-deployment: no legacy or migration shims |
| `commit` | Scoped Conventional Commits |
