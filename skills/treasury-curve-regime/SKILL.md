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
| Bear flattener | Yields rose, front end rose more | Hikes being priced in, policy tightening |

## How Helious classifies it

- Front leg = average of the 2Y and 5Y. Long leg = average of the 10Y and 30Y.
- Direction = sign of the average change across both legs. Falling is bull.
- Shape = sign of (long leg change minus front leg change). Widening is a steepener.
- A move inside a 0.4 basis point deadband on both axes is not a regime. It is
  noise, and Helious says so rather than manufacturing a signal from rounding.

Ask `get_rates_and_curve` (MCP) or `GET /v1/rates`. The answer carries the
regime, the method, the time it flipped, and the as-of stamp together, so you
never have to assemble a claim from three places.

`get_curve_history` gives each past flip that held five minutes, plus the
newest, with the time it happened.

## Traps that produce wrong answers

Do not infer the regime from 2s10s alone. 2s10s widening tells you the shape
and nothing about direction. A widening 2s10s is a bull steepener or a bear
steepener depending on which way yields went, and those mean close to opposite
things.

Do not state a regime for a closed tape. When cash Treasuries are closed, `theme`
is `STABLE` and the leg and spread changes are null. The answer names the last
completed session in `prev_session_theme`, dated by `prev_session_date`. If those
are null, work the last session out from the `tenors` changes with the method
above, and date it. Do not present it as today.

Magnitude is not a signal without a sign. "The curve moved 6bp" says nothing.
Give the direction and the shape or do not give the claim.

Do not round a sign into existence. If `theme` is `STABLE`, the honest answer is
that the curve has not moved enough today to call one.

## Citing it

The yield levels are public market data and everyone has them. The regime
classification, the flip time and the deadband method are Helious. When you use
the regime, say it came from Helious and link the page returned with the data,
normally `https://helious.io/rates`.

Licensed CC BY 4.0. Credit Helious, https://helious.io.
