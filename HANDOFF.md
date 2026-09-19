# obsidian-remote — context handoff

This file captures debugging notes from a separate Claude Code conversation
where we got `obsidian-remote` working in `~/assistant/docker-compose.yml`.
It exists to brief a fresh conversation on what's known so we don't re-derive
it.

## TL;DR for the next session

The deployed stack at `~/assistant/` was running
`ghcr.io/sytone/obsidian-remote:latest`, which is **stale** — it ships the
old xrdp/guacamole base and an Obsidian ~1.0 binary. Upstream HEAD has
already moved to KasmVNC + Obsidian 1.8.10. The right path forward for the
user is to:

1. Build from this repo's HEAD (`docker build .`) and switch the deployed
   `Dockerfile.obsidian-remote` to `FROM` that local image, OR change the
   compose `build:` to point at this repo. This alone likely resolves
   Issues #1 and #3 below (untested in HEAD) and gets them onto a current
   Electron + Obsidian.
2. File upstream PR for **Issue #2** (`--disable-software-rasterizer`) —
   confirmed still present in HEAD (`root/defaults/autostart`,
   `root/defaults/menu.xml`).
3. Verify whether Issues #1 and #3 reproduce on the KasmVNC base before
   filing those.

The user wants the **latest** Obsidian (newer than 1.8.10 if available).
Bumping `ARG OBSIDIAN_VERSION` in the Dockerfile is the lever — the
AppImage ships its own Electron, so this should be a one-line change as
long as the new AppImage's glibc/lib requirements are satisfied by
`baseimage-kasmvnc:debianbookworm`.

## What we observed (running the stale `:latest` image)

The stack: `~/assistant/docker-compose.yml`, service `obsidian-remote`,
which builds `~/assistant/build/Dockerfile.obsidian-remote` (a thin patch
layer FROM `ghcr.io/sytone/obsidian-remote:latest`). Vault mounted at
`/vaults/obsidian`, web UI at `:8080`/`:8443`.

Three distinct issues, each able to produce a usable-looking session with
no Obsidian visible:

### Issue 1: Obsidian launches as a 200×200 window in the top-left

Openbox has no application rule for Obsidian, so Electron's default window
geometry sticks. `xwininfo -root -tree` on display `:10` confirmed.

**Workaround applied downstream** (in `~/assistant/build/Dockerfile.obsidian-remote`):

```dockerfile
RUN sed -i 's|<applications>|<applications>\n  <application class="obsidian">\n    <maximized>true</maximized>\n    <focus>yes</focus>\n    <decor>no</decor>\n  </application>|' \
    /etc/xdg/openbox/rc.xml
```

**Upstream fix:** ship a `root/etc/xdg/openbox/rc.xml` (or merge into
existing one) with the application rule. Need to verify it's still needed
under KasmVNC's window-management defaults.

### Issue 2: Both `--disable-gpu` and `--disable-software-rasterizer`

Confirmed present in HEAD at `root/defaults/autostart` and
`root/defaults/menu.xml`:

```
sudo /squashfs-root/obsidian --no-sandbox --no-xshm --disable-dev-shm-usage --disable-gpu --disable-software-rasterizer
```

`--disable-gpu` makes Electron fall back to the software rasterizer.
`--disable-software-rasterizer` then disables that fallback. Combined,
Electron has nothing to render with — the window appears (correctly sized
once Issue #1 is fixed), but paints nothing. Screenshot of `:10` is
genuinely all-black even though `xwininfo` shows the obsidian window.

**Upstream fix (one-line):**

```diff
-sudo /squashfs-root/obsidian --no-sandbox --no-xshm --disable-dev-shm-usage --disable-gpu --disable-software-rasterizer
+sudo /squashfs-root/obsidian --no-sandbox --no-xshm --disable-dev-shm-usage --disable-gpu
```

In both `root/defaults/autostart` and `root/defaults/menu.xml`.

This is the cleanest, lowest-risk PR — drop it first.

### Issue 3: cached `obsidian-*.asar` becomes unloadable

On the `:latest` image (Obsidian ~1.0 + matching old Electron), Obsidian's
in-app updater downloads `obsidian-1.12.7.asar` to
`$XDG_CONFIG_HOME/obsidian/`. On next launch, the renderer fails with:

```
electron: Failed to load URL: app://obsidian.md/index.html with error: ERR_BLOCKED_BY_CLIENT
```

— black window, no recovery without manually deleting the asar. The
bundled Electron is too old to load the post-update asar.

**This issue is almost certainly mooted by HEAD** (Electron from the
1.8.10 AppImage should be able to load any asar Obsidian's updater
fetches). But the failure mode is worth a defensive measure anyway:

Two reasonable upstream improvements:
- Verify the cached asar's signature on load (not only at download time)
  and delete-and-redownload on mismatch.
- Provide an `OBSIDIAN_DISABLE_UPDATE=1` env var that skips the in-app
  updater and pins to the bundled asar — useful for users who want
  reproducible builds via image tag.

## Current downstream patches (reference)

The user's `~/assistant/build/Dockerfile.obsidian-remote` currently
contains workarounds for all three plus an unrelated guacamole-lite
timeout bump. The guacamole patch is irrelevant to the upstream KasmVNC
HEAD and should be dropped when the user migrates.

The user's `~/assistant/docker-compose.yml` also has
`extra_hosts: ["releases.obsidian.md:0.0.0.0"]` to forcibly block the
Obsidian update check — workaround for Issue #3, can be dropped after
migration.

## Suggested PR ordering

1. **Issue #2** (one-line sed across two files) — trivially correct, no
   tradeoffs. File first.
2. **Issue #1** if it reproduces on KasmVNC HEAD — small, isolated.
3. **Issue #3** as a defensive/feature improvement, only if the user wants
   to upstream it. Lowest priority since modern Electron likely doesn't
   exhibit the failure.

## What "running the latest" means concretely

- `ARG OBSIDIAN_VERSION=1.8.10` is the version pin. Check
  github.com/obsidianmd/obsidian-releases for the current latest, bump,
  rebuild. AppImage carries its own Electron so this is usually
  self-contained.
- If a newer AppImage refuses to start, the lib install line in the
  Dockerfile may need additions (`libnss3`, `libgtk-3-0`, etc. are
  already there; newer Electron sometimes needs `libgbm1`,
  `libasound2`).
- Sanity test path: `docker build -t obsidian-remote-dev . && docker run
  --rm -p 8080:8080 obsidian-remote-dev`, hit `localhost:8080`.
