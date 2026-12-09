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

## Rules

1. **Scope lock:** Once the clone exists, do **all** file edits, `git`, `pilot`, `yarn`, and Playwright commands inside `~/pilot/benches/<name>`. Never edit `buzz_pilot` or `buzz_golden`.
2. **Node 24 in `PATH`:** Frappe v16+ requires Node >= 24. Before running `pilot` or `yarn`, verify `node -v`; if < 24, prepend:
   ```bash
   export PATH="$HOME/.nvm/versions/node/v24.20.0/bin:$PATH"
   ```
3. **Never drop unpushed commits:** Pilot clones have independent `.git` repositories. Always check `git status` and unpushed commits before running `pilot drop`.
4. **Always disable `watch_apps_js` on clones** unless explicitly editing Frappe Desk bundles — keeping it off cuts idle clone RAM from ~2.68 GB to ~185 MB.

---

## 1. Pick the Source Bench

Run `pilot ls` to see available benches:
- **Prefer `buzz_golden` + `golden.localhost`** (clean `develop`/`main` baseline): pure APFS CoW cloning takes **~19s and ~29 MiB** physical disk for the bench (~21s / ~355 MiB for the site).
- **Fallback (no golden bench):** Clone from `buzz_pilot` + `buzz.localhost`, passing `--branch current --app-branches <target_app>=<branch>`.
  - **Do NOT use plain `--branch default` when `frappe/.git` is a shallow clone** — Pilot's `git fetch` will unshallow ~770 MB of Frappe history (~100s + extra disk).

Pick a short, descriptive clone name `<name>` (e.g., `pr-801`, `feat-checkin`, `ci-payments`). Its site will be `<name>.localhost`.

---

## 2. Create the Clone

### Path A: From `buzz_golden` (Recommended — Fastest, ~40s total)

```bash
export PATH="$HOME/.nvm/versions/node/v24.20.0/bin:$PATH"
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
export PATH="$HOME/.nvm/versions/node/v24.20.0/bin:$PATH"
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

For **PR review / CI fix**:
```bash
APP="<target_app>"
BRANCH="$(gh pr view <PR_NUMBER> --repo <org/repo> --json headRefName -q .headRefName)"
APP_DIR="$HOME/pilot/benches/$NAME/apps/$APP"
BASE_SHA="$(git -C "$APP_DIR" rev-parse HEAD)"

git -C "$APP_DIR" fetch origin "$BRANCH"
git -C "$APP_DIR" checkout -B "$BRANCH" "origin/$BRANCH"
```

For a **new feature**:
```bash
APP="<target_app>"
APP_DIR="$HOME/pilot/benches/$NAME/apps/$APP"
git -C "$APP_DIR" fetch origin
git -C "$APP_DIR" checkout -b "feat/<slug>" origin/develop  # or origin/main for zoom_integration
```

**Conditional JS/asset rebuild (skip for backend-only branches!):**
```bash
CHANGED="$(git -C "$APP_DIR" diff --name-only "$BASE_SHA"..HEAD)"
if echo "$CHANGED" | grep -qE '(package\.json|yarn\.lock)'; then
  yarn --cwd "$APP_DIR" install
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

Each bench has its own Redis ports — **start the bench before running `migrate` or `run-tests`**. `pilot start` stays in the foreground, so run it as a background daemon:

```bash
# Start as background daemon / separate process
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

**Always verify no uncommitted or unpushed work exists first:**

```bash
for dir in "$HOME/pilot/benches/$NAME/apps/"*; do
  [ -d "$dir/.git" ] || continue
  dirty="$(git -C "$dir" status --porcelain)"
  unpushed="$(git -C "$dir" log --branches --not --remotes --oneline)"
  if [ -n "$dirty" ] || [ -n "$unpushed" ]; then
    echo "STOP: $(basename "$dir") has uncommitted or unpushed changes!"
    [ -n "$dirty" ] && echo "$dirty"
    [ -n "$unpushed" ] && echo "Unpushed: $unpushed"
    exit 1
  fi
done
```

Once clean (or user explicitly approves discarding changes):
```bash
pilot -b "$NAME" stop 2>/dev/null || true
pilot --yes -b "$NAME" drop-site "$SITE" --no-backup
pilot --yes drop --bench "$NAME"
```

---

## 7. Refreshing `buzz_golden` (Periodic Maintenance)

Run occasionally when `develop`/`main` has accumulated new commits or migrations:
```bash
export PATH="$HOME/.nvm/versions/node/v24.20.0/bin:$PATH"
for app in frappe zoom_integration bwh_payments buzz; do
  git -C "$HOME/pilot/benches/buzz_golden/apps/$app" pull --ff-only
done
pilot -b buzz_golden setup requirements
pilot -b buzz_golden build
# Start briefly to migrate golden.localhost, then stop so it uses 0 MB RAM:
pilot -b buzz_golden start &
PID=$!
sleep 4
pilot -b buzz_golden frappe --site golden.localhost migrate
pilot -b buzz_golden stop
wait "$PID" 2>/dev/null || true
```
