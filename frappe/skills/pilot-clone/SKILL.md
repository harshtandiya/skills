---
name: pilot-clone
description: >-
  Spin up, work inside, test, and safely tear down an isolated Frappe Pilot bench
  clone (APFS copy-on-write, own MariaDB, Redis, ports and Git checkouts)
  alongside an active bench. Use when starting parallel feature work,
  reviewing a PR, fixing CI failures on a specific app branch, or running isolated
  Python tests, Playwright E2E, or UI work without touching the main bench.
  Also use for "clone the bench", "spin up a test site for this PR", or
  "pilot clone-bench".
---

# Isolated Frappe Bench Clones with Pilot

Create a fast, low-memory, APFS copy-on-write clone of a multi-app Frappe v16+ bench (`~/pilot/benches/<name>`) with its own MariaDB database, Redis ports, web/socketio ports, assets, and Git checkouts.

Helper scripts live in [`scripts/`](scripts) and are symlinked into `~/.local/bin` (see [Install the scripts](#install-the-scripts)).

## Rules

1. **Scope lock:** Once the clone exists, do **all** file edits, `git`, `pilot`, `yarn`, and Playwright commands inside `~/pilot/benches/<name>`. Never edit `buzz_pilot` or `buzz_golden`.
2. **Node 24 in `PATH`:** Frappe v16+ requires Node >= 24. Before running `pilot` or `yarn`, verify `node -v`; if < 24, prepend the newest installed v24:
   ```bash
   export PATH="$(ls -d "$HOME"/.nvm/versions/node/v24.* | sort -V | tail -1)/bin:$PATH"
   ```
3. **Never drop unpushed work:** Pilot clones have independent `.git` repositories. Check uncommitted changes, unpushed commits on any branch, and stashes before `pilot drop`.
4. **Always disable `watch_apps_js` on clones** unless explicitly editing Frappe Desk bundles — keeping it off cuts idle clone RAM from ~2.68 GB to ~185 MB.
5. **Keep a clone until its PR merges, then drop it in the same turn.** A running clone costs ~185 MB, so do not stop it right after pushing: CI failures and review feedback need local runs in the same bench. When you see the PR merged, tear down (Section 6) yourself; do not end with "tell me when to drop it". `pilot-clone-prune` sweeps any merged clone that slips through.
6. **Keep `apps/frappe` shallow.** Never run plain `git fetch`, `git fetch origin` or `git pull` in a shallow Frappe repo. It downloads full history (~900 MB). Use `git fetch --depth=1 --no-tags origin <branch>`. Check with `git rev-parse --is-shallow-repository`.
7. **Ignore generated dirt.** Vite rewrites `dashboard/components.d.ts` and `dashboard/yarn.lock` on build. Discard them with `git checkout -- dashboard/components.d.ts dashboard/yarn.lock`; never commit them unless the change is intended.

---

## 0. Check If Already in a Worktree-Bound Bench (T3 Code / External Worktree)

Before creating a manual clone, check whether the current workspace is an external git worktree already bound to its own Pilot bench:

```bash
GIT_DIR="$(git rev-parse --git-dir 2>/dev/null || true)"
[ -n "$GIT_DIR" ] && [ -f "$GIT_DIR/pilot-bench" ] && cat "$GIT_DIR/pilot-bench"
```

- **If bound (e.g. a T3 Code worktree thread on `buzz`):** Do **not** create a second clone. Pilot automatically routes `pilot build`, `pilot migrate`, `pilot run-tests`, and `pilot list-apps` to the linked `wt-*` bench and its `default_site` with no `-b` or `--site` flag needed.
- **To manually bind/teardown/prune an external worktree** (single-app work on `buzz`):
  - `pilot-worktree-setup` — clones `buzz_golden` via APFS CoW, symlinks `apps/buzz` to the worktree, re-pins `@framework/ui`, builds changed `buzz` assets, clones `golden.localhost`, starts & migrates, and rolls back automatically on failure.
  - `pilot-worktree-teardown` — stops bench + detached `flow serve` children, drops sites (`--no-backup`), drops bench, and sweeps orphans.
  - `pilot-worktree-prune [--dry-run]` — drops any `wt-*` benches whose linked worktree directory no longer exists on disk.
- **When to use Sections 1–6 instead:** Multi-app edits (e.g. `buzz` + `bwh_payments` together) or standalone clones without an external git worktree.

---

## 1. Pick the Source Bench

Run `pilot ls` to see available benches:
- **Prefer `buzz_golden` + `golden.localhost`** (clean `develop`/`main` baseline): pure APFS CoW cloning takes **~19s and ~29 MiB** physical disk for the bench (~21s / ~355 MiB for the site).
- **Check golden is fresh first.** If it was refreshed more than a day ago, run `pilot-golden-refresh` (Section 7) before cloning:
  ```bash
  echo "golden age: $(( ($(date +%s) - $(cat ~/pilot/benches/buzz_golden/.last-refreshed 2>/dev/null || echo 0)) / 3600 ))h"
  ```
- **Fallback (no golden bench):** Clone from `buzz_pilot` + `buzz.localhost`, passing `--branch current --app-branches <target_app>=<branch>`.
  - **Only `--branch current` is safe for a shallow `frappe`.** `--branch default`, `--branch <name>` and `--app-branches frappe=<name>` all run `git fetch origin +refs/heads/<branch>:...` with no `--depth` (`pilot/core/bench/cloning/branches.py`), which unshallows Frappe (~100s + ~900 MB). Override only the app you work on, e.g. `--app-branches buzz=<branch>`.

Pick a short, descriptive clone name `<name>` (e.g., `pr-801`, `feat-checkin`, `ci-payments`). Its site will be `<name>.localhost`.

---

## 2. Create the Clone

### Path A: From `buzz_golden` (Recommended — Fastest, ~40s total)

```bash
NAME="<name>"
SITE="${NAME}.localhost"

# 1. Pure APFS CoW bench clone (~19s, ~29 MiB physical)
pilot -b buzz_golden clone-bench "$NAME" --branch current

# 2. Keep clone lean (~185 MB RSS instead of ~2.7 GB)
pilot -b "$NAME" set-bench-config watch_apps_js false
pilot -b "$NAME" processes disable frappe-flow_server 2>/dev/null || true

# 3. Clone baseline site (~21s, ~355 MiB)
pilot -b buzz_golden clone-site golden.localhost "$SITE" \
  --target-bench "$NAME" --admin-password admin
```

### Path B: From an Active Bench (When No Golden Bench Exists)

```bash
NAME="<name>"
SITE="${NAME}.localhost"
SRC="buzz_pilot"
SRC_SITE="buzz.localhost"
APP="<target_app>"       # e.g. buzz, bwh_payments, zoom_integration
BRANCH="<branch_name>"   # e.g. develop, or PR head branch

pilot -b "$SRC" clone-bench "$NAME" --branch current --app-branches "${APP}=${BRANCH}"
pilot -b "$NAME" set-bench-config watch_apps_js false
pilot -b "$NAME" processes disable frappe-flow_server 2>/dev/null || true
pilot -b "$SRC" clone-site "$SRC_SITE" "$SITE" \
  --target-bench "$NAME" --admin-password admin
```

---

## 3. Checkout Target Branch & Prep for Tests / Dev

### Checkout Branch (Path A)

`APP` is never `frappe` here (Rule 6).

```bash
APP="<target_app>"
APP_DIR="$HOME/pilot/benches/$NAME/apps/$APP"
BASE_SHA="$(git -C "$APP_DIR" rev-parse HEAD)"
```

For **PR review / CI fix**:
```bash
BRANCH="$(gh pr view <PR_NUMBER> --repo <org/repo> --json headRefName -q .headRefName)"
git -C "$APP_DIR" fetch origin "$BRANCH"
git -C "$APP_DIR" checkout -B "$BRANCH" "origin/$BRANCH"
```

For a **new feature**:
```bash
git -C "$APP_DIR" fetch origin develop   # or main for zoom_integration
git -C "$APP_DIR" checkout -b "feat/<slug>" origin/develop
```

**Conditional JS/asset rebuild (skip for backend-only branches!):**
```bash
CHANGED="$(git -C "$APP_DIR" diff --name-only "$BASE_SHA"..HEAD)"
if echo "$CHANGED" | grep -qE '(package\.json|yarn\.lock)'; then
  yarn --cwd "$APP_DIR" install --frozen-lockfile
fi
if echo "$CHANGED" | grep -qE '(^dashboard/|^frontend/|/public/|\.bundle\.)'; then
  pilot -b "$NAME" build --app "$APP"
fi
```

### Enable Test & Dev Config + Test Deps

`pilot clone-site` strips `allow_tests` and `developer_mode` from `site_config.json`. Always restore them:

```bash
python3 - "$HOME/pilot/benches/$NAME/sites/$SITE/site_config.json" <<'PY'
import json, sys
from pathlib import Path
p = Path(sys.argv[1])
sc = json.loads(p.read_text())
sc["allow_tests"] = 1
sc["developer_mode"] = 1
p.write_text(json.dumps(sc, indent=1) + "\n")
PY
```

For `buzz` Python tests (if `frappe_factory_bot` is not yet in `pyproject.toml` dev extras):
```bash
if ! "$HOME/pilot/benches/$NAME/env/bin/python" -c "import frappe_factory_bot" 2>/dev/null; then
  uv pip install --quiet --python "$HOME/pilot/benches/$NAME/env/bin/python" \
    "frappe-factory-bot @ git+https://github.com/harshtandiya/frappe_factory_bot.git"
fi
```

---

## 4. Start, Migrate, and Read Assigned Port

Each bench has its own Redis ports — **start the bench before running `migrate` or `run-tests`**. `pilot start` stays in the foreground, so run it as a background process:

```bash
pilot -b "$NAME" start
```

Read its auto-assigned `http_port` and wait until ready:
```bash
HTTP_PORT="$(python3 -c "import tomllib; print(tomllib.load(open('$HOME/pilot/benches/$NAME/bench.toml','rb'))['bench']['http_port'])")"
for _ in $(seq 1 30); do
  curl -sf -H "Host: $SITE" "http://127.0.0.1:$HTTP_PORT/" >/dev/null && break
  sleep 0.5
done
pilot -b "$NAME" frappe --site "$SITE" migrate
echo "Ready: http://$SITE:$HTTP_PORT  (Administrator / admin)"
```

---

## 5. Running Tests, E2E, and UI Dev Inside the Clone

- **Python unit/integration tests:**
  ```bash
  pilot -b "$NAME" frappe --site "$SITE" run-tests --module buzz.api.checkin.test_checkin
  # or entire app:
  pilot -b "$NAME" frappe --site "$SITE" run-tests --app "$APP"
  ```
- **Dashboard JS unit tests (`buzz`):**
  ```bash
  yarn --cwd "$HOME/pilot/benches/$NAME/apps/buzz/dashboard" test
  ```
- **Playwright E2E (`buzz`):**
  ```bash
  (cd "$HOME/pilot/benches/$NAME/apps/buzz" && \
    BASE_URL="http://$SITE:$HTTP_PORT" npx playwright test --project=setup && \
    BASE_URL="http://$SITE:$HTTP_PORT" npx playwright test <spec>)
  ```
- **Live UI / Vite HMR (`buzz`):**
  `dashboard/vite.config.ts` automatically proxies to the clone's `webserver_port` from `sites/common_site_config.json`. Just pick an unused Vite port (e.g. `8083`, `8085`) so it doesn't collide with `buzz_pilot`'s `:8080`:
  ```bash
  yarn --cwd "$HOME/pilot/benches/$NAME/apps/buzz/dashboard" dev --port 8083
  ```
  Or build static assets (`pilot -b "$NAME" build --app buzz`) and browse `http://$SITE:$HTTP_PORT` directly.

---

## 6. Safe Teardown

Tear down as soon as the PR is merged or the user asks (Rule 5). Not before CI is green.

**Easiest:** `pilot-clone-prune --dry-run`, then `pilot-clone-prune`. It drops only clones whose checked-out branches all have a merged PR, no open PR, and no uncommitted, unpushed or stashed work.

**By hand**, verify nothing would be lost first:

```bash
: "${NAME:?set NAME}"
for dir in "$HOME/pilot/benches/$NAME/apps/"*; do
  [ -d "$dir/.git" ] || continue
  dirty="$(git -C "$dir" status --porcelain -- . ':!dashboard/components.d.ts' ':!dashboard/yarn.lock')"
  unpushed="$(git -C "$dir" log --all --not --remotes --oneline)$(git -C "$dir" stash list)"
  if [ -n "$dirty" ] || [ -n "$unpushed" ]; then
    echo "STOP: $(basename "$dir") has uncommitted, unpushed or stashed work!"
    echo "$dirty$unpushed"
    exit 1
  fi
done
```

Once clean (or user explicitly approves discarding changes):
```bash
pilot-worktree-teardown --bench "$NAME" --no-prune
```

---

## 7. Keeping `buzz_golden` Fresh

`pilot-golden-refresh` fast-forwards every golden app to its upstream tip at depth 1, removes stray refs and tags, and runs `git gc`, so an accidental unshallow is undone (Frappe `.git` goes from ~1.1 GB back to ~29 MB). `pilot clone-bench` resets each clone's refspec to the default, so Rule 6 still applies inside clones. When anything changed, it runs `setup requirements`, `build`, starts the bench, migrates `golden.localhost`, stops it, and writes `.last-refreshed`. A lock stops two refreshes at once.

A daily launchd job runs it with `pilot-clone-prune` (see below). Run it by hand when golden is older than a day or `develop` gained migrations you need: `pilot-golden-refresh` (`--force` rebuilds even when nothing changed).

---

## Install the scripts

```bash
SKILL_DIR="<path to this skill>"
for s in "$SKILL_DIR"/scripts/*; do ln -sf "$s" "$HOME/.local/bin/$(basename "$s")"; done
```

Daily refresh and prune at 06:00 (launchd catches up after sleep):

```bash
cat > ~/Library/LaunchAgents/local.pilot-golden-refresh.plist <<PLIST
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0"><dict>
  <key>Label</key><string>local.pilot-golden-refresh</string>
  <key>ProgramArguments</key><array>
    <string>/bin/bash</string><string>-lc</string>
    <string>\$HOME/.local/bin/pilot-golden-refresh; \$HOME/.local/bin/pilot-clone-prune</string>
  </array>
  <key>StartCalendarInterval</key><dict><key>Hour</key><integer>6</integer><key>Minute</key><integer>0</integer></dict>
  <key>StandardOutPath</key><string>$HOME/Library/Logs/pilot-golden-refresh.log</string>
  <key>StandardErrorPath</key><string>$HOME/Library/Logs/pilot-golden-refresh.log</string>
</dict></plist>
PLIST
launchctl bootstrap "gui/$(id -u)" ~/Library/LaunchAgents/local.pilot-golden-refresh.plist
```
