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

## Reproduce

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
