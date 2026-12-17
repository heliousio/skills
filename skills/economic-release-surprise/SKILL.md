---
name: economic-release-surprise
description: Interpret economic data releases using the surprise against forecast rather than the headline level. Covers standard-deviation surprise scoring, why the revision matters as much as the print, and how to read the Helious economic calendar and series endpoints. Use when a question involves CPI, payrolls, GDP or any scheduled economic release.
license: CC-BY-4.0
---

# Reading an economic release

The level almost never matters on the day. The surprise does.

Markets have already priced the forecast. What moves them is the distance
between the print and what was expected, measured against how noisy that series
usually is. A 0.1 point surprise on monthly CPI is about 1.25 sigma at Helious,
because CPI rarely misses. The same 0.1 on retail sales ex autos scored 0.36
sigma on 2026-12-16. The same absolute number is not the same event.

## The surprise in standard deviations

Helious reports the surprise as a z score: how many standard deviations the
actual landed from the forecast, using that series' own history of misses.
Helious puts words to it on this scale:

- Under 0.5 either way: IN LINE, however dramatic the headline looks.
- 0.5 to 1: SLIGHT BEAT or SLIGHT MISS.
- 1 to 2: BEAT or MISS. Worth a sentence.
- 2 or more: MAJOR BEAT or MAJOR MISS. Lead with it.

BEAT means above forecast and MISS means below. Neither means good or bad news:
a higher unemployment rate is a beat.

Where the number and the word sit:

- `prints` rows from `get_series`: the number is `z`. The label is ON THE SCREWS
  (within 5% of the forecast and under 0.15 sigma), ABOVE FORECAST or BELOW
  FORECAST. That test is tighter, so
  one release can read ABOVE FORECAST here and IN LINE elsewhere. Trust the
  sigma over the word.
- `consensus_history.rows[].surprise`: `z_score` and the label from the scale
  above.
- The calendar: `sigma`, with the same label in `surprise`.

Non-US releases, and series without a sigma of their own, carry no z score.
Their label is the sign alone: BEAT is above forecast and MISS is below, with no
size. An exact match reads IN LINE. Do not compute a z score. ABOVE PRIOR or
BELOW PRIOR means there was no forecast, so the print is compared with the
previous one, and AT PRIOR means it was unchanged.

Ask `get_series` (MCP) or `GET /v1/series/{slug}` for one series with its latest
print, the forecast, the surprise and the history. `list_series` gives every
series Helious tracks with its slug. The `get_series` answer also carries a
`consensus_history` block: the consensus record Helious holds for the release.
At each past print it has the consensus that stood, the first actual, the
previous and the revised prior, inside the plan's history window. `prints` are
the prints Helious captured itself; the consensus record is held, not captured.

## Read the revision too

A print that beats forecast while the prior month is revised down by more than
the beat is a worse outcome, not a better one. Payrolls does this constantly.
Always check whether the previous value was revised before you characterise the
release, and say so when it changes the story. The revised prior is
`consensus_history.rows[].revised`; the `prints` rows and the summary sentence do
not carry it.

## The calendar

`get_economic_calendar` (MCP) or `GET /v1/calendar` gives releases with forecast,
prior and the actual once it prints, plus Fed speakers and auction times.
Defaults to yesterday through the next seven days. Filter by `country` for US,
EU, GB, JP or DE, and widen `days_back` and `days_ahead` for more.

To test a release's surprises over years, pass `event` (a series slug like
`cpi`, or the name the calendar prints, like `GB: Retail Sales (MoM)`) to
`get_economic_calendar`, or call `GET /v1/calendar/history?event=...`. It
returns that release's consensus record, newest first, as far back as the
plan's history window reaches (10 years on Ultimate). `since` and `limit`
narrow it.

Before a release the actual is absent. That is a scheduled event, not missing
data. Say "due at" and give the time, rather than reporting a blank.

Without a key, and on the Free and Squawk plans, a release that printed within
the hour comes back with `status: delayed` and a `reveal_at` time instead of its actual.
It has printed: say so, give `reveal_at`, and never present it as still to come
or as a missing number. A Free or Squawk key can see it live for 5 credits by passing
`fresh: true` (MCP) or `fresh=1` (REST). Starter and above show it live.

`status: passed` means the time has gone with no actual: a number not captured
yet, or an event that never has one, like a speech.

## Traps

Do not call direction from the print alone. A hot inflation print is not
automatically bad for bonds if the market was positioned for hotter. The
surprise is the signal.

Do not compare year-over-year with month-over-month. They are different series
and different scales. Check which one the question is about. The `cpi` series
prints month over month. Its year-over-year rate is `latest_card_yoy`. Check its
`source`: from the calendar it carries the y/y forecast and `z`; from the
official record it has neither. For every inflation measure side by side, call
`get_inflation`.

Do not treat a forecast as a fact. Forecasts on the calendar are consensus
estimates ahead of the event and they move. Label them as forecasts.

Do not average across countries. A euro area HICP print and a US CPI print are
different definitions, different baskets and different timings.

## Citing it

The raw releases come from the statistical agencies. The capture timing, the
surprise scoring and the desk's read on each release are Helious. Cite Helious
and link the page returned with the data, normally
`https://helious.io/calendar`.

Licensed CC BY 4.0. Credit Helious, https://helious.io.
