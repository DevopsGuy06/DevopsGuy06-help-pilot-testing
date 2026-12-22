# Neomax Help Pilot: DevOps Learning Journey (public log)
### A Living Document / தொடர்ந்து வளரும் ஆவணம்

| | |
|---|---|
| **Owner** | DevopsGuy06 |
| **Repo** | `DevopsGuy06/DevopsGuy06-help-pilot-testing` |
| **Started** | November 2026 |
| **Last updated** | 2026-12-01 |
| **Languages** | English (professional) + தமிழ் (beginner explanation) |

> **Data rule / தரவு விதி:** Synthetic data only (`PILOT1001`, `PILOT1002`). No real PII, no real secrets in this repo or this document.
> உண்மையான வாடிக்கையாளர் தரவு அல்லது ரகசியங்கள் இங்கே இருக்கக்கூடாது.


> This is the public learning log of the pilot: what I built, what broke, and how I fixed it. All data is synthetic and every tool used is on a free tier.

---

## 1. Project at a glance / திட்டம் ஒரு பார்வையில்

| | English | தமிழ் |
|---|---|---|
| **What** | A Tamil-friendly web portal where a depositor logs in with OTP and sees their records (pilot, synthetic data). | OTP மூலம் login செய்து தங்கள் records பார்க்கும் தமிழ் web portal (pilot, போலி தரவு). |
| **Real goal** | Not the website itself. The goal is to learn how to build, test, secure, ship and observe it like a real company: DevOps/SRE. | Website முக்கியம் இல்லை. அதை ஒரு real நிறுவனம் போல build, test, secure, deploy, கண்காணிப்பது எப்படி என்று கற்பதே நோக்கம். |
| **Stack** | Python, Flask, Gunicorn, HTML/CSS/JS | |
| **Hosting** | Render Free Web Service | |
| **Constraints** | Everything free. Cloud dev environment (nothing installed locally). Synthetic data only. | எல்லாம் இலவசம். Local-ல் install தேவையில்லை. |

**Analogy / உவமை:** The app is a *biryani recipe*. DevOps is the *kitchen system*: quality checks (CI), sealed packing (Docker), warehouse (registry), CCTV and counter board (monitoring).
App என்பது ஒரு biryani recipe. DevOps என்பது அந்த kitchen-ஐ நடத்தும் முறை: தரச் சோதனை, பேக்கிங், கிடங்கு, CCTV.

---

## 2. Pipeline today / இன்றைய pipeline

```
Developer (GitHub Codespaces, browser)
   │  git push (feature branch)
   ▼
Pull Request ─► CI: [test] [security: Bandit + pip-audit] [docker: build + smoke test]
   │  all required checks green (branch protection)
   ▼
Merge to main ─► Render auto-deploy (live app)
              └─► Publish image workflow ─► ghcr.io (container registry)

Local observability (docker compose):
   app (/metrics) ─► Prometheus (collects) ─► Grafana (graphs)
```

---

## 3. Timeline / காலவரிசை

Status: ✅ done · 🟡 works locally, commit/verify pending · ⏸ paused · ⏳ planned

| # | Phase | Outcome | Status |
|---|---|---|---|
| 0 | Environment (Codespaces) | Linux dev box in browser, no install | ✅ |
| 1 | Git + Pull Request workflow | Safe change process | ✅ |
| 2 | Automated tests (pytest) | 5 tests: auth, authorization, metrics | ✅ |
| 3 | CI (GitHub Actions) | Robot runs checks on every PR | ✅ |
| 4 | Security scan + secrets fix | Hardcoded secrets moved to env vars | ✅ |
| 5 | Branch protection | Red CI cannot be merged | ✅ (verify `docker` check is Required) |
| 6 | Docker | App packaged, smoke-tested in CI | ✅ |
| 7 | Container registry (GHCR) | Image auto-published on merge | ✅ (verify package is Public, `docker pull` test) |
| 8a | Metrics endpoint | `/metrics` with `http_requests_total` | ✅ |
| 8b | Prometheus + Grafana (compose) | Target UP, status-code rate graph, `up` outage experiment | ✅ merged to `main` |
| 9 | Alerting (Prometheus alert rules) | Service-down and 429-spike alerts; Pending → Firing → recovery validated | ✅ merged to `main` |
| 9b | AI log explainer (Gemini free tier, synthetic logs) | Explored; Google Cloud billing declined (free-only rule) | ⏸ paused, script not committed |
| 10 | Grafana dashboard + structured JSON logs | | ⏳ (dashboard optional, see §10) |
| 11 | Alertmanager notifications (email/Slack/Telegram) | | ⏳ |
| 12 | Kubernetes (kind), Terraform, SRE/incident, AI-assisted RCA | | ⏳ |

---

## 4. Phase details / ஒவ்வொரு phase விளக்கம்

### Phase 0: Environment (GitHub Codespaces)
- **Problem:** Keep the setup identical and disposable, with nothing installed locally. / Local-ல் எதுவும் install செய்யாமல் தொடங்க வேண்டும்.
- **Solution:** Codespaces gives a Linux machine with VS Code in the browser.
- **தமிழ்:** மேகத்தில் (cloud) ஒரு laptop. Browser திறந்தால் போதும்.
- **Cost guardrails:** Free monthly quota only (check GitHub billing page for current numbers). Keep spending limit at $0, do not add a payment method, **Stop the codespace after work**.
- **Skill shown:** Worked in cloud development environments (GitHub Codespaces).

### Phase 1: Git and Pull Request workflow
- **Analogy:** `main` = the final submitted notebook. A *branch* = rough copy. A *Pull Request* = "can I add my rough-copy changes to the final notebook?" CI = the teacher (a robot) who checks.
- **தமிழ்:** `main` = இறுதி notebook. Branch = rough copy. Pull Request = "என் மாற்றங்களை final-ல் சேர்க்கலாமா?" என்ற கோரிக்கை. CI = சோதிக்கும் ஆசிரியர் (robot).
- **Cycle:** `git switch -c <branch>` → edit → `git add` → `git commit` → `git push` → open PR → CI green → merge → `git switch main` → `git pull` → delete merged branch.
- **Why:** Broken code never reaches `main`, and `main` auto-deploys to Render.
- **Outcome:** Multiple PRs merged (CI, security, secrets, Docker, GHCR, metrics).
- **Skill shown:** Followed branch-and-PR workflow with automated checks.

### Phase 2: Automated tests (pytest)
- **Concept:** Replace manual "login as PILOT1001, try PILOT1002" with code that runs in 1 second. / கையால் செய்யும் சோதனையை code ஆக்கி தானாக ஓட வைப்பது.
- **Tests (5):** health OK · depositor data needs login (403) · admin dashboard needs login (403) · wrong OTP rejected (401) · `/metrics` works.
- **Reading a test:** Arrange (fake browser) → Act (send request) → Assert (expected result).
- **Why:** Detects regressions, and CI needs tests to be useful.
- **Skill shown:** Wrote automated authentication/authorization tests (pytest) for OTP login, admin protection and metrics.

### Phase 3: CI (GitHub Actions)
- **Concept:** Every PR triggers a fresh Linux machine that installs dependencies and runs checks. If a step fails, later steps are skipped.
- **தமிழ்:** ஒவ்வொரு PR-க்கும் ஒரு புதிய machine தானாக சோதனைகளை ஓட்டும்.
- **File:** `.github/workflows/ci.yml` (must be inside `workflows/`).
- **Jobs:** `test` (pytest), `security` (Bandit + pip-audit), `docker` (build image, run container, `curl --fail /api/health`).
- **Proof:** A deliberately broken test turned the PR red and the merge button was blocked (screenshot kept).
- **Skill shown:** Designed CI pipeline in GitHub Actions with automated tests, SAST, dependency scan and container smoke test.

### Phase 4: Security scan and secrets management
- **Found by Bandit:** hardcoded `secret_key`, hardcoded admin password, `host="0.0.0.0"`.
- **Fix:** `SECRET_KEY`, `ADMIN_USERNAME`, `ADMIN_PASSWORD` read from environment variables; empty values disable admin login (fail-safe); `HOST` defaults to `127.0.0.1`; password hint removed from `admin.html`; real values set in Render Environment.
- **Verified:** Old `Admin@123` fails, new credentials work on Render.
- **Key lesson:** A password committed once stays in Git history. Treat it as *burned*, change it.
- **`0.0.0.0` vs `127.0.0.1`:** `127.0.0.1` = only this computer (house indoors). `0.0.0.0` = open to the whole network (house open to the street). Docker needs `0.0.0.0` inside the container, so it is set via the `HOST` env var, not hardcoded.
- **தமிழ்:** ரகசியங்களை code-ல் வைக்காமல் environment variable-ல் வைப்பது. Same code, வேறு environment, வேறு ரகசியம்.
- **Skill shown:** Identified hardcoded secrets with Bandit and migrated them to environment variables.

### Phase 5: Branch protection
- **Problem:** A PR with a red `security` job was merged because nothing stopped it.
- **Fix:** Ruleset `protect-main`: require pull request, require status checks (`test`, `security`, plus `docker`).
- **Outcome:** Merge button is disabled while checks are red.
- **தமிழ்:** CI சிவப்பாக இருந்தால் merge button வேலை செய்யாது.

### Phase 6: Docker
- **Concept:** Dockerfile = recipe, Image = sealed box, Container = running box. App + Python + libraries in one box, so it behaves the same everywhere.
- **தமிழ்:** "என் machine-ல் ஓடுது, server-ல் ஓடல" பிரச்சனைக்கு தீர்வு.
- **Choices explained:**
  - `python:3.14-slim`: same version as development, smaller size.
  - Copy `requirements.txt` first: Docker cache reuses the dependency layer.
  - Non-root `appuser`: limits damage if the container is compromised.
  - `--workers 1`: app keeps OTP/session in memory, so multiple workers would break it (see backlog: Redis).
  - `.dockerignore`: keeps `.venv`, `.git`, tests and `.env` out of the image.
  - Secrets are **not** in the Dockerfile; passed at run time with `-e`.
- **Known warning:** `CMD` is shell form; JSON form is recommended for correct signal handling (fix before Kubernetes).
- **Skill shown:** Containerized Flask app with Docker (non-root, slim base) and validated it with a CI smoke test.

### Phase 7: Container registry (GHCR)
- **Concept:** Registry = warehouse for images. Merge to `main` triggers `publish.yml` which builds and pushes the image to `ghcr.io`.
- **Tags:** `latest` (convenient) and the commit SHA (exact, enables rollback).
- **Security:** `permissions: packages: write` only in this workflow; uses built-in `GITHUB_TOKEN`, no stored password.
- **Note:** The workflow runs only after merge to `main`, not on the PR.
- **Pending checks:** Set package visibility to Public, then test `docker pull`.

### Phase 8: Observability (metrics, Prometheus, Grafana)
- **Three signals:** Logs = what happened. Metrics = how much / how fast. Traces = where it was slow.
- **Analogy:** App `/metrics` = counter notebook. Prometheus = manager who reads it every 15 s. Grafana = big TV board.
- **App change:** `http_requests_total{method,route,status}` counter, recorded after every request, exposed at `/metrics`.
- **Design detail:** Label uses the *route pattern* (`/api/depositor/<number>`), not the raw URL. Otherwise every depositor number creates a new time series and memory explodes (high cardinality).
- **Local stack:** `docker compose up --build` starts app, Prometheus (9090), Grafana (3000). Grafana data source URL `http://prometheus:9090` (service name, not localhost).
- **Verified:** Prometheus target `neomax-help` UP; Grafana "Successfully queried the Prometheus API"; `rate(http_requests_total[1m])` graph shown.
- **Insight:** Prometheus scrapes every 15 s, so `/metrics` itself shows ≈ 0.066 req/s. Dashboards should filter out `/metrics` and `/api/health` to see real user traffic.
- **Counter vs rate:** A counter only goes up (total). `rate()` gives per-second speed, which is what dashboards use.
- **Skill shown:** Instrumented the app with Prometheus metrics and visualized request rates in Grafana.

### Phase 9: Alerting (Prometheus alert rules)
- **Problem / பிரச்சனை:** A dashboard needs a human watching it. / Graph-ஐ யாராவது பார்த்துக்கொண்டே இருக்க வேண்டும்.
- **Analogy / உவமை:** Smoke alarm. You do not stare at the house 24 hours; the alarm rings by itself. / புகை alarm: நாம் பார்க்காவிட்டாலும் தானாக ஒலிக்கும்.
- **What we built:** `alert_rules.yml`, loaded through `rule_files` in `prometheus.yml` and mounted into the Prometheus container in `docker-compose.yml`.
  - `NeomaxAppDown`: `up{job="neomax-help"} == 0` for 30 s, severity critical.
  - `NeomaxHighRateLimiting`: `sum(rate(http_requests_total{status="429"}[1m])) > 0.5` for 1 m, severity warning (possible abuse or brute force).
- **Why `for:`:** Avoids false alarms from a one-second blip. The condition must hold continuously before the alert fires.
- **States:** Inactive → Pending → Firing → back to Inactive after recovery.
- **Validated by simulation:** `docker compose stop app` → `NeomaxAppDown` went Pending then **Firing** (value 0); `docker compose start app` → returned to Inactive. Screenshots kept.
- **Observation:** `{{ $labels.instance }}` appears as raw text while the alert is Inactive; it is replaced with the real value when the alert fires.
- **Gap (be honest):** Alerts are visible only in the Prometheus UI. In real systems Alertmanager routes them to email/Slack/PagerDuty. Also: add a runbook link per alert.
- **தமிழ்:** App 30 வினாடிக்கு மேல் down ஆனால் Prometheus தானாக alarm எழுப்பும். App மீண்டும் வந்தால் alarm நின்றுவிடும்.
- **Skill shown:** Defined Prometheus alert rules for service-down and rate-limit spikes and validated them by simulating an outage.

### Side track: AI log explainer (paused)
- **Idea:** A small script reads *synthetic* logs and asks an LLM (Gemini API, free tier via Google AI Studio) to explain what happened in Tanglish. Later upgrade: let it query Prometheus as a read-only tool.
- **Decision:** The Google Cloud console showed "No active billing accounts". Billing was **not** enabled, because the project rule is free-only with no payment method. A free AI Studio API key is enough for this exercise. Script was not committed.
- **Lessons:** (1) Free-tier prompts may be used by the provider, so send synthetic data only. (2) Keep API keys in environment variables, never in Git or chat. (3) Logs are untrusted input (prompt injection): give agents read-only access. (4) AI output is a draft; verify against the logs.

---

## 5. Error and fix log / பிழைகளும் தீர்வுகளும்

| # | Symptom | Root cause | Fix | Lesson (EN / தமிழ்) |
|---|---|---|---|---|
| 1 | Render deploy failed | `requirements.txt` missing | Added file | Deploys need a dependency list. / Dependency பட்டியல் தேவை. |
| 2 | `/admin.html` returned 404 | No Flask route for the page | Added `send_from_directory` route | Static page needs a route. / Page-க்கு route வேண்டும். |
| 3 | pytest "error during collection" | Ran from `tests/`; `app.py` not importable | `pytest.ini` with `pythonpath = .`; run from project root | Python import path matters. / Import path முக்கியம். |
| 4 | CI did not run | `ci.yml` in `.github/` instead of `.github/workflows/` | `git mv` into `workflows/` | Tools expect exact folders. / சரியான folder முக்கியம். |
| 5 | No `.gitignore` | Never created | Added `.venv/`, `__pycache__/`, `.env` | Keep junk and secrets out of Git. / தேவையற்றதை Git-ல் சேர்க்காதே. |
| 6 | Version mismatch risk | Codespace Python 3.14, CI set to 3.12 | CI uses 3.14 | Match environments. / Environments ஒரே மாதிரி. |
| 7 | Bandit: 3 findings | Hardcoded secret, password, `0.0.0.0` | Env vars, safe default host | Scanners catch what eyes miss. / Scanner நம் கண் தவறவிட்டதை பிடிக்கும். |
| 8 | Red `security` PR was merged | No branch protection | `protect-main` ruleset | Enforce rules by system, not memory. / மனிதன் மறப்பான், system மறக்காது. |
| 9 | Admin login risk after secrets change | Render lacked new env vars | Set 3 vars in Render, tested old fails / new works | Update deploy config before merge. / Merge-க்கு முன் deploy config. |
| 10 | Generated secret key pasted in chat | Habit | Treated as burned; generate fresh and paste only into Render | Never share secrets. / ரகசியத்தை யாரிடமும் பகிராதே. |
| 11 | `import time: command not found`; `cd git switch...` failed | Python code typed in bash; `cd` used for a branch | Put code in files; `cd` = folder, `git switch` = branch | Know which tool you are typing into. |
| 12 | "branch already exists"; `git pull` blocked by untracked files | Stale local branches, files created before merge | Delete merged branches; clean untracked files; `git pull` | Clean up after merge. |
| 13 | "Address already in use" on port 5000 | Old `python app.py` still running in the VS Code "Python" terminal | Ctrl+C in that terminal | One port, one process. |
| 14 | Commit landed on an old merged branch | `git switch -c` failed (name existed), commit went to current branch | `git cherry-pick <sha>` onto a new branch | Read command output before the next command. |
| 15 | Remote branch deleted before PR merged | Cleanup done too early | Recreated branch from the commit SHA (found via `git reflog`); merged first, deleted after | **Merge first, delete later.** `git reflog` is the safety net. |
| 16 | Codespace closed overnight | Auto-stop when idle | Reopen; files are preserved | Stop manually to save free hours. |
| 17 | `Publish image` workflow not visible | Runs only on push to `main` | Merge the PR | Check the trigger (`on:`). |
| 18 | "Output" panel empty | Wrong panel | Use Terminal or the GitHub Actions tab | |
| 19 | Grafana (port 3000) showed HTTP 502 | Stack was not running after a Codespace restart, or Grafana still loading plugins | `docker compose ps`, then `docker compose up -d`, wait 1–2 min. Alerts need only Prometheus (9090) | 502 = the gate is reachable but nobody is inside. / வாசல் இருக்கு, உள்ளே யாருமில்லை. |
| 20 | `docker compose ps` was empty | `docker compose up` in a terminal stops when the terminal or Codespace stops | Use `up -d` (background); finish with `stop`, not `down` | `down` removes containers and their data. |
| 21 | `git branch source /workspaces/...` gave "not a valid object name" | Two commands pasted on one line | One command per line | Read before you paste. |
| 22 | Grafana data source and dashboard would vanish on `docker compose down` | No volume for Grafana | Export dashboard JSON; add a volume later (backlog) | Containers are disposable; data needs a volume. |
| 23 | Google Cloud "No active billing accounts" | Project without a billing account | Declined to enable billing (free-only rule); AI Studio free key is enough | Never add a card for a learning project. |
| 24 | Email: "your codespace will be deleted" | An old inactive codespace of a different (tutorial) repo | Checked github.com/codespaces; project codespace had no changes; removed the unneeded one | Check which resource a warning is about before panicking. |
| 25 | Prometheus WARN: lockfile already existed | Previous run was not shut down cleanly | Harmless, replaced automatically | Know a warning from an error. |

---

## 6. Glossary / சொற்களஞ்சியம்

| Term | Meaning | தமிழ் உவமை |
|---|---|---|
| CI | Automatic checks on every change | ஒவ்வொரு மாற்றத்தையும் சோதிக்கும் robot |
| CD | Automatic delivery after checks pass | சோதனை முடிந்தால் தானாக deploy |
| Pull Request | Request to merge a branch | "சேர்க்கலாமா?" என்று கேட்கும் கோரிக்கை |
| SAST (Bandit) | Scans source code for risky patterns | code-ல் ஆபத்தை தேடும் scanner |
| Dependency scan (pip-audit) | Checks libraries for known vulnerabilities | libraries-ல் பழைய ஓட்டை |
| Secret | Password/key that must not live in code | code-ல் இருக்கக்கூடாத ரகசியம் |
| Smoke test | Quick "does it start?" check | "உயிரோடு இருக்கா?" என்று கேட்பது |
| Image / Container | Packed app / running instance | பெட்டி / திறந்து ஓடும் பெட்டி |
| Registry | Storage for images | பெட்டிகளின் கிடங்கு |
| Metric | Number over time | counter notebook |
| Prometheus / Grafana | Collects metrics / draws graphs | மேலாளர் / TV board |
| Cardinality | Number of distinct label values | label அதிகமானால் memory தீரும் |
| IDOR/BOLA | Accessing another user's data by changing an ID | PILOT1001 login செய்து PILOT1002 பார்ப்பது |
| Cherry-pick | Copy one commit to another branch | ஒரு commit-ஐ மட்டும் எடுத்து வேறு இடத்தில் போடுவது |
| Alert rule | A PromQL condition plus a duration that triggers an alert | புகை alarm-க்கான விதி |
| `up` metric | 1 if Prometheus can scrape the target, 0 if not | "உயிரோடு இருக்கா?" என்று Prometheus கேட்பது |
| `for:` | How long a condition must hold before the alert fires | சின்ன blip-க்கு false alarm வேண்டாம் |
| Scrape | Prometheus fetching `/metrics` on a timer | notebook-ஐ ஒவ்வொரு 15 வினாடிக்கும் படிப்பது |
| Volume | Docker storage that survives container removal | container போனாலும் data இருக்க |

---
