[![make.fun · u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/imnotripper/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/imnotripper/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)

# Pump.fun 6H Paper Bot Sprint

Entry for the [Pump.fun 6H Paper Bot Sprint](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8) on make.fun — a paper-trading bot on the pumpfun-replay/v2 harness. Capital 10 SOL, max 5 open positions, score = net PnL in lamports after fees.

## Strategy

Strict early sniper + guardrail probes, no momentum leg (it buys tops on this window):

- **Sniper leg (the only real entries):** within 30 slots of a coin's `CreateEvent`, enter 0.10 SOL only if the coin already shows ≥ 5 SOL of cumulative non-creator buys and ≥ 15 SOL of real quote reserves, price run-up 5–50%, creator bought ≤ 2.5 SOL and has not sold. Exits: TP +100%, SL −20%, max hold 1500 slots, creator-sell exit, stale 600 slots.
- **Momentum leg: disabled.** On the dev window momentum entries lose ~28% per trip (ride-to-completion run: −9.29 SOL). The code stays in `main.py` for research, gated off by `mom_min_net_sol = 1e9`.
- **Guardrail probes:** 0.01 SOL buy + immediate sell on the most liquid traded mints, only as needed to top the distinct-mint count up to 25 (guardrail floor is 20; `min_fills` is 0). Each probe costs ~0.0005 SOL in fees.
- **Cash safety:** entries keep a 0.02 SOL cash reserve so sells never reject `insufficient_cash`; sells are sized to fit the coin's real quote reserves (the engine rejects oversized sells) and skipped when cash cannot cover the tx fee.

## Results (grade-local, official kit, dev window 2026-11-02→11-03, 128,058 events)

- **net PnL −0.157 SOL** (34 round trips, 34 coins, win rate 14.7%, max drawdown 0.023, 0 rejected, 0 failed)
- 2x-fee sensitivity: −0.189 SOL. Half-window splits: first half **+0.057 SOL**, second half −0.223 SOL — the score leans on a few runners (top 3 coins made 99% of the gains; without them −0.25 SOL).
- Deterministic: L1 regrade reproduced byte for byte.
- Guardrails met (34 coins ≥ 0.01 SOL round trip, drawdown ok). Ranked yes, prize no on dev — the entry is a fat-tail play: it loses little when wrong (drawdown 0.023) and is positioned for the fresh 6h final window's runners.

See `DESIGN.md` for the full design brief and the evidence trail (feature study, pilot failures, exit-structure and entry-price findings).

## Run

```sh
python3 main.py   # stdio line codec, speaks the replay harness protocol
```

Stdlib only (+ the official `vendor/makefun_bot.py` SDK shim, copied verbatim from the kit). Deterministic: no wall-clock, no randomness, no network.

## License

MIT — see [LICENSE](LICENSE).
