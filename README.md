# EngageMate

A forkable, self-hosted Instagram Story engagement engine. Run it on your own computer or VM with your own Hermes or Codex account. EngageMate has no hosted signup, paid plans, checkout, telemetry or dependency on the original author's infrastructure.

It supports approved prospect sourcing, Story views/likes/replies, optional follow/unfollow, account-scoped encrypted sessions, warm-up, pacing, challenge stops and durable action receipts. Execution is disabled until you configure and validate your own installation.

**Start with [the self-hosting guide](docs/self-hosting.md).** It covers local/VM setup, generated owner keys, PostgreSQL migrations, your own runtime, proxies and bounded canaries. This is a community fork-and-run project under the MIT license; there is no hosted service or managed support offering.

```text
Local owner browser + Chrome extension
          |
Next.js workspace (private owner session)
          |
FastAPI control API -> your PostgreSQL <- scheduler
          |
Account worker + loopback execution MCP
          |
Your Hermes gateway OR the included stock Codex CLI adapter
```

| Path | Contents |
| --- | --- |
| `app/` | Next.js web app, owner setup, Drizzle migrations and web tests |
| `api/engagemate/` | Control API, scheduler, worker, reports and runtime adapters |
| `extension/` | Chrome session capture extension; localhost only by default |
| `deploy/` | Empty environment templates, healthcheck.py and owner Hermes profile |
| `scripts/setup.py` | Generates fresh private configuration for your fork |
| `scripts/run_service.py` | Starts local services using scoped configuration |
| `tests/` | Backend and deployment-contract tests |

## Quick start

Use Python 3.12, Node 22, PostgreSQL 16 and Chrome. Complete your own runtime login first.

```sh
python3.12 -m venv .venv
. .venv/bin/activate
pip install -r api/requirements.txt
npm --prefix app ci
python scripts/setup.py --runtime codex  # or hermes
```

Continue with the guide to start PostgreSQL, apply migrations and run services. Open `http://localhost:3030/setup` with the generated owner key. For a VM, use an SSH tunnel. All service ports stay private.

Load `extension/` as an unpacked extension in Chrome. To package for an origin you control:

```sh
ENGAGEMATE_WEB_ORIGIN=https://app.example.com python3 scripts/package_extension.py
```

The packager rejects credentials, wildcard origins and insecure non-loopback HTTP. Nothing trusts a public domain by default. Optional web origin, MCP OAuth URLs, email, proxy and retrieval providers must belong to you.

## Validation

```sh
pip install -r api/requirements-test.txt
PGCLIENTENCODING=UTF8 python -m pytest -q
npm --prefix app test
npm --prefix app run lint
npm --prefix app run build
cd app && npx tsc --noEmit
```

Database tests create throwaway databases using `PGHOST`/`PGPORT` and skip if PostgreSQL is unavailable. Never point tests at a database containing real account data. Run preflight, execution fixtures and bounded account-owned canaries before enabling Instagram actions.

### CI

Pull requests and pushes are checked by Crow CI, a Woodpecker-compatible server that runs on the maintainer's Mac. The pipeline in `.woodpecker.yaml` runs the same backend tests and web tests, build and type check as `.github/workflows/ci.yml`, against a disposable PostgreSQL 16 service, and posts a `ci/crow/...` status on the commit. The GitHub `CI` workflow also runs its backend and web jobs on every pull request and push to `main`, as it always has.

## Privacy

Only blank templates and synthetic fixtures belong in this repository. Owner access keys, agent authentication, Instagram sessions, browser profiles, screenshots, database backups and proxy credentials stay in ignored files on your machine. Read the [connection privacy disclosure](app/src/app/(marketing)/privacy/page.tsx) and [self-hosting guide](docs/self-hosting.md) before connecting an account.

## License

MIT. See [LICENSE](LICENSE).

## CI on Crow: one build per commit (2026-12-02)

Crow CI on the src box (https://ci.os.shawn-reddy.com) builds pull requests, manual
runs and pushes to the default branch. A push to any other branch no longer builds
on its own, because the pull request build already covers that commit. This halves
the builds per pull request and the GitHub API calls Crow makes for them.

## GitHub Actions is a by-hand fallback (2026-12-04)

`.github/workflows/ci.yml` repeats checks that Crow already runs, so it no longer starts on
pull requests or pushes and a commit is never built twice. The workflow is also switched off
in the repo's Actions settings. To use it when Crow is down, switch it on
(`gh workflow enable ci.yml`) and start it by hand (`gh workflow run ci.yml --ref <branch>`).
