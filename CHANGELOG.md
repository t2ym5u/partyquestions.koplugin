# Changelog

## [1.0.17] - 2026-12-09

### Changed
- Picks up game-common 1.26.0: countdowns and timers measure fractions of a
  second (a round ends on time), and in the board zoom several short drags
  add up.

## [1.0.16] - 2026-12-09

### Changed
- Picks up game-common 1.25.0: board zoom with clue bands on every side,
  board refreshes through the screen.
- Cards no longer name characters, films, series, games or brands still
  under copyright or trademark (superheroes, Disney/Pixar, Star Wars, Harry
  Potter, Tolkien, Roald Dahl and Dr. Seuss books, Astérix, Tintin, Lucky
  Luke, Smurfs, Peanuts, Muppets, James Bond, Mr Bean, Le Petit Prince, TV
  game shows, video-game characters...) nor Guy Fawkes, in English and
  French. About 530 cards were rewritten around fairy tales, myths,
  public-domain books and historical figures; French "Guess who" drops 47
  names that had no fitting replacement (307 to 260 cards). Seeded and daily
  picks may differ from before.

## [1.0.15] - 2026-12-09

### Changed
- Picks up game-common 1.24.0: a shared Display setting in the menu (larger
  text, thicker grid lines, landscape controls on the left; one choice for
  every game), and the Records screen and Daily Challenge solves where the
  game reports them.

## [1.0.14] - 2026-12-09

### Changed
- Picks up game-common 1.23.0: timers and play time stop while the reader
  sleeps, and a saved game that can no longer be read offers to start a new
  one instead of keeping the game from opening.

## [1.0.13] - 2026-12-09

### Changed
- Picks up game-common 1.22.1: the category table knows the games released
  on 2026-11-30. No change to this game.

## [1.0.12] - 2026-11-30

### Changed
- Picks up game-common 1.22.0: grid topology and hexagon drawing for the new
  board variants, and the Daily Challenge's board of the day. No change to
  this game.

## [1.0.11] - 2026-11-24

### Changed
- Picks up game-common 1.20.0: a deferred action (timer tick, computer's
  move, card flip) no longer runs once the game is closed or a new game has
  started, and the game is saved a few seconds after a move instead of after
  every one, and at once on close, suspend or power-off.
- The README screenshot shows the game in English.

## [1.0.10] - 2026-11-24

### Changed
- Picks up game-common 1.19.0: with the Dashboard installed, the title bar's
  close icon becomes a house that goes back to it.

## [1.0.9] - 2026-11-24

### Changed
- Picks up game-common 1.18.0: a status line cut off with "…" opens in full
  when tapped, so a long hint can be read.

## [1.0.8] - 2026-11-18

### Changed
- Picks up game-common 1.17.0 (a board redraw fix used by chess, binairo and
  tatami; no change in this game).

## [1.0.7] - 2026-11-12

### Changed
- Picks up game-common 1.16.0: games for two readers (new Two readers
  category) and the shared Start / Join dialog.

## [1.0.6] - 2026-11-09

### Fixed
- A language tried once in the game no longer sticks for good: the game
  now starts in KOReader's language (French when KOReader is in French),
  and a language picked in the game holds until KOReader's language changes.

## [1.0.5] - 2026-11-04

### Fixed
- A game no longer crashes when an outdated plugin is installed alongside:
  shared modules left behind by an older plugin are replaced by this
  plugin's own copy instead of being used as they are.

## [1.0.4] - 2026-11-04

### Changed
- Uses less memory: the game loads when you open it, not when KOReader
  starts, so it no longer takes memory or startup time while unplayed.

## [1.0.3] - 2026-11-03

### Changed
- Picks up game-common 1.11.0: the shared on-screen keyboard (where used)
  gives every key the same letter size, and the no-repeat history helper.

## [1.0.2] - 2026-11-02

### Changed
- Picks up game-common 1.10.0: the shared Tools → Games menu also lists
  the games' new "· multiplayer" entries under Party & quiz.

## [1.0.1] - 2026-11-02

### Changed
- Listed under **Tools → Games**, grouped by category, instead of its own
  entry in the Tools menu (game-common 1.9.1).

## [1.0.0] - 2026-10-30

### Added
- First release: twelve decks to read aloud — Would you rather, Never have I ever, Who's most likely to, Get to know you, Hot seat (three questions for one player), Famous dinner, Dilemmas, Absurd debates, This or that, Story starters, Guess who, Time machine.
- 3437 French / 3303 English family cards; opt-in Adults mode adds 409 spicier cards per language (never explicit).
- Deck multi-select, random order without repeats, Previous/Next, optional player names with turn display, "New game" once the deck is exhausted, saved game in progress.
- Interface in English, French, Spanish and German; cards in French or English.
