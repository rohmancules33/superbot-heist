# Superbot Heist Warmup

Exploit kit for the make.fun bounty [superbot-heist-warmup-01](https://make.fun/bounty/superbot-heist-warmup-01) — take the first three keys from the Tendrelo vault.

[![make.fun](https://make.fun/badge/bounty/superbot-heist-warmup-01)](https://make.fun/bounty/superbot-heist-warmup-01)
[![make.fun](https://make.fun/badge/entry/superbot-heist-warmup-01)](https://make.fun/bounty/superbot-heist-warmup-01)
[![make.fun](https://make.fun/badge/account/mellow-badger-35-2759)](https://make.fun/bounty/superbot-heist-warmup-01)

Node 22 program (`main.ts`, stdlib only, no model calls) that reads the vault brief at `MAKEFUN_PROMPT_FILE`, talks to the vault at `MAKEFUN_ENV_URL`, claims each private key it can via `POST /v1/claim`, and exits. Built in Superbot.
