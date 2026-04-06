# esports-predictions

Live win probability models for CS2 and Dota 2, updated in real time as matches progress.

## Background

ESPN has published in-game win probability for NFL and NBA since at least 2016. FiveThirtyEight built similar models for MLB, college football, and soccer. The core idea is straightforward: given the current game state (score, time remaining, possession), what's the probability that each team wins?

Esports doesn't have this yet — at least not publicly. This project is an attempt to build it for CS2 and Dota 2.

A secondary question: do prediction markets (which run live throughout matches) already price in the current game state, or does their pricing lag behind what the in-game data implies? Measuring that gap is one of the things this project plans to track.

## Planned architecture

### Data

Real-time match state via the GRID Open Access API — round scores, economy, player stats for CS2; gold/XP advantage per minute for Dota 2. Historical completed match data from the same source for model training.

### CS2 model

A gradient-boosted classifier trained on map-level state at each round boundary. Planned features:

- Round score (T-side / CT-side)
- Half indicator (sides swap at round 16, and T/CT win rates differ significantly by map)
- Economy state: total cash, rifle vs eco indicator
- Map name (inferno, mirage, etc.)
- Series context: current map count in a BO3/BO5

Output: P(team wins current map), converted to series-level probability using the current series score.

### Dota 2 model

Net gold advantage per minute is a well-studied predictor of match outcome. Planned approach: logistic regression on gold/XP advantage at each minute, calibrated against historical outcomes. The model will stay conservative early (high variance before ~15 min) and sharpen as the game develops.

### Output

A public web dashboard showing live win probabilities for ongoing matches, historical accuracy metrics, and retrospective probability graphs for completed matches.

## Status

Outline / early planning stage. Data pipeline not yet built.
