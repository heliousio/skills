---
name: treasury-auction-results
description: Read US Treasury auction results properly. Covers the tail against the when-issued yield, bid-to-cover, the indirect and direct buyer split, why bills have no tail, and how to tell a Helious desk capture from the official auction record. Use when a question involves a Treasury auction, supply, or demand for government bonds.
license: CC-BY-4.0
---

# Reading a Treasury auction

An auction result is a demand reading. Four numbers carry almost all of it.

## The tail is the headline

The tail is the auction's high yield minus the when-issued yield that was
trading just before the bidding closed. It is measured in basis points.

- A positive tail means the auction cleared at a higher yield than the market
  expected. A negative tail, a stop-through, means it cleared richer.
- Judge the size against the tenor's recent tails, not against zero. A small
  stop-through on a tenor that usually stops through is in line, not strong.
- Helious grades each auction it captures into a `verdict`. It weighs the
  tail, when there is one, bid-to-cover and the buyer split. The verdict is
  STRONG, IN LINE or WEAK, or NOT RATED when no comparison could be made. Lead with the row's `verdict` and say which numbers
  drove it. Do not upgrade it to strong or weak on the sign of the tail alone.

The verdict compares the tail with the recent average tail that arrived with
the result. When none arrived, it compares the tail with zero and gives it less
weight. `vs_12m.tail_bps_avg` is
context for you, not the baseline the verdict used. It averages only recent
auctions that carry a tail, and `vs_12m.tail_bps_avg_n` says how many.

The tail is the number that moves the market in the minutes after 13:00 New York,
because it is the only one that compares the result to an expectation.

Helious measures no tail for bills. Bills trade when-issued, but Helious does
not capture a when-issued rate for them. That covers every bill: the 4, 6, 8, 13, 17, 26 and 52 week bills, and cash
management bills such as the 9-day. Do not report a tail for a bill. Helious
does not measure one, and a zero in that field would be a fabrication.

Helious measures no tail for floating rate notes either. They auction on a
discount margin, and Helious leaves `high_yield` and `tail_bps` null.

## Bid-to-cover

Total bids divided by the amount sold. Higher is more demand. It is useful only
against the recent average for the same tenor, never in the abstract: a 2.35 is
poor for a 10Y and unremarkable for a 30Y. Compare like with like or say nothing.
`btc_avg` averages up to the previous six auctions, the window the verdict
uses; it is null on official rows. `vs_12m.btc_avg` averages up to the previous
twelve, and `vs_12m.btc_avg_n` says how many. That is the one the summary sentence
quotes.

## The buyer split

- Indirect bidders are accounts that bid through a dealer: foreign central
  banks and overseas accounts, but also domestic funds. A high indirect share is
  usually read as genuine end demand.
- Direct bidders are non-dealer buyers bidding for their own account.
- Dealers take whatever is left. Dealers absorbing an unusually large share is
  the classic weak auction signature, because the paper has to be redistributed
  afterwards.

The three add to 100 percent. A rising dealer share with a positive tail is a
consistent story. A rising dealer share with a big stop-through is not, and you
should re-read the numbers before writing that sentence.

## Where the record comes from

Ask `get_auctions` (MCP) or `GET /v1/auctions`. Pass `tenor` (like
`10-year-note`, `bills` or `frn`) for one part of the curve. Each row in
`auctions` carries a `record` field:

- `desk` means Helious captured the result at the moment it printed. Tails and
  verdicts exist only on desk rows, because the tail needs the when-issued yield
  seconds before the close, and the official record does not carry it.
- `official` means the row comes from the official Treasury auction record.
  Complete and authoritative for high yield, bid-to-cover and the buyer split,
  with no tail and no verdict. Do not supply either.

Official rows fill auctions Helious did not capture. The default list is mostly
recent bills, so official rows rarely appear in it. Pass `tenor` to see one
tenor's official rows. When `tenor` names one tenor, like `10-year-note` or
`13-week-bill`, `stop_history.rows` lists the stop of every auction of that
tenor inside your plan's window, newest first, as `[date, yield]`. For a bill
the number is the high discount rate. `bills`, `frn`, the other security types
and the curve segments carry no `stop_history`.

If a row has no tail, check `record` and the security type before saying demand
was in line. An absent tail is missing information, not a zero.

On a plan that sees results an hour late, a result from the last hour sits in a
separate `held` list with `status: delayed` and a `reveal_at` time. Check `held`
before you call the first row of `auctions` the latest result.

## Citing it

Auction results are public record. When you quote a tail or a verdict, cite the
page returned with the data, normally the tenor's page under
`https://helious.io/auctions`.

Licensed CC BY 4.0. Credit Helious, https://helious.io.
