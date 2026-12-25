# Real-world validation log

Date: 2026-12-25. Every sample below is a real public artifact, fetched from the source; nothing is hand-written fixture data.
Purpose: find false positives / false negatives before asking anyone else to run the tools.

## Results

| Tool | Real artifact | Result | Verdict |
|---|---|---|---|
| **pinsentry** | `tiangolo/fastapi` → `.github/workflows/test.yml` (13,836 B, 396 lines scanned) | **28 × PS001** "action uses mutable tag" (`actions/checkout@v7.0.1`, `dorny/paths-filter@v4.0.3`, `astral-sh/setup-uv@v10.4.0`, …) | ✅ True positives: the file uses version tags, not commit SHAs |
| **pinsentry** | `pallets/flask` → `.github/workflows/tests.yaml`; `psf/requests` → `.github/workflows/run-tests.yml` | 0 findings each | ✅ True negatives: these repos pin actions by SHA |
| **depconfuse** | `psf/requests` → `requirements-dev.txt` (7 deps) | 0 findings | ✅ No typosquats in the real file |
| **spfchain** | `google.com` TXT zone via Cloudflare DoH (14 TXT records) | **Before fix:** 2 × SP004/SP005 `high` ("DMARC/DKIM missing") — false positive, DMARC lives at `_dmarc.google.com` and DKIM at `<selector>._domainkey.google.com`, absent from a TXT-only dump. **After fix:** both downgraded to `low` + note "dump looks partial: include _dmarc.<domain> / <selector>._domainkey.<domain>" | ✅ Fixed in commit on `spfchain` |
| **templatetrap** | `Qwen/Qwen2.5-7B-Instruct` → `tokenizer_config.json` `chat_template` (2,507 B, 54 lines) | **Before fix:** 9 × TT003 `high` "tool-call smuggling" on the official template. **After fix:** 0 findings — TT003 now requires a tool-call token **and** an executable payload (`exec(`/`cmd`/`shell=`/`bash`/`curl`/`eval(`…) on the same line; added regression tests | ✅ Fixed in `templatetrap` |
| **algoswap** | `jpadilla/pyjwt` → `jwt/algorithms.py` (1,126 lines) | 49 findings (mostly AS001 "algorithm literal in business logic") | ⚠️ Expected-by-design for a crypto library's algorithm registry; rule needs library-context handling (known limitation, not fixed) |

### Round 2 (same day): 7 more tools, 1 real false-negative bug fixed

| Tool | Real artifact | Result | Verdict |
|---|---|---|---|
| **hookplane** | 5 real `.claude/settings.json` from public repos (redis/RedisInsight, dartsim/dart, tonkeeper/tonkeeper-web, JasonXuDeveloper/Nino, potatoqualitee/kbupdate) + 33cn/chain33 | **Bug found:** the scanner expected flat `event -> [{command}]`, but Claude Code's real schema nests `event -> [{matcher, hooks: [{type, command}]}]` → real hooks were counted as 1 entry with empty command (false negative). **After fix:** nested schema is walked recursively, 6 real hook commands scanned. **False positives found & fixed:** HP002 fired on `"C:\Program Files\Git\bin\bash.exe"` (an interpreter path is not an outside write); HP003 fired on script name `guard-secrets.mjs` (filename containing "secret" is not a secret read). 5 real configs now 0 findings; fixture still 4 findings; 6 tests pass. | ✅ Fixed on `hookplane` (v1 moved) |
| **envlint** | `tiangolo/full-stack-fastapi-template` → `.env` | 4 findings: ENV001 on literal `SECRET_KEY`, `FIRST_SUPERUSER_PASSWORD`, `POSTGRES_PASSWORD`; ENV007 on password embedded in `DATABASE_URL` | ✅ True positives (dev template still ships literal secrets) |
| **dockerlint (docklint)** | same repo → `backend/Dockerfile` (1,771 B, 2 stages) | 1 high DRL003: final stage (`FROM python:3.14`) never declares `USER` → runs as root | ✅ True positive (verified: no `USER` line in file) |
| **composelint** | `docker/awesome-compose` flask `compose.yaml`; fastapi template `compose.yml` + `compose.override.yml` | flask: 4 findings (1 warning + 3 note); fastapi compose.yml: 17 findings incl. CMP002 error "docker.sock mounted" at line 7 and CMP008 `adminer`/`backend:latest` unpinned; override: 27 findings incl. CMP010 "postgres published on all interfaces 5432:5432" | ✅ True positives (line numbers verified against file) |
| **workflowlint** | `tiangolo/fastapi` → `.github/workflows/test.yml` (13,836 B) | 26 × WF007 note (mutable action refs, with line + job name) | ✅ True positives (all refs are version tags) |
| **logxray** | LogHub `Apache/Apache_2k.log` (1,999 lines) | 0 exposures | ✅ True negative within declared scope (no `@`, no 11-digit runs, no "token" in file) |
| **jwt-forensics** | jwt.io HS256 sample token | 1 high JW002: HS256 symmetric algorithm → check for RS256→HS256 key confusion | ✅ Expected by design |


## Reproduce

```bash
# hookplane on a real settings file with nested hooks
python -m hookplane --settings .claude/settings.json --fail-on none

# envlint / docklint / composelint / workflowlint / logxray
python -m envlint scan .env --fail-on none
python -m docklint scan backend/
python -m composelint scan compose.yml
python -m workflowlint scan .github/workflows/test.yml --fail-on none
python -m logxray --log Apache_2k.log --fail-on none
```

Older commands:

```bash
# pinsentry on a real workflow
curl -sL https://raw.githubusercontent.com/tiangolo/fastapi/master/.github/workflows/test.yml -o fastapi-test.yml
python -m pinsentry --file fastapi-test.yml --fail-on none

# templatetrap on a real chat template
python -m templatetrap --template qwen2.5.jinja --fail-on none   # chat_template from Qwen2.5-7B-Instruct tokenizer_config.json

# spfchain on a real TXT dump
python -m spfchain --zone google.com.zone --fail-on none
```

## Follow-ups
- algoswap: add a library/registry context heuristic (class-level dict of algorithm names) to cut AS001 noise.
- Add 5 more real-world runs (logxray on a real log, hookplane on a real Claude Code settings.json, depconfuse on a real lockfile, …).
