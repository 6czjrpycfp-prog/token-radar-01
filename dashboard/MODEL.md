# How this radar ranks — model radar-2

## The question

Which pre-token protocol is worth farming next, and what do I do about it? The board
answers with one number per protocol — the implied value of the token it might one day
issue — and a farm plan for each row.

## Who is on the board

A protocol is on the board when it records no token (no market cap, no CoinGecko id,
no symbol) and is not a wrapped, staked or bridged product of a token that already
trades: not a CEX, not a versioned pool (a name ending in V2, v2 or 2.0), not a Bridge,
Canonical Bridge, Liquid Staking, Liquid Restaking or Restaked BTC category, its name
carrying no whole word wrapped, staked or staking, and not beginning with an
exchange's name. That is the same rule the watchlist was built from, applied to the
whole snapshot. The board covers all 40 watchlist protocols plus every other protocol
the rule admits — 198 rows on this snapshot. Live-token protocols are set aside in
their own view, with their market caps shown as facts, never mixed into the ranking.

## The implied value

```
implied = round( TVL x peer_multiple(category)
                 x (1 + clamp(change_7d, -50, 100) / 100 x 0.6)
                 x (0.7 + min(age_days, 1095) / 1095 x 0.3)
                 x (1 + 0.02 x min(chains, 5)) )
```

- **Peer multiple.** For each category, the median market-cap-to-TVL of its live-token
  protocols, shrunk toward the global median with a prior weight of 3 and clamped to
  0.02x–3.0x. A category with one launched peer cannot set an extreme multiple on its
  own; a category with no launched peer uses the global median. The multiples are
  computed from the snapshot at run time, never from a hand-kept list.
- **Growth.** Seven-day TVL change, clamped, so one hot week cannot carry a row.
- **Maturity.** Age since first listing, the best record of how long a protocol has
  run with no token. Unknown age counts as 365 days.
- **Farmability.** Each chain a protocol runs on is another surface to farm, capped
  at five chains, so it can move a row by at most 10 percent.

No protocol name is special-cased. The same function scores every row, and the page
recomputes each row's number from the snapshot figures, so the board and the page
can be checked against each other.

## The farm plan

Seven steps per row, derived from the protocol's own category, chains, TVL and age:
a fresh wallet, the category's main action with a capital size set by TVL, one
qualifying action a week, a hold of 30 to 60 days by age, claiming only from the
protocol's own published link, then the risks and the disqualifiers. Every step
carries its cost and its time. No token is promised anywhere: a token may never
come, and farming costs gas and locks capital.

## Limits

The snapshot is one frozen fetch. It carries no ranking, no airdrop flag and no
signal beyond its ten fields per protocol. The implied value is the entry's own
claim, built from launched peers; it is an estimate, not a price.
