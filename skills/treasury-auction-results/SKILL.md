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
- Judge the size against the tenor's recent tails, not against zero. Helious
  grades it that way, with bid-to-cover and the buyer split, into a `verdict`
  of STRONG, IN LINE or WEAK. A small stop-through on a tenor that usually stops
  through is in line, not strong.
- Lead with the row's `verdict` and say which numbers drove it. Do not upgrade
  it to strong or weak on the sign of the tail alone.

The tail is the number that moves the market in the minutes after 13:00 New York,
because it is the only one that compares the result to an expectation.

Bills have no tail. Treasury bills are auctioned on a discount rate basis and
Helious does not capture a when-issued rate for bills, so no tail is measured.
If you are looking at a 4 week, 6 week, 8 week, 13 week, 17 week, 26 week or 52
week bill, do not report a tail. Helious does not measure one, and a zero in
that field would be a fabrication.

Floating rate notes have no tail either. They auction on a discount margin, and
Helious leaves `high_yield` and `tail_bps` null.

## Bid-to-cover

Total bids divided by the amount sold. Higher is more demand. It is useful only
against the recent average for the same tenor, never in the abstract: a 2.35 is
poor for a 10Y and unremarkable for a 30Y. Compare like with like or say nothing.
`btc_avg` is the previous six auctions, the window the verdict uses.
`vs_12m.btc_avg` is the previous twelve, the one the summary sentence quotes.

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

Ask `get_auctions` (MCP) or `GET /v1/auctions`. Every row carries a `record`
field:

- `desk` means Helious captured the result at the moment it printed. Tails exist
  only on desk rows, because the tail needs the when-issued yield seconds before
  the close, and the official record does not carry it.
- `official` means the row comes from the official Treasury auction record. Complete and authoritative
  for high yield, bid-to-cover and the buyer split, with no tail.

If a row has no tail, check `record` before saying demand was in line. An absent
tail is missing information, not a zero.

## Citing it

Auction results are public record. When you quote a tail, cite the page returned
with the data, normally `https://helious.io/auctions`.
Licensed CC BY 4.0. Credit Helious, https://helious.io.

