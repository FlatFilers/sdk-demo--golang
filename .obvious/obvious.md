# FlatFilers/sdk-demo--golang — Agent Guide

Single-file Go web app demonstrating Flatfile SDK embedding: it signs an HS256
JWT containing the embed id and user email, then serves `frontend/index.html`
as a Go template with the token injected into the page.

## Stack

| Layer | Technology |
|---|---|
| Language | Go (module `gitlab.com/Littrell/go-jwt-sign-example`, `go 1.16` directive; built/verified with Go 1.27.0) |
| Web server | `net/http` stdlib + `html/template` |
| Auth | `github.com/gbrlsnchs/jwt/v3` (HS256 signing) |
| Frontend | Static HTML; Flatfile SDK loaded from `unpkg.com` CDN |
| Services | None — no database, no cache, no Docker |

## Commands

| Task | Command |
|---|---|
| Install deps | `go mod download` |
| Run dev server | `go run main.go` (from repo root — it reads `./frontend/index.html`) |
| Build | `go build -o sdk-demo .` |
| Vet | `go vet ./...` |
| Format check | `gofmt -l .` (empty output = clean) |
| Tests | `go test ./...` (repo has no test files) |

The server listens on **port 3000** → http://localhost:3000
Note: README says port 4242 — that is outdated; `main.go` binds `:3000`.

## Credentials

`main.go` hardcodes two placeholders that must be replaced for a real integration:

- `YOUR_EMBED_ID` — Flatfile embed id (becomes the JWT `embed` claim)
- `YOUR_PRIVATE_KEY` — HS256 signing key

The server runs and renders correctly with the placeholder values. Real
credentials (from https://app.flatfile.io) are only required to launch the
actual Flatfile importer in the browser.

## Codebase map

Inlined here (tiny repo: one top-level directory, no sub-apps).

| Path | Purpose |
|---|---|
| `main.go` | The entire server: JWT payload struct, HS256 signer, HTTP handler, template render |
| `frontend/index.html` | Demo page: "Import Data" button, Flatfile SDK bootstrap, token read from template |
| `go.mod` / `go.sum` | Module definition and dependency lockfile |
| `README.md` | Three-step setup instructions (embed, credentials, run) |
| `.gitignore` | Empty |

## Local Verification Summary (2026-08-24)

- `go build` — OK; `go vet ./...` — OK; `gofmt -l .` — clean; `go test ./...` — no test files
- Primary flow: `GET /` → HTTP 200 (1172 bytes); rendered page contains an HS256 JWT whose signature was cryptographically verified against the configured key; payload `{"embed":"YOUR_EMBED_ID","sub":"your.user@email.com"}`
- Headless Chrome loaded the page, fetched the Flatfile SDK script from unpkg, and executed the page's `console.log(token)`; screenshot captured (1280x800 PNG)
- Boundary: launching the real Flatfile importer requires live embed credentials (external SaaS) — not verifiable locally

## Sandbox snapshot

- Snapshot ID: `n4jkurcysr7rgj2krz5c:default`
- Captured: 2026-08-24T16:42:12.307Z
- Contains: Go 1.27.0 (`/usr/local/go`, on PATH), module cache, headless Chrome + runtime libs, prebuilt binary, onboarding evidence

Full runbook for bringing local dev up again: `.obvious/skills/local-dev/SKILL.md`.
