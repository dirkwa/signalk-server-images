# Agent guide — signalk-server-images

This repo builds unofficial Docker images of [SignalK/signalk-server](https://github.com/SignalK/signalk-server). It is a **builder**, not a fork — no SignalK source lives here.

## Mental model

Three streams, three workflows, one Dockerfile that branches on a build arg:

| Workflow | Trigger | Source mode | Output tag |
|---|---|---|---|
| `build-latest.yml` | every 6 h | `SIGNALK_SOURCE=npm` + `SIGNALK_VERSION=<semver>` | `:latest`, `:vX.Y.Z` |
| `build-beta.yml` | every 6 h (+30 min) | `SIGNALK_SOURCE=npm` + beta version | `:beta`, `:vX.Y.Z-beta.N` |
| `build-master.yml` | every 3 h | `SIGNALK_SOURCE=git` + `SIGNALK_GIT_REF=master` | `:master`, `:master-<sha7>` |
| `build-dirkwa.yml` | every 3 h (+45 min) | `SIGNALK_SOURCE=local` (a pre-staged dir) | `:dirkwa`, `:dirkwa-<sha7>` |
| `manual.yml` | workflow_dispatch | any | pinned tag |

Every scheduled workflow is a **no-op when upstream hasn't moved.** The shape is: resolve upstream identity (npm dist-tag, GH release tag, commit SHA, or composite SHA tuple), compare to a committed state file, exit early if equal. Re-runs cost ~5 s of CI when nothing changed.

**Gotcha: the state gate keys on the UPSTREAM source, NOT this repo.** A change to the `Dockerfile` (or anything else in this repo) does **not** move the state key, so the next scheduled run skips the build and your Dockerfile change never reaches a published image — even though the run reports "success". To force a rebuild after a Dockerfile change, move the composite key: for `:dirkwa`, add/bump a PR in the `PRS:` env (its SHA feeds the composite); for `:latest`/`:beta`/`:master`, wait for the upstream tag/SHA to move or reset the relevant `state/*.txt`. (This bit us on the libnss-mdns change 2026-07 — the Dockerfile edit sat on main unbuilt until PR 2812 was added to `PRS:`.)

**Gotcha: `force` rebuilds from the layer cache.** The build jobs use the GitHub Actions BuildKit cache (`type=gha`, one scope per platform, shared by all variants). With the source unchanged, the `npm install` layer is a cache hit. A forced `:dirkwa` build then keeps every dependency at the version it resolved first, even after a newer release that the range allows (upstream commits no lockfile). To take new npm releases without a stack change, dispatch `build-dirkwa` with `no_cache` (implies `force`). This hit @signalk/mdns 2.0.2 on 2026-12-08: the forced build still shipped 2.0.1.

### Two build patterns

The npm-mode workflows (`build-latest`, `build-beta`, `manual`) build multi-arch in a single buildx pass using `.github/actions/build-and-push`. QEMU emulation is fine there because the `signalk-server` npm tarball ships the admin UI pre-built, so the in-container `npm install` does no JS/TS compilation — just unpacks and resolves dependencies, both of which emulate cheaply.

The source-build workflows (`build-master`, `build-dirkwa`) fan out across **native runners** (`ubuntu-latest` for amd64, `ubuntu-24.04-arm` for arm64) using `.github/actions/build-and-push-arch`, then a final `merge` job assembles a manifest list with `docker buildx imagetools create`. Native runners are mandatory here because `vite build` of `@signalk/server-admin-ui` pulls in `rolldown`, whose native bindings do not resolve under QEMU — `npm install` "succeeds" but the bindings for the emulated platform never install, so `vite build` then dies with `MODULE_NOT_FOUND` for the arm64 binding when emulated on amd64.

The source-build workflow shape is `prepare → build (matrix) → merge`:

1. **`prepare`** (single runner): resolves upstream identity, applies the state gate, optionally clones master and merges PR branches (dirkwa only), uploads the resulting tree as an `actions/upload-artifact@v4` artifact.
2. **`build`** (matrix, one job per platform on its native runner): downloads the prepared source if applicable, builds + pushes a single-arch image **by digest only** (no tag), uploads the digest as an artifact for the merge job to pick up.
3. **`merge`** (single runner): downloads both digest artifacts, calls `docker buildx imagetools create` with both digests under the same tag, then commits the state-file update via `scripts/commit-state.sh`.

Matrix job outputs cannot reliably aggregate across matrix entries — GitHub keeps the last entry's value rather than merging — so the per-arch digest passes through an `actions/upload-artifact` round-trip rather than a job output.

## Things that look wrong but aren't — read before "fixing"

- **The `cp -rf node_modules/@signalk/* node_modules/signalk-server/node_modules/@signalk/` shuffle.** The admin UI walks the *nested* `node_modules/signalk-server/node_modules/` tree to discover workspace packages. Hoisting (which npm does by default) breaks it. Mirrors upstream's `Dockerfile_rel`.
- **No avahi-DAEMON in the image, but `libnss-mdns` IS included.** Two different mDNS directions, don't conflate them. (1) signalk-server ANNOUNCING itself uses pure-JS `@astronautlabs/mdns` (raw UDP multicast) — needs no avahi; running a second daemon would waste ~80 MB and (under `--network=host`) collide with the host's avahi on UDP 5353. So we do NOT install `avahi-daemon`. (2) signalk-server / a plugin RESOLVING another device's `.local` name (e.g. `dns.lookup('shelly-xxxx.local')`) goes through glibc NSS — pure-JS mDNS never intercepts `getaddrinfo()`, so without an NSS mDNS module any `.local` lookup returns `EAI_AGAIN`. The fix is `libnss-mdns` + the `mdns4_minimal` line in `/etc/nsswitch.conf`, installed with `--no-install-recommends` so `avahi-daemon` (a Recommends, not a Depends) does NOT come along — only the NSS module + avahi client libs (~144 KB, NO daemon, NO 5353 binder). The module resolves via the HOST's avahi over a bind-mounted `/run/avahi-daemon/socket` (the installer Quadlet mounts it, with `--userns=keep-id` so the socket peer creds match; plain-Docker users add a `volumes:` line). So: client library yes, daemon no. Do NOT "fix" this by removing `libnss-mdns` (breaks `.local` resolution) NOR by adding `avahi-daemon` (the conflict the old note rightly warned about).
- **No bluez in the image.** Ubuntu 26.04's `bluez` package grabs GID 991, colliding with our `docker` group. BLE plugins should bind-mount host `/run/dbus` and use the host's bluez stack — documented in README. The client library `libdbus-1-3`, which bluez would have pulled in, IS installed: native programs the server runs (an `execute` connection with BLE code on the Rust `dbus` crate) fail to start with `libdbus-1.so.3: cannot open shared object file` without it. Library only, no daemon, no group.
- **Both `podman` and `docker-ce-cli` ship.** Plugins like `signalk-container`, `signalk-questdb`, `signalk-grafana` drive a bind-mounted host socket. Some hosts run docker, some podman; shipping both lets either work. Adds ~145 MB, intentional. Mirrors upstream PR #2695.
- **`npm install`, not `npm ci`, on the git source path.** signalk-server gitignores `package-lock.json`. There's no lockfile to ci against. Do not "fix" this by trying to use `npm ci`.
- **`npm pack --workspaces` writes into the source dir, not `--pack-destination=`.** The `--pack-destination` flag ENOENTs on the first workspace tarball due to an npm race. Pack into source dir, then `mv ./*.tgz /tmp/skpack/`. Mirrors upstream's `build-docker.yml`.
- **The BuildKit cache mount has `sharing=locked`, not `shared`.** Concurrent runs serialize on the cache to avoid corruption. Don't change to `shared`.
- **No `npm cache clean -f` at the end of install.** The cache lives in the mount, not the layer. Cleaning would just force a re-download next run.
- **`sysstat` is in the apt list.** Ships `mpstat`/`iostat`/`pidstat` for per-core and per-device diagnostics that `procps` can't produce non-interactively. `/proc/stat` is not PID-namespaced, so `mpstat -P ALL 1` reports real **host-wide** per-CPU stats from inside the container (incl. `%steal`/`%iowait` per core — useful on Pi/VM hosts) without `--pid=host`. `procps` (already present) only gives the aggregate via `vmstat` or a curses `top`. The `sysstat` collector timer/cron is off by default; we only use the CLIs ad-hoc. ~1-2 MB, no daemon.
- **`uidmap` is in the apt list.** Without `newuidmap`/`newgidmap`, in-container rootless podman fails its first real call with `newuidmap: executable file not found in $PATH`. Cheap to install (~85 KB), removes a confusing error.
- **`fuse-overlayfs` is in the apt list.** Insurance for hosts whose backing filesystem (ZFS, some btrfs configs, eCryptfs) refuses kernel overlayfs. When podman picks up the binary it routes overlay-driver storage through userspace FUSE instead of falling back to `vfs` (which copies layers and is unusably slow). Cheap (~150 KB), no harm to hosts that don't need it.
- **`/etc/containers/containers.conf` ships in the image.** Sets the default podman service destination to `unix:///var/run/docker.sock`, so `podman info` etc. work out of the box when the host socket is bind-mounted — no `CONTAINER_HOST` env needed. Pairs with the rootless fallback in dirkwa/signalk-container (commit 3d97e69).
- **The project-scoped `.npmrc` with `allow-scripts[]=@canboat/canboatjs` in the install stage.** npm >= 12 (pulled in by `npm install -g npm@latest`) skips dependency lifecycle scripts unless approved, and canboatjs's install script (`node-gyp rebuild || echo ...`) swallows the skip silently — that shipped images (2026-07) where canbus-canboatjs could not open can0 because `build/Release/canSocket.node` never got compiled. The `.npmrc` entry is the only accepted mechanism (`--allow-scripts` on the CLI errors with EALLOWSCRIPTS for project installs), and it is deliberately **targeted and project-scoped**: runtime appstore plugin installs happen in `/home/node/.signalk` and stay gated by npm 12 — a plugin needing a native build step at install time will not compile it there. That is a known, accepted consequence; do NOT "fix" it by setting `dangerously-allow-all-scripts` image-wide. An assertion in the install stage fails the build loudly if the addon ever goes missing again: it accepts a compiled `build/Release/canSocket.node` (canboatjs 3) or, failing that, requires that the prebuilt node-gyp-build picks for the build machine loads (canboatjs 4 ships prebuilds for linux x64/arm64/armv7 and leaves `build/Release` empty there).
- **canboat tools land in `/opt/canboat` with only three symlinks into `/usr/local/bin`, not a `PATH` entry — and only when `INSTALL_CANBOAT=1` (`:dirkwa`).** Deliberate on both counts. Symlinking exactly `analyzer`, `actisense-serial`, `candump2analyzer` means no other tool in the tarball can ever shadow a system binary. The `analyzer` name specifically is what signalk-server's `commandExists('analyzer')` probe checks to un-grey the native N2K connection options in the admin UI — renaming or relocating that symlink silently removes the option. The build-arg gate (default off) exists because the block sits in the shared base stage: unconditional install would change the connection editor in `:latest`/`:beta`/`:master`, which mirror upstream. `can-utils` is installed inside the same gated RUN, not the core apt list, for the same reason.
- **Bundled plugins are MOVED into `node_modules/signalk-server/node_modules/`, and the parent `node_modules/` copy is deleted.** Not redundant with the `@signalk` shuffle above — it is the same trap for a different reason. `extra-packages/` tarballs install into `/home/node/signalk/node_modules/`, which the server **never scans for plugins**: `getModulePaths()` returns exactly `configPath/node_modules` (`~/.signalk`) and `appPath/node_modules`, and `appPath` is the signalk-server *package* root, not the directory containing it. A plugin left in the parent is invisible — no error, no log line, it simply never loads. The `BUNDLE_PLUGINS` loop moves it and then **asserts** the destination exists even when the source was absent, so a pack step that silently staged nothing fails the build instead of shipping an image quietly missing the plugin.
- **`PLUGINS_WITH_UPDATE_DISABLED` is set for every bundled package.** It pairs with `BUNDLE_PLUGINS`: a bundled plugin still appears in the App Store, and one built from a branch carries upstream's own version string, so any later published release reads as an available update — and accepting it installs into `~/.signalk/node_modules`, which is scanned FIRST and therefore **shadows the bundled copy from the next restart on**, silently reverting whatever the branch added. The env var only greys out the button; a deliberate install still wins, which is the intended escape hatch once a real release carries the change. Set it alongside `BUNDLE_PLUGINS`; `build-dirkwa.yml` does so for its `PLUGIN_PRS` and `PLUGIN_BRANCHES`.
- **State files live in `state/*.txt` and are committed by the workflows themselves.** Not a GHA cache, not a repo variable, not an issue body. The git history is the audit trail. Concurrent commits use `scripts/commit-state.sh` which pulls --rebase + retries up to 5 times.

## Conventions the maintainer has set

- **Commits**: Angular conventional commit format (`fix(workflows): ...`, `feat(dirkwa): ...`, `chore(state): ...`).
- **No Co-Authored-By trailers, no "Generated with Claude Code" attribution** anywhere — commit messages, PR bodies, comments, doc files.
- **Never push without explicit "push" or "merge" instruction.** Commit ≠ push.
- **Never create PRs without explicit instruction.** This repo is direct-to-main; no PR flow.
- **Never auto-commit or auto-trigger workflows on the maintainer's behalf** unless asked.
- **No emojis** in any output — commits, file contents, comments — unless explicitly asked.

## When you need to change something

- **Adding/removing a PR from the `:dirkwa` stack** → edit the `PRS:` env in `.github/workflows/build-dirkwa.yml`. That's the only source of truth for PRs (the stack also carries `BRANCHES:` for changes with no upstream PR and `N2K_SIGNALK_*` for an unreleased server dependency — all three feed the same composite key). Composite state key auto-updates. PRs that get **merged upstream** are skipped automatically with a workflow warning (a merged PR's branch add/add-conflicts with the master that now contains it); the skip drops the PR's entry from the composite key, so the transition itself triggers the rebuild that picks the change up via master. Still remove merged PRs from `PRS:` when convenient — the auto-skip costs one API warning per run and hides them from the `io.dirkwa.signalk.prs` label either way.
- **Stripping a bundled package/webapp from a variant** → `STRIP_PACKAGES` build arg: space-separated npm names, removed at the END of the install `RUN` (same layer, so the bytes never ship; both the hoisted and the nested `node_modules/signalk-server/node_modules/` copies). Threaded through the `strip_packages` input of `.github/actions/build-and-push-arch`; currently only `build-dirkwa.yml` sets it (`@signalk/instrumentpanel @mxtommy/kip sk-ais-status-plugin`). Default empty = keep everything, so `:latest`/`:beta`/`:master` mirror upstream. Remember the state-gate gotcha above: the workflow edit alone does not trigger a rebuild.
- **Bundling a PLUGIN from an unreleased branch into a variant** → a pair of `<PLUGIN>_REPO`/`<PLUGIN>_REF` envs in the variant's workflow plus two build args. The envs name the fork branch and feed the composite key (so pushing to the branch triggers a rebuild); a `prepare` step packs the branch on the runner into `signalk-src/extra-packages/` (pack there rather than in the image, so a plugin whose `prepack` builds assets needs no toolchain in the image). Then `bundle_plugins` (→ `BUNDLE_PLUGINS`) moves it into the nested tree and asserts it landed, and `plugins_with_update_disabled` (→ `PLUGINS_WITH_UPDATE_DISABLED`) greys out its App Store update button — set both together, see the note above for why. Both build args default empty, so a variant that sets neither is untouched. For open plugin PRs, `:dirkwa` uses the `PLUGIN_PRS` env instead (`owner/repo#number` specs): each PR head feeds the composite key, is built and packed on the runner, and its package name goes into both build args automatically; a merged PR is skipped with a warning. A change that is merged but not released yet goes in `PLUGIN_BRANCHES` instead (`owner/repo@ref` specs, e.g. `SignalK/signalk-to-nmea2000@master`): bundled the same way, with the ref's head SHA in the composite key; drop the entry once a release carries the change.
- **Bumping the SignalK minimum stable version** → `MIN_VERSION` in `build-latest.yml`. Workflow refuses to build below it.
- **Changing the base image (Ubuntu / Node)** → top of `Dockerfile`. Dependabot will eventually offer base-image bumps as PRs.
- **Adding a new image variant (e.g. `:nightly` from a feature branch)** → copy `build-master.yml`, change the env, ref, and tag. Reuse `.github/actions/build-and-push` and `scripts/commit-state.sh`.
- **Anything that changes the install logic** → also smoke-test all three source modes (`npm`, `git`, `local`) locally with `docker build --build-arg SIGNALK_SOURCE=...`. The `local` mode needs `./signalk-src/` populated; an empty dir with just `.keep` is the placeholder that lets the `COPY` succeed for `npm`/`git` modes.

## Pitfalls / scars

- **GHCR ACL stuckness.** If you flip a package's "Repository source" or visibility, per-platform manifests on already-pushed tags can keep the *old* ACL even when the index shows public. Symptoms: anonymous `tags/list` returns 200, anonymous index returns 200, anonymous per-arch manifest returns 404. Cure: delete the affected tag and re-push (workflows re-push fine). Tags with >5000 downloads can't be deleted — overwrite them by re-running the workflow with a state-file reset.
- **Workflow `permissions: packages: write` is clamped by repo default.** Repo's `Settings → Actions → Workflow permissions` must be set to "Read and write" (we set it via `gh api -X PUT /repos/.../actions/permissions/workflow`). Without that, GHCR push 401s even though the YAML claims write.
- **GitHub package settings UI lags reality** — deleted tags can keep showing up in the "install" snippet for several minutes after deletion. Trust `gh api /user/packages/.../versions`, not the page.
- **Concurrent state-file pushes race.** Two workflows finishing within the same window of each other will conflict. `scripts/commit-state.sh` handles this with rebase+retry. Don't simplify back to plain `git push`.

## Verification

Local smoke build:
```bash
docker build --build-arg SIGNALK_SOURCE=npm --build-arg SIGNALK_VERSION=2.27.0 -t sk:test .
docker run --rm -p 13000:3000 sk:test
curl -sS http://localhost:13000/signalk | jq .endpoints
```

Anonymous-pull check against GHCR:
```bash
TOKEN=$(curl -sS "https://ghcr.io/token?service=ghcr.io&scope=repository:dirkwa/signalk-server:pull" | jq -r .token)
curl -sS -H "Authorization: Bearer $TOKEN" "https://ghcr.io/v2/dirkwa/signalk-server/tags/list" | jq .
```
