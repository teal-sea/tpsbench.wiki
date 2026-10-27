# Documentation

![tps — one model, every provider, measured](https://github.com/teal-sea/tpsbench/blob/main/docs/assets/banner.svg?raw=true)

`tps` measures one model across many providers and gateways.

## Start here

| Doc | Read it when |
|---|---|
| [Getting started](Getting-Started) | first time; install → first measurement → reading the table |
| [CLI reference](CLI-Reference) | you need a flag, an exit code, or the JSON shape |
| [Configuration](Configuration) | writing or editing a `targets.toml` |

## Concepts

| Doc | Read it when |
|---|---|
| [Metrics](Metrics) | you want the exact definition behind TTFT, ITL, tok/s, cost |
| [Methodology](Methodology) | you are about to publish a comparison and want it to survive review |
| [Gateways](Gateways) | comparing a gateway against direct, or gateway against gateway |
| [Fingerprinting](Fingerprinting) | a price looks too good, or two "identical" endpoints differ 3× in speed |

## Operations

| Doc | Read it when |
|---|---|
| [Automation](Automation) | CI, cron, JSON pipelines, agent integration |
| [Troubleshooting](Troubleshooting) | something failed |
| [FAQ](FAQ) | short answers |

## For agents

[AGENTS.md](https://github.com/teal-sea/tpsbench/blob/main/AGENTS.md) is the machine-oriented contract: commands, exit codes,
JSON schema, invariants. [llms.txt](https://github.com/teal-sea/tpsbench/blob/main/llms.txt) is the index for crawlers.

## The one-paragraph summary

Pick a model, enumerate its providers, pin one upstream per target, send identical
prompts at temperature 0 with streaming enabled, and measure TTFT, inter-token
latency, decode rate, aggregate throughput, failures and cost — interleaved so
time-of-day doesn't leak into one row. Then test whether the "same model" is
actually the same weights. Everything else in these docs is detail about not
fooling yourself.

## Where these docs live

`docs/` is the single source of truth. The same pages build into a browsable
site (`pip install -e ".[docs]" && mkdocs serve`) and are generated into the
GitHub wiki by `scripts/publish-wiki.sh` — never edited there.

---
<sub>Generated from [`docs/index.md`](https://github.com/teal-sea/tpsbench/blob/main/docs/index.md) — edit it there.</sub>
