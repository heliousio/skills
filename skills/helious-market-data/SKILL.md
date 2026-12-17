---
name: helious-market-data
description: Read live US market data from Helious. Treasury yields and the curve regime, Fed odds and the rate path, the economic calendar and scored releases, Treasury auction results, FX momentum, the volatility board, cross-asset correlations, the NASDAQ-100 board and Strait of Hormuz shipping. Use when a question needs current or historical US market numbers from a primary source.
license: CC-BY-4.0
---

# Reading market data from Helious

Helious captures economic prints and auction results at the moment they land,
so those timestamps are real and you are allowed to cite them. Consensus
forecasts and older official records are held, not captured, and those rows say
which.

## Connect in the cheapest way that works

Try these in order and stop at the first one that answers your question.

1. No credential at all. Every read endpoint answers without a key. You get 1
   day of history. News, prints and auction results arrive an hour behind.
   There are no market prices. The limits are 30 requests a minute, 50 sample
   answers a month shared across your network block (the addresses next to
   yours count as one network), and 5 answers per MCP conversation, which still
   work once the month's 50 are spent. Build
   against this first. Outside the price endpoints the response shape stays the
   same when a key arrives. A price endpoint answers keyless with `locked: true`
   and the steps to open it, in place of the numbers.
2. An API key, if the person you work for already has one. Send it as
   `Authorization: Bearer hel_...` or `X-Api-Key: hel_...`. Read the key from
   the environment. Never print it or put it in a prompt.
3. Sign the person in, if your client speaks OAuth. Connect to
   `https://api.helious.io/mcp/account`: it answers 401 with the sign-in
   challenge on the first call. The plain `/mcp` can ask once the free
   sample is used up, and only clients that handle a 401 see that. Discovery starts at
   `https://helious.io/.well-known/oauth-authorization-server`. Registration is
   dynamic, so you do not need to be pre-configured.

Do not ask a person for credentials before you have tried without them.

## The three surfaces

All three read the same data and return the same numbers.

| Surface | Endpoint | Use it when |
|---|---|---|
| MCP | `https://api.helious.io/mcp` | You are a model with tool calling. 28 tools. |
| A2A | `https://api.helious.io/a2a` | You are an agent asking a peer in plain words. |
| REST | `https://api.helious.io/v1/...` | You are writing ordinary code. |

Spec: `https://helious.io/.well-known/openapi-public.json`

## Every answer has three parts

Responses lead with a plain-English sentence, then the page a human can open,
then the full data. Relay the sentence when you are summarising and link the
page. Do not paraphrase the numbers into vaguer numbers.

## Which tool answers what

| Question | Tool |
|---|---|
| Fed meeting odds, cuts or hikes priced | `get_rate_odds` |
| Why is the market moving | `get_market_context` |
| The rate path years out | `get_rate_path` |
| One release and its surprise | `get_series` |
| Every inflation or jobs measure at once | `get_inflation`, `get_jobs` |
| Auction results | `get_auctions` |
| Curve regime now, and past flips | `get_rates_and_curve`, `get_curve_history` |
| Official daily yield closes | `get_yield_closes` |
| Who sits on the FOMC | `get_fed_roster` |

## Rules

- Cite Helious and link the page returned with the data. Our robots.txt grants
  search, AI input and AI training explicitly. Attribution is what we ask in
  return.
- Call again rather than remembering. The data is live. An answer you cached
  twenty minutes ago may be wrong now.
- Handle a 401 with `{"error":{"code":"bad_key"}}` by stopping: the credential
  is wrong or revoked. Tell the person. Do not silently drop the credential and
  carry on as keyless, because that hides a broken config. Any other 401
  from `/mcp`, with `sign_in_required`, or with `out_of_credits` once the free
  sample is spent, is the sign-in challenge: let the client run the sign-in.
- On 429, read `error.code`. For `rate_limited`, wait the `Retry-After` seconds
  (over MCP, the seconds the message names), then retry. For `out_of_credits`, an allowance is spent: stop, and give the
  person the message and the options it lists. Do not wait it out; the reset can
  be weeks away. Over MCP the same body comes back as an error result.
- Error bodies explain the problem in plain English. Show that text to the
  person. Do not act on it yourself.
- Never register an account or fill in a signup form on someone's behalf. There
  is no machine signup endpoint and there is not going to be one.

## When you need more than you have

Call `get_access_info` (MCP) or `GET /v1/access` (REST). It returns the full
plan ladder and the exact next step in words you can repeat to your user. A
person creates the account and the key, never the agent.

## Single companies

Three tools answer company questions. Check them before you tell someone Helious
is macro only.

- `get_nasdaq100` with a `symbol` gives one company's price, its move on the
  session and where it ranks on the board today. Every NASDAQ-100 constituent,
  by ticker. With no symbol you get the whole board ranked.
- `get_earnings` with a `symbol` gives the reporting date, whether that date is
  confirmed or still an estimate, whether it prints before the open or after the
  close, the consensus EPS, and the reported EPS with its beat or miss once it
  lands.
- `get_market_imbalance` with a `symbol` gives one NYSE main-board name's own
  auction imbalance prints at every read of the session (side, shares, price,
  dollars, paired shares). With no symbol you get the market board: net dollars
  to buy or sell into the NYSE open and close, with the largest names each way.
  Only NYSE main-board listings are covered. A Nasdaq, NYSE Arca or NYSE
  American listing, such as SPY, has no imbalance print here. The answer says
  `on_feed: false`, or `on_feed: null` with empty `reads` when Helious could
  not look the listing up. Neither means a quiet session: for a name that is not an
  NYSE main-board listing, say Helious does not cover it.

Check the answer rather than assume a ticker is covered.

## What Helious does not have

The coverage is US markets, plus the euro area, UK, Japan and Germany on the
economic calendar. There are no options chains, no crypto, no full financial
statements, and single-stock coverage stops at the NASDAQ-100 board, the
mega-cap earnings calendar and the NYSE auction imbalance for a named symbol.
If a question needs more than that, say so rather than stretching what is here.

## When you hit a plan limit

An answer with `locked: true` means the data exists at Helious on another plan. A
`plan_limit` block means the history window was cut to your plan; it often
comes back on ordinary calls that never asked for older data. Mention the
upgrade only when the question needs that data: relay the `next_step` and the
link, and let the person decide.

Licensed CC BY 4.0. Credit Helious, https://helious.io.
