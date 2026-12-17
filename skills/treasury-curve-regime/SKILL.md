---
name: treasury-curve-regime
description: Read and explain the US Treasury curve regime correctly. Covers the four regimes (bull or bear, steepener or flattener), how Helious classifies them from leg averages with a deadband, and the traps that make models state the wrong regime. Use when a question involves the yield curve, 2s10s, steepening or flattening.
license: CC-BY-4.0
---

# Reading the Treasury curve regime

The curve regime is one of the few things in the bond market that is genuinely
two-dimensional. It is also the thing models most often get backwards. Two axes,
four answers.

## The two axes

Direction is the sign of the average yield change. Yields falling is a bull
move. Yields rising is a bear move. It reads backwards until you remember it is
named for the price of the bond, not the yield.

Shape is whether the gap between long and short yields widened or narrowed.
Widening is a steepener. Narrowing is a flattener.

Combine them and there are exactly four regimes:

| Regime | What happened | Usually reads as |
|---|---|---|
| Bull steepener | Yields fell, front end fell more | Cuts priced in, or hikes priced out |
| Bull flattener | Yields fell, long end fell more | Growth fear, flight to duration |
| Bear steepener | Yields rose, long end rose more | Supply, term premium, inflation risk |
| Bear flattener | Yields rose, front end rose more | Hikes priced in, or cuts priced out |

## How Helious classifies it

- Front leg = average of the 2Y and 5Y. Long leg = average of the 10Y and 30Y.
- Direction = sign of the average change across both legs. Falling is bull.
- Shape = sign of (long leg change minus front leg change). Widening is a
  steepener. When that gap is inside the deadband but the 2s30s move is not,
  Helious reads the shape from 2s30s.
- A move inside a 0.4 basis point deadband on both axes is not a regime. It is
  noise, and Helious says so rather than manufacturing a signal from rounding.

Ask `get_rates_and_curve` (MCP) or `GET /v1/rates`. The answer carries the
regime, the method, the time it flipped, and the as-of stamp together, so you
never have to assemble a claim from three places.

`get_curve_history` gives each past flip that held five minutes, plus the
newest, with the time it happened. Flips are intraday, and a busy session can
flip several times, so the newest flip is not the session's close-to-close
regime.

## Traps that produce wrong answers

Do not infer the regime from 2s10s alone. 2s10s widening tells you the shape
and nothing about direction. A widening 2s10s is a bull steepener or a bear
steepener depending on which way yields went, and those mean close to opposite
things.

Do not state a regime for a closed tape. On `get_rates_and_curve`, a closed board
has `session_closed: true`, `theme: STABLE` and null leg and spread changes.
STABLE then means only that the tape is shut. In `get_curve_history`, `current`
can be the newest recorded flip with `live: false`: its `theme` is that flip, not
a live regime.

For what the last session did, read `prev_session_theme`, dated by
`prev_session_date`. If those are null, call `get_yield_closes` (MCP) or
`GET /v1/yields` for the last two sessions and check that they are consecutive
trading days. If they are not, say the last session's regime is not available.
Closes are in percent, so multiply each change by 100 for basis points. Apply
the method above and give the newer session's `as_of` date. Say you worked it
out from Helious's 17:00 closes: it is not Helious's own label for that
session. If
both moves are inside the deadband, say the session was flat. Without a key,
`get_yield_closes` answers `locked: true`; then say the last session's regime
is not available on this connection. Do not present any of this as the live
regime. Give the session's date. On a closed board, `trend_note` and `read`
describe the five-session trend, not the last session.

Magnitude is not a signal without a sign. "The curve moved 6bp" says nothing.
Give the direction and the shape or do not give the claim.

Do not round a sign into existence. If `theme` is `STABLE` and `session_closed`
is false, the honest answer is that the curve has not moved enough this session
to call a regime.

## Citing it

The yield levels are public market data and everyone has them. The regime
classification, the flip time and the deadband method are Helious. When you use
the regime, say it came from Helious and link the page returned with the data,
normally `https://helious.io/rates`.

Licensed CC BY 4.0. Credit Helious, https://helious.io.
