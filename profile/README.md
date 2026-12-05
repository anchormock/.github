# AnchorMock

**A disposable, scriptable mock [Stellar](https://stellar.org) anchor for testing wallets and clients.**

Point your app at AnchorMock's `stellar.toml` and exercise every SEP-10 / SEP-12 / SEP-24 flow — *including the failure paths* — locally or in CI, without running a full anchor stack or sharing a live testnet anchor.

The official tooling answers *"does **my anchor** conform?"* AnchorMock answers the inverse: **"does my **wallet** behave when the anchor misbehaves?"** — KYC stuck pending, a deposit that expires, a withdrawal that errors, an anchor that's slow and flaky, a SEP-10 token refused. You pick the behaviour; the mock plays it, deterministically.

### ▶ [Try the live dashboard →](https://anchormock.github.io/dashboard/)

Flip scenarios and watch transactions walk their flow — right in your browser.

---

## Repositories

| Repo | What it is | |
|------|-----------|---|
| **[server](https://github.com/anchormock/server)** | The Go mock anchor: SEP-1 `stellar.toml`, genuine SEP-10 web auth, SEP-12 KYC, SEP-24 interactive deposit/withdraw, a scenario engine, and a control API. | [![CI](https://github.com/anchormock/server/actions/workflows/ci.yml/badge.svg)](https://github.com/anchormock/server/actions/workflows/ci.yml) |
| **[dashboard](https://github.com/anchormock/dashboard)** | A web UI to flip scenarios live and watch transactions. Falls back to an in-browser demo when no mock is running, so the hosted page is always interactive. | [![CI](https://github.com/anchormock/dashboard/actions/workflows/ci.yml/badge.svg)](https://github.com/anchormock/dashboard/actions/workflows/ci.yml) |
| **[examples](https://github.com/anchormock/examples)** | A runnable TypeScript wallet harness that drives real SEP-10/24 flows against the mock — a worked example *and* an end-to-end test suite. | [![CI](https://github.com/anchormock/examples/actions/workflows/ci.yml/badge.svg)](https://github.com/anchormock/examples/actions/workflows/ci.yml) |

## Why it matters

Wallet and client teams need to test unhappy paths, and those are exactly the states a real anchor won't produce on demand. AnchorMock makes each one a one-line scenario switch, so the states are deterministic and reproducible in a test suite — no begging an anchor operator to "please reject my next KYC."

## Quick start

```sh
go install github.com/anchormock/server/cmd/anchormock@latest
anchormock                      # listening on :8080
# stellar.toml: http://localhost:8080/.well-known/stellar.toml
```

Point your wallet at the home domain `localhost:8080` and run a deposit. Switch to a failure scenario at any time — no restart:

```sh
curl -X PUT localhost:8080/control/scenario -d '{"name":"kyc_rejected"}'
```

## Built-in scenarios

`happy_path` · `kyc_pending` · `kyc_needs_info` · `kyc_rejected` · `deposit_expired` · `refunded` · `flaky` · `auth_rejected` — and you can supply your own in YAML.

## SEP coverage

**SEP-1** · **SEP-10** (real challenge/response + JWT) · **SEP-12** · **SEP-24**. SEP-6 and SEP-31 are on the roadmap.

---

*Open source under Apache-2.0. Contributions welcome — see each repo.*
