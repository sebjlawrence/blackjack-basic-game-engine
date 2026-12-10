# Blackjack Game Engine

A blackjack engine written by hand in plain Python (standard library only), built as the foundation for my [Monte Carlo strategy optimiser](https://github.com/sebjlawrence/blackjack_strategy). Strategies are plain functions; the engine deals, enforces the rules and settles every hand, so any strategy can be tested against the house without touching the game code.

**Result:** using this engine, the strategy project derived optimal play by simulation alone, matching published basic strategy on 334 of 340 decisions and losing 0.69% per hand over 5 million hands, in line with the published house edge.

## How it works

| Piece | What it does |
|---|---|
| `Shoe` | Builds a multi-deck shoe (6 decks by default), deals cards, and reshuffles once 75% has been dealt |
| `Hand` | Holds cards and works out the total, whether it is soft (an ace counted as 11), bust, or a blackjack |
| `play_hand` | Asks the strategy for decisions until the hand ends. Splits are handled recursively, so resplits work automatically (up to 4 hands; split aces get one card) |
| `dealer_behaviour` | Plays the dealer: hits below 17 and also on soft 17 (H17) |
| `play_round` | Deals a round, checks blackjacks (paid 3:2), plays the player's hands, plays the dealer only if a player hand is still live, and returns the net result in units of the bet |

A strategy is any function `strategy(player_hand, up_card)` that returns `'hit'`, `'stand'`, `'double'` or `'split'`. Illegal choices (doubling after hitting, splitting a non-pair, splitting past the limit) raise an error rather than being silently corrected.

## Usage

```python
import game_engine as bj
import strategies as strats

shoe = bj.Shoe(6)
n = 100_000
mean = sum(bj.play_round(shoe, strats.always_stand) for _ in range(n)) / n
print(f'Always stand: {mean:+.2%} per hand')
```

`strategies.py` includes three baseline strategies (always stand, always hit, and an up-card heuristic that stands on 12+ against a weak dealer card). `simulations.py` shows how to run them.

## Where it went next

[blackjack_strategy](https://github.com/sebjlawrence/blackjack_strategy) adds forced first actions and fixed starting positions to this engine, derives a full strategy table by Monte Carlo simulation with common random numbers, compares five strategies with confidence intervals, and prices the risk of playing with a real bankroll (Kelly sizing and risk of ruin).
