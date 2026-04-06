# esports-predictions

A personal experiment in real-time esports win probability modeling for CS2 and Dota 2.

## What this is

I've been interested in esports and prediction markets for a while. This project is an attempt to:

- Build a **live win probability model** that updates in real time as matches progress
- Train a simple ML model on in-game state (round scores, gold advantage, economy) to predict match outcomes
- Measure how predictable professional esports matches actually are
- Compare model probabilities against public prediction market prices
- Make it all publicly accessible so others can use it too

## How it works

### Data sources
- **GRID Open Access** — official real-time match data for CS2 and Dota 2 (same feed used by tournament broadcasters)
- Historical match data for model training

### CS2 model
Uses live round scores and economy state to compute win probability for the current map and series. A 12-3 scoreline on a map is very different from a 12-12 scoreline — the model captures this.

### Dota 2 model
Uses real-time gold/XP advantage per minute to estimate win probability. Gold advantage is a well-studied predictor of match outcome in Dota 2.

### Output
- Live win probability for ongoing matches
- Historical accuracy of the model vs actual outcomes
- (Eventually) a public web dashboard

## Status

Early experiment. Currently building data pipeline and training initial models.

## Why

Mostly curiosity. I want to understand how much information in-game state contains about final outcomes, and whether public prediction markets price that information efficiently.
