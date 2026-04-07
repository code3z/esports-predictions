# GRID Open Access API — Working Notes

API key goes in request header: `x-api-key: YOUR_KEY`

**Important:** The Open Access endpoint is `https://api-op.grid.gg`, NOT `https://api.grid.gg`. The main API endpoint requires a paid tier.

## Two APIs

### 1. Central Data — metadata, schedules, team info
```
POST https://api-op.grid.gg/central-data/graphql
```
Returns: tournaments, series schedules, team names, title IDs. No live scores.

### 2. Live Data Feed — real-time match state
```
POST https://api-op.grid.gg/live-data-feed/series-state/graphql
```
Returns: live and historical series state including per-round scores, sides, kills.

---

## Title IDs

| Title | ID |
|-------|----|
| CS2 (Counter Strike 2) | 28 |
| Dota 2 | 2 |
| Valorant | 6 |
| League of Legends | 3 |

---

## Finding Series IDs

Query `central-data` to find GRID series IDs by title and date:

```graphql
{
  allSeries(
    first: 20
    filter: {
      titleId: "28"
      startTimeScheduled: { gte: "2026-04-06T00:00:00Z" }
    }
  ) {
    edges {
      node {
        id
        startTimeScheduled
        format { nameShortened }
        teams {
          baseInfo { name }
        }
      }
    }
  }
}
```

Note: `titleId` must be a string (e.g. `"28"` not `28`).

---

## Getting Live/Historical Series State

Query `live-data-feed` with a GRID series ID:

```graphql
{
  seriesState(id: "2911932") {
    id
    started
    finished
    teams {
      id
      name
    }
    games {
      sequenceNumber
      map { name }
      started
      finished
      teams {
        id
        name
        score       # rounds won on this map
      }
      clock {
        currentSeconds   # seconds elapsed in current round
      }
      segments {
        type            # "round"
        sequenceNumber  # round number (1-indexed)
        started
        finished
        teams {
          id
          name
          side   # "terrorists" or "counter-terrorists"
          won    # boolean — did this team win this round?
          kills
          deaths
        }
      }
    }
  }
}
```

**Example output for a finished CS2 BO3:**
- `games[0]` = Map 1, `score` = {team_a: 13, team_b: 9}, 22 `segments` (rounds)
- `games[1]` = Map 2, on mirage
- Each segment has `won=true/false` per team and `side` (T/CT)

---

## Computing Current Score From Live Data

```python
def current_score(series_state, game_seq):
    """Return (team_a_rounds, team_b_rounds) for the current map."""
    game = next(g for g in series_state['games'] if g['sequenceNumber'] == game_seq)
    # The 'score' field on each team is the running total rounds won
    scores = {t['name']: t['score'] for t in game['teams']}
    return scores

def series_score(series_state):
    """Return maps won per team across all finished maps."""
    maps_won = {}
    for game in series_state['games']:
        if not game['finished']:
            continue
        winner = max(game['teams'], key=lambda t: t['score'])
        maps_won[winner['name']] = maps_won.get(winner['name'], 0) + 1
    return maps_won
```

---

## Polling for Live Data

Poll `seriesState` every 5–10 seconds during a live match. The `updatedAt` field on the series (and `startedAt` on segments) tells you when data last changed.

```python
import requests, time

API_KEY = "your_key"
ENDPOINT = "https://api-op.grid.gg/live-data-feed/series-state/graphql"

QUERY = """
{ seriesState(id: "%s") {
    id started finished updatedAt
    teams { id name }
    games {
      sequenceNumber started finished
      teams { id name score }
      segments { sequenceNumber finished teams { id name won side } }
    }
} }
"""

def get_series_state(series_id):
    r = requests.post(ENDPOINT,
        json={"query": QUERY % series_id},
        headers={"x-api-key": API_KEY, "Content-Type": "application/json"})
    return r.json()["data"]["seriesState"]

# Poll loop
while True:
    state = get_series_state("2911932")
    # compute current score, check if map is nearly decided
    time.sleep(5)
```

---

## Mapping GRID IDs to Kalshi Markets

GRID series IDs and Kalshi event tickers use different identifiers. To connect them:

1. Query GRID `allSeries` for CS2 matches around the Kalshi event date
2. Match by team names and scheduled time
3. Cache the GRID_ID → Kalshi_ticker mapping

GRID team names won't always match Kalshi abbreviations exactly (e.g., "basement bobs" vs "BAS"). Fuzzy match on partial name.

---

## Known Limitations

- Open Access does not include all tournaments — coverage depends on GRID's data partnerships
- Historical data is available for finished series via the same `seriesState` query
- No WebSocket push yet confirmed for Open Access tier (polling works fine for our purposes at 5-10s intervals)
- `externalLinks` on series (which would give PandaScore/HLTV IDs) returned empty for Open Access tier — team name matching is needed

