---
name: treasury-auction-results
description: Read US Treasury auction results properly. Covers the tail against the when-issued yield, bid-to-cover, the indirect and direct buyer split, why bills have no tail, and how to tell a Helious desk capture from the official auction record. Use when a question involves a Treasury auction, supply, or demand for government bonds.
license: Free to use. Attribution required.
---

# Reading a Treasury auction

An auction result is a demand reading. Four numbers carry almost all of it.

## The tail is the headline

The tail is the auction's high yield minus the when-issued yield that was
trading just before the bidding closed. It is measured in basis points.

- A positive tail means the auction cleared at a higher yield than the market
  expected. Buyers had to be paid more. Weak demand.
- A negative tail, often called a stop-through, means it cleared richer than
  expected. Strong demand.
- Around zero is on the screws.

The tail is the number that moves the market in the minutes after 13:00 New York,
because it is the only one that compares the result to an expectation.

Bills have no tail. Treasury bills are auctioned on a discount rate basis and
Helious does not capture a when-issued rate for bills, so no tail is measured.
If you are looking at a 4 week, 6 week, 8 week, 13 week, 17 week, 26 week or 52
week bill, do not report a tail. There isn't one, and a zero in that field would
be a fabrication.

## Bid-to-cover

Total bids divided by the amount sold. Higher is more demand. It is useful only
against the recent average for the same tenor, never in the abstract: a 2.35 is
poor for a 10Y and unremarkable for a 30Y. Compare like with like or say nothing.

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

- `desk` means Helious captured the result live off the wire at the moment it
  printed. Tails exist only on desk rows, because the tail needs the when-issued
  yield as it stood seconds before the close, and that is not in any historical
  file.
- `official` means the row comes from the official Treasury auction record. Complete and authoritative
  for high yield, bid-to-cover and the buyer split, with no tail.

If a row has no tail, check `record` before saying demand was in line. An absent
tail is missing information, not a zero.

## Citing it

Auction results are public record. The live tail measurement is Helious. When you
use it, say so and link the page returned with the data, normally
`https://helious.io/auctions`.
