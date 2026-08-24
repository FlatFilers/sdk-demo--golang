---
name: local-dev
description: Bring up and verify the Flatfile SDK Go demo (sdk-demo--golang) in the repo sandbox
---

# Local dev — FlatFilers/sdk-demo--golang

Record of the 2026-08-24 onboarding run. Dev stack: single Go HTTP server on
port 3000, no external services.

## Environment (baked into snapshot `n4jkurcysr7rgj2krz5c:default`)

- Go 1.27.0 at `/usr/local/go`; `go` and `gofmt` symlinked into `/usr/local/bin`
- Module cache at `/home/user/go/pkg/mod` (deps pre-downloaded: `gbrlsnchs/jwt/v3 v3.0.1` + indirect)
- Headless Chrome at `/home/user/.local/share/choreographer/deps/chrome-linux64/chrome`
  - runtime libs extracted at `/home/user/.local/chrome-libs` (no root apt in sandbox)
  - required: `export LD_LIBRARY_PATH=/home/user/.local/chrome-libs/usr/lib/x86_64-linux-gnu:/home/user/.local/chrome-libs/lib/x86_64-linux-gnu`
- Prebuilt binary: `/home/user/bin/sdk-demo`
- Onboarding evidence: `/home/user/evidence/` (screenshot, browser console log, rendered page, server log)

## Start the app

1. `cd /home/user/work/sdk-demo--golang` — must run from repo root (template path is `./frontend/index.html`)
2. Check the port is free: `ss -tln | grep :3000` (kill stale server by PID if needed)
3. Start fully detached, or the exec session hangs:
   `setsid nohup go run main.go > /tmp/server.log 2>&1 < /dev/null &`
4. Wait for `Listening on :3000...` in the log
5. Verify: `curl -s -o /dev/null -w "%{http_code}" http://localhost:3000/` → 200

## Verify the primary flow

- `curl -s http://localhost:3000/` → HTML containing `const token = "<jwt>"`
- Verify the JWT: HMAC-SHA256 over `header.payload` with the key set in `main.go`
  (placeholder key is literally `YOUR_PRIVATE_KEY`); payload carries `embed` + `sub`
- Headless screenshot (with LD_LIBRARY_PATH above):
  `chrome --headless --no-sandbox --disable-gpu --enable-logging=stderr --window-size=1280,800 --virtual-time-budget=10000 --screenshot=/tmp/shot.png http://localhost:3000/`
- dbus errors in the Chrome console log are sandbox noise — ignore them

## Gotchas

- README claims port 4242; the actual port is 3000 (`main.go`)
- `go.mod` declares `go 1.16` — builds fine on Go 1.27, do not "upgrade" it
- No tests, no lint config, no Dockerfile, no CI in the repo
- Full Flatfile importer launch needs a real embed id + private key from
  app.flatfile.io — placeholders are sufficient for local render verification
- Never `pkill -f sdk-demo` — the pattern matches your own shell command line;
  kill by exact PID or use `pkill -f "bin/sdk-demo$"`
