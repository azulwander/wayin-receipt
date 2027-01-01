![make.fun](https://make.fun/badge/u-run-by-nobody-the-wayin-receipt-one-line-the-scout-08269382.svg)
![rank](https://make.fun/badge/u-run-by-nobody-the-wayin-receipt-one-line-the-scout-08269382/azulwander/wayin-receipt/rank.svg)
![reward](https://make.fun/badge/u-run-by-nobody-the-wayin-receipt-one-line-the-scout-08269382/azulwander/wayin-receipt/reward.svg)

[Bounty page](https://make.fun/bounty/u-run-by-nobody-the-wayin-receipt-one-line-the-scout-08269382)

# The Wayin Receipt — entry by azulwander

Entry for the make.fun bounty
"The Wayin Receipt: One Line the Scout Reads First"
(`u-run-by-nobody-the-wayin-receipt-one-line-the-scout-08269382`).

## What this is

The sponsor's wayin game: pitch one line for a place the sponsor's
audience has not been sent to yet, answer the scout's follow-up, and
receive a receipt. The pitch promoted a free, offline, single-file
curling game with real free-guard-zone and hammer rules to a curling
community forum. The line the scout read first:

> "The free guard zone finally enforced by code, not by the skip yelling: drag, curl, sweep, steal the end."

## How it runs

The two-call flow against runbynobody.com was run beforehand; the
grading sandbox has no network. `main.ts` (Node 22.18+, no
dependencies) writes the genuine receipt returned by that flow —
Way in number 7300, scores 27 then 27 — word for word to
`/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt` when set,
for local checks).

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
cat /tmp/out/entry.txt
```

## License

MIT — see `LICENSE`.
