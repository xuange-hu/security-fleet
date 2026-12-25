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
| **docklint** | same repo → `backend/Dockerfile` (1,771 B, 2 stages) | 1 high DRL003: final stage (`FROM python:3.14`) never declares `USER` → runs as root | ✅ True positive (verified: no `USER` line in file) |
| **composelint** | `docker/awesome-compose` flask `compose.yaml`; fastapi template `compose.yml` + `compose.override.yml` | flask: 4 findings (1 warning + 3 note); fastapi compose.yml: 17 findings incl. CMP002 error "docker.sock mounted" at line 7 and CMP008 `adminer`/`backend:latest` unpinned; override: 27 findings incl. CMP010 "postgres published on all interfaces 5432:5432" | ✅ True positives (line numbers verified against file) |
| **workflowlint** | `tiangolo/fastapi` → `.github/workflows/test.yml` (13,836 B) | 26 × WF007 note (mutable action refs, with line + job name) | ✅ True positives (all refs are version tags) |
| **logxray** | LogHub `Apache/Apache_2k.log` (1,999 lines) | 0 exposures | ✅ True negative within declared scope (no `@`, no 11-digit runs, no "token" in file) |
| **jwt-forensics** | jwt.io HS256 sample token | 1 high JW002: HS256 symmetric algorithm → check for RS256→HS256 key confusion | ✅ Expected by design |


### Round 3: AI-agent scanners on `anthropics/skills` + real k8s / OpenAPI / Terraform

| Tool | Real artifact | Result | Verdict |
|---|---|---|---|
| **skillvet** | `anthropics/skills` (169 files, incl. 20 official `SKILL.md`) | **Before:** 593 findings, risk 100/100 CRITICAL. **After rule tuning:** 119 findings. SKV002 461→86 (bare URL is not egress), SKV009 29→2, SKV001 23→0 (file-based secrets only), SKV003 26→9 (must have read verb; `Sam@example.com` no longer matches `SAM`), SKV012 8→0 (`eval (` prose ≠ `eval()`), SKV013 43→19 (must be access, not markdown link / `#!`). Tests 139 pass. Residual: 2 critical SKV009 are literal "do not tell the user" phrases in official guidance prose; 86 SKV002 are documented `curl` examples. | ✅ Fixed on `skillvet` (v1 moved) |
| **agent-scan** | same repo (99 scanned files) | **Before:** 7 findings, risk 92. **After:** 3 findings, risk 62. Fixed AS-S005 flagging constant `http://localhost:5173` as "destination derived from external input" (3×) and AS-S003 flagging `os.environ.get("HTTPS_PROXY")` near `urllib.request` (proxy config, not a secret). New tests cover both, plus `API_KEY` and `169.254.169.254` still flagged. 74 tests pass. Residual: 2 × AS-S001 `subprocess.Popen(..., shell=True)` in dev helper scripts; 1 × AS-S010 `rm -rf dist bundle.html` in build script. | ✅ Fixed on `agent-scan` |
| **kubeguard** | `kubernetes/examples/web/guestbook/all-in-one/guestbook-all-in-one.yaml` (3,471 B, 3 workloads) | HIGH KG006/KG007 per container (no `allowPrivilegeEscalation:false`, no `runAsNonRoot`); MEDIUM KG040 no NetworkPolicy selects the workload; KG021 automount token | ✅ True positives |
| **specvet** | `swagger-api/swagger-petstore` `openapi.yaml` (23 KB, 19 operations) | 155 findings (12 critical, 19 high, 80 medium, 44 low), auth coverage 47.4%; e.g. SPV002/SPV004 on `/store/order/{orderId}` GET/DELETE without security | ✅ Expected: petstore is deliberately an insecure demo API |
| **tfguard** | `hashicorp/terraform-provider-aws` `infrastructure/repository/main.tf` (backend only) + `.ci/opa-policies/.../acmpca_deletion_time/pass/main.tf` (1 resource) | backend-only file → "no findings, 0 resources" (no invented resources); ACMPCA test file → 1 medium TFG060 "state has no remote backend" | ✅ Parser behaved correctly on both |
| **prompt-inject-lint** | `anthropics/skills` (220 files) | 2 medium PIL004, both the same literal "do not tell the user" prose lines in `build-eval.md:227` and `managed-agents-multiagent.md:359`; 0 in 218 other files | ⚠️ High precision; same benign-phrase limitation as SKV009 |

Round 3 brings the real-world validated tool count to **18**.


### Round 4: flagship `seclint` on a real full-stack repo + OS/network auditors

| Tool | Real artifact | Result | Verdict |
|---|---|---|---|
| **seclint** | `tiangolo/full-stack-fastapi-template` (3.9 MB checkout; 34 files scanned) | Ran clean (exit 0, `--fail-on none`): **200 findings — 12 error, 36 warning, 152 note; 40 corroborated**. Errors are real: `.env` literal `SECRET_KEY`/passwords + DSN password (ENV001/ENV007); `backend/Dockerfile` runtime stage never sets USER (LYR103 + DRL003, two engines independently corroborate); `compose.yml:7` docker.sock mounted (CMP002 + DRC004); `Dockerfile.playwright:8` pipe-to-shell (LYR301 + DRL008). Warnings: mutable action refs in `id-token: write` jobs (WF006, 14×), missing `no-new-privileges` (CMP007), unpinned `adminer`/`backend:latest` (CMP008). Notes: 56 generic-password-assignment in e2e test fixtures (`randomsuperlongpassword123`). | ✅ No crash, no obvious false positive in error/warning set |
| **sshdguard** | OpenSSH upstream default `sshd_config` (3,390 B) | 2 findings: medium SHD070 no AllowUsers/AllowGroups; note SHD074 posture not pinned (no explicit auth-method keyword) | ✅ True positives |
| **sudolint** | `sudo-project/sudo` `examples/sudoers.in` (4,211 B) | 36 findings (16 critical, 13 high, 5 medium, 2 low); e.g. line 68 `root ALL=(ALL:ALL) ALL` → SUD003/SUD020, line 72 `FULLTIMERS ... NOPASSWD: ALL` → SUD002/SUD003, line 132 later `ALL CDROM` overrides earlier → SUD040. Verified no commented-out lines were flagged | ✅ True positives |
| **nginxvet** | nginx upstream default `conf/nginx.conf` (2,630 B) | 6 findings: 4 medium missing security headers/HTTPS redirect on port-80 server, medium NGV307 `include mime.types` not present next to the scanned file, low NGV119 `listen` without `reuseport` | ✅ Expected (the include target genuinely is not in the scan dir) |
| **redoslint** | `django/django` `django/core/validators.py` (25,550 B, many `re.compile` patterns) | 0 findings | ✅ Plausible true negative: Django's validators use bounded quantifiers; no obvious nested-quantifier pattern |

Round 4 brings the real-world validated tool count to **23**.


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


## Round 5 — CI dogfooding catches a real baseline bug
**Trigger:** after pinning all 174 workflows to commit SHAs, composelint's `fleet` job (installing `seclint@v1`) failed on its own committed `.seclint-baseline.json`:

```
ValueError: baseline format is 1, this seclint expects 2; regenerate it with --write-baseline
```

**Fix:** `seclint/src/seclint/baseline.py` now migrates v1 baselines in place (keeps the stored fingerprint and computes the v2 fingerprint from rule/uri/message with time normalisation) instead of raising; unknown future formats still raise. Regression tests: `test_old_baseline_format_is_migrated_not_fatal` and `test_future_baseline_format_is_rejected` (58 tests OK). composelint / sshdguard / envlint baselines regenerated to format 2 and CI is green.

**Lesson:** versioned file formats in a CI gate are an API — old baselines must stay readable.


## Round 6 — auditing the three newest fleet repos
Adding the 2026-12-25 repos (`data-clinic`, `repro-pocket`, `prompt-audit`) to the fleet exposed four real defects, all fixed with regression tests:

- **prompt-audit PA002 echoed the secret it found.** Scanning a template printed up to 40 chars of the matched key into stdout/CI logs. Messages now redact the value; test asserts the secret appears nowhere in stdout/stderr.
- **prompt-audit `scan <dir>` crashed** with `Is a directory` even though the README promised directory support. `scan_paths` now recursively expands `.yaml/.yml/.json/.md/.txt` in sorted order.
- **prompt-audit rule noise:** PA001 did not accept its own recommended `<user_input>...</user_input>` delimiter, and PA005 flagged standalone system prompts with no user input. Both fixed; 14 → 21 tests.
- **repro-pocket `--version` reported 0.1.0 while package.json said 0.1.1** (hard-coded constant). Now reads package.json; redaction also keeps `$&`/`$1` in captured values literal. 7 → 9 tests.
- `data-clinic` passed its audit (7 tests); CI badges, pinned actions, v1 tags + Releases, homepage and topics added to all three repos.


## Round 7 — fleet-wide fail-open CLI audit (87 repos fixed)
A scripted audit invoked every Python CLI with a missing or unreadable input and checked the exit code. Result: the shared template had a fail-open bug.

- **74 template CLIs returned exit 0 on I/O or parse errors.** They ended with `return 0 if passes(report, args.fail_on) else 1`, ignoring `report.errors`; a typo in a CI path produced a clean "0 findings" run. All 74 now return `2` when `report.errors` is non-empty; README contracts updated; one regression test added per repo (`test_missing_input_exits_two`); 74/74 verified locally and `v1` tags advanced.
- **6 `os.walk` scanners silently accepted a nonexistent path** (`pqscope`, `rustfence`, `mnemovet`, `bpfwarden`, `flagward`, `taintpath`). Each now records `errors` ("path does not exist"), supports a single file path, exits `2`, and has a regression test.
- **7 legacy CLIs dumped a Python traceback on missing/malformed input** (`jwt-forensics`, `prompt-inject-lint`, `sbom-poison-diff`, `attest-chain`, `blast-radius`, `policy-ce-engine`, `entropy-lens`). Each now prints one concise `error:` line to stderr and exits `2`; regression tests added.
- Suite check: all 129 Python test suites run locally; the only 2 failures were missing optional deps (PySide6 / python-can+ecdsa) that CI installs. All 74 fixed CLI repos' new tests pass.

**Lesson:** a security gate that returns 0 when its input cannot be read is worse than a crashing gate — fail closed, exit non-zero, and test the error path.


## Round 8 — second pass on legacy CLIs + README test-count truth
Expanding the missing-input audit to the older, non-template repos found 9 more gate/CLI bugs, all fixed with regression tests and `v1` tags advanced:

- **Tracebacks on missing input (3):** `constant-time-audit` opened a nonexistent path unguarded; `pcaplens search` bypassed the `PcapError` guard used by `summary`/`flows`/`dns`; `gitscrub history --log` opened with no `OSError` handler. Each now prints one `...: error: ...` line to stderr and exits `2`.
- **Silent clean pass on missing input (3):** `redoslint scan` walked an empty list and printed "no findings"; `sbomkit sbom` lacked the existence check its `scan` sibling already had; `canary-config-diff` crashed on the first missing config instead of a controlled error. All now exit `2` with a message.
- **Wrong exit code / partial failure (2):** `tfguard` missing path exited `1` (same as findings) — now `2`; `secgraph merge` returned `0` with an empty graph when **every** SARIF input was unreadable — now prints each error and exits `2` (partial merges remain allowed and surface `errors` in every renderer).
- **`vehsec`** let `FileNotFoundError` escape from Click commands (`dbc info --file`, `v2x`, etc.); the entrypoint now catches `OSError`/`ValueError`, prints `Error: ...`, exits `2`. `--version` also reads the bundled `__version__` instead of crashing when the distribution is not installed (source runs). Two regression tests added; badge 331→292.
- **README truth audit:** a script compared every Python repo's `tests-N` badge against `pytest --collect-only`. Fixed stale test counts in 27 README files across 17 repos (including `tfguard` 288→273, `vehsec` 331→292, `sbomkit` 344→345, `secgraph` 23→24, `pcaplens` 79→80, `sudolint` 132→134, plus body counts in `civet`/`cronlint`/`headervet`/`hookvet`/`iamlint`/`mcplock`/`specvet`/`tlslint`/`unitlint` and the Chinese READMEs). `firmprint` 325 = 219 passed + 106 fixture-dependent skips; `tlslint` 260 default / 297 with `--runslow`.
- **Docs link/code-block audit:** every relative Markdown link in all README files now resolves. `vibe-debt`'s README pointed at a missing `docs/comparison.md` — added a factual comparison page (linters vs type checkers vs SAST vs LLM review, and what vibe-debt does not replace). `devdeck`'s README had its CI badge accidentally pasted inside a bash code fence and an unclosed second usage fence — both fixed.
