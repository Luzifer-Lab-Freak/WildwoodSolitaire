# Wildwood Solitaire (MVP)

Wildwood Solitaire is a self-contained Klondike solitaire game wrapped in an enchanted forest theme. The goal is a calm, clever experience with strong storybook identity.

## Identity
- Working title: Wildwood Solitaire
- Pitch: Klondike solitaire in an enchanted forest, where fairy tale relics bend the rules of each run
- Emotional target: a quiet evening in a strange, storied wood
- Platform: Android (Kotlin + Jetpack Compose)

## Base Rules (Klondike)
- Tableau: 7 piles (standard layout)
- Stock draw: draw 3
- Redeals: 1 redeal (two passes through the stock)
- Foundations: 4 (Ace -> King, one per suit)
- Undo: limited, 2 per run
- Hints: limited, 2 per run
- Auto-complete: yes, when all cards are face-up
- Stacking rules:
  - Tableau: descending rank, alternating color
  - Foundations: ascending rank, matching suit
  - Empty tableau piles: Kings only
  - Face-down cards flip when exposed

## Run Flow
1. Title/Menu -> New Run
2. Relic Selection (3 random relics, choose 1)
3. Deal (standard Klondike deal)
4. Play (relic active, undo/hint counters visible)
5. Run End (win or deadlock)
6. Results (score breakdown + stats)

## Win/Loss Conditions
- Win: all 52 cards in the four foundations
- Auto-complete triggers when all remaining cards are face-up and can be moved without further decisions
- Loss: deadlock (no legal moves remain). No move limit, no timer-based loss.

## Scoring
Scoring rewards completion and efficiency.
- Card to foundation: +10
- Face-down card revealed: +5
- Stock card to tableau: +3
- Undo used: -15 each
- Hint used: -10 each
- Relic activated (one-time): 0
- Run completed: +100
- Speed bonus: under 5 min +50, under 10 min +25
- Efficiency bonus: <100 moves +50, <150 moves +25
- Unused undos at end: +10 each
- Unused hints at end: +10 each

Score is visible during play and fully itemized on the results screen. Personal bests are tracked locally.

## Relic System
At the start of each run, 3 relics are drawn at random from the MVP pool. The player chooses 1. The relic is active for the entire run. Most relics are multi-use; the relic icon is displayed on the board and dims after use for 10 moves.

### MVP Relics (6)
1. Fool's Mirror: Flip any one face-down card in the tableau (three-time use).
2. Spinner's Thread: Move one card ignoring alternating-color rule (two-time use).
3. Wandering King: Place any card on an empty tableau pile (one-time use).
4. Fox's Bargain: Gain +1 undo and +1 hint, but final score is multiplied by 0.75 (passive once activated).
5. Moonlit Shuffle: Reshuffle all remaining cards in the stock (four-time use).
6. Elderwood Key: Pull any one face-up card from the middle of a tableau pile, leaving the rest intact (two-time use).

Relic design principles:
- Each relic bends exactly one rule
- Understandable in one sentence
- Creates interesting timing decisions
- Never makes the game trivially easy

## Theme and Art Direction
- World: the Wildwood, an enchanted forest with a storybook illustration feel
- Tone: quiet, atmospheric, slightly mysterious
- Palette: deep greens, warm amber, twilight purple, silver moonlight
- UI: minimal chrome, the forest is the interface

## MVP UI Screens
1. Title Screen (New Run, Stats, Settings)
2. Relic Selection Screen (3 relic cards, choose 1)
3. Game Board (Klondike layout + relic, undo, hint, score)
4. Results Screen (win/loss, score breakdown, stats)
5. Stats Screen (totals, bests, most-used relic)

## MVP Scope
Included:
- Klondike engine (draw 3, 1 redeal)
- 7 tableau piles, stock, waste, 4 foundations
- Deadlock detection
- 2 undos, 2 hints per run
- Relic selection and 6 relics implemented
- Scoring system and results breakdown
- Auto-complete when all cards face-up
- Title, relic selection, board, results, stats screens
- Local stats tracking, fully offline
- Clean Kotlin + Jetpack Compose architecture

Not included:
- Multiplayer, backend, accounts, leaderboards
- Daily challenges, objectives, metaprogression
- Energy/lives, ads/monetization
- Multiple variants, elaborate animations
- Music/ambient audio, achievements
- Tutorial beyond rules reference
- Relic unlocking or card skin customization

## Architecture (High-Level)
- UI layer: Jetpack Compose screens, rendering, input
- State holder: ViewModel per screen, Flow state, UI events
- Game engine: pure Kotlin, no Android deps
  - Card model, deck, shuffle
  - Move validation, relic effects
  - Deadlock detection, scoring
  - Undo stack, hint generation
- Persistence: local only (SharedPreferences or Room)

## Staged Build Plan (Reference)
1. Project skeleton
2. Card model + deck + shuffle
3. Klondike engine
4. Deadlock detection
5. Compose board rendering
6. Card interaction (tap + drag)
7. Undo + hint system
8. Relic system
9. Scoring engine
10. Results screen + stats
11. Auto-complete
12. Save/resume
13. Title screen + navigation
14. Theme + visual polish
15. Bug fixes + edge cases

## Design Values
Prioritize thematic identity, clarity of rules, relic timing decisions, smooth card interaction, replayability, and low-maintenance architecture. Avoid mechanic bloat, unclear board states, feature creep, backend requirements, and visual noise.
