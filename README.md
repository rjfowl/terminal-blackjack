# Terminal Blackjack 🃏

A clean, object-oriented Blackjack game written in Python.  
Perfect for the command line; designed as a portfolio piece to demonstrate class design, game-loop control flow, and basic state management.

## Features
- **Card / Deck / Player / Dealer** classes in separate modules  
- Full Blackjack rules with Ace-value handling (1 or 11)  
- Instant win/tie detection for natural 21s  
- Auto-dealer logic (hit ≤ 16, stand ≥ 17)  
- Clear terminal UI with helper function `show_hand()`  
- Replay loop

## How to Run
```bash
python blackjack.py
```
(Requires Python 3.10+; no external libraries)

Forked from [Harkin-13/terminal-blackjack](https://github.com/Harkin-13/terminal-blackjack)
## What I found when looking through and testing
- Deck has no 10s
- Hitting to 21 gets a blackjack and skips dealers turn (no chance to tie)
- No betting, no double down, no blackjack(3:2) payment
- cards shown as plain text is hard to read (ex: 9 of Hearts)
- README says to run 'main.py' but the file is 'blackjack.py'

## Planned Improvments
1. Bug fixes and cleanup: add 10s to the deck, fix hitting to 21 counting as blackjack,
    suit symbols instead of words (9♥ instead of 9 of Hearts), and h/s shortcuts instead of
    typing 'hit' or 'stand'
2. Betting and stats: starting bankroll, bet each round, 3:2 blackjack payout, 
   double down, and save balance win/loss record between games
3. Input validation and testing: handle typos and bad bets without breaking the game, add
    pytest tests for scoring, deck and payouts.

## What Was Implemented
All 3 planned improvements were completed, each on its own branch and merged with a pull request:
1. **Bug fixes and cleanup** (`fix/bugs-and-cleanup`): added 10s, only a 2-card 21 counts as blackjack, real shuffle/draw, Dealer inherits from Player, suit symbols, h/s shortcuts, `.gitignore`
2. **Betting and stats** (`feature/betting`): $100 bankroll, bets, 3:2 blackjack payout, double down, stats saved to `stats.json`
3. **Input validation and tests** (`feature/tests-and-validation`): bad bets (letters, $0, more than your bankroll) ask again instead of crashing, plus 12 pytest tests

## Testing
```bash
pip install pytest
python -m pytest
```
12 tests cover the deck (52 cards, no duplicates), Ace scoring, the dealer hit/stand rule, and payouts. I also tested by playing: wins, losses, pushes, doubling down, going broke, and restarting to check that stats save.

## Known Limitations
- No splitting or insurance
- Deck reshuffles every hand
- Delete `stats.json` to reset your stats

## AI Use
I used Claude (Anthropic) to help find bugs, plan the improvements, explain Git and Python concepts, and suggest code. I added the code myself, tested it, fixed issues, and wrote my own commits and pull requests.