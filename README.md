# Kumulus ♟️
[![Play Kumulus Online](https://img.shields.io/badge/♟️_PLAY_KUMULUS-ONLINE-brightgreen?style=for-the-badge)](https://kumulus-web.onrender.com/)


**A chess-inspired tactics game where capturing can backfire.**

Kumulus is an experimental chess variant played on a **7 × 7 board**. Instead of treating every capture as a straightforward exchange, it introduces transformations that can change the type, color, or even existence of the pieces involved. Players must think about the *result* of an interaction, not just the piece they appear to capture.

## What makes Kumulus different?

- **Morphing:** Captures can produce a different piece rather than simply removing the target.
- **Color changes:** Some interactions leave a piece belonging to the opponent.
- **Combination:** Friendly pieces can combine into another piece, subject to the game's combination rules.
- **Annihilation:** Certain interactions remove both pieces.
- **Transformation-aware checks:** Move legality is evaluated after the transformation has taken effect. A seemingly natural defensive capture may therefore be illegal if it exposes your king to check.
- **Geminus:** A custom piece that adds another tactical option to the board.

These mechanics are intended to make material exchanges less predictable and create unusual tactical decisions.

## Current project status

Kumulus is a playable, evolving prototype. It includes:

- A web interface for playing the game
- A custom C++ engine based on a modified Fairy-Stockfish codebase
- A variant configuration and custom rules
- An experimental AI evaluation, **V2b**
- Automated rule and AI-quality tests

The game still needs broader human playtesting. In particular, questions about opening balance, middlegame strategy, combinations, and promotion are worth exploring.

## Playtesting and feedback

Interested in chess variants or abstract strategy games? Feedback is welcome, especially on:

1. Whether captures and transformations create interesting choices
2. Whether combining pieces creates too much incentive to concentrate material
3. How morphing affects attacks, defense, and the middlegame
4. Whether the rules are easy to learn and explain
5. Bugs, surprising positions, and balance concerns

If you try Kumulus, please describe the position and the move sequence when reporting an issue. Constructive criticism is very welcome.

## Technical background

Kumulus currently uses **custom C++ modifications to Fairy-Stockfish**. Its transformation rules are not expressible through a standard `variants.ini` configuration alone. This repository represents an independent experimental implementation, **not an officially supported Fairy-Stockfish or PyChess variant**.

The AI evaluation is experimental; test results should not be interpreted as proof of optimal play.

## Playing Kumulus

A browser-based prototype exists. For the current playable build and access details, please check this repository's project information or contact the maintainer. Availability may vary while the prototype is being developed.

## Project direction

The near-term goal is to improve the rules documentation, collect human playtesting feedback, and continue evaluating the engine. Integration with larger chess-variant platforms is a possibility for the future, not a promised feature.

## Contributing

Thoughtful feedback, reproducible bug reports, test positions, and technical discussion are all appreciated. Please use the repository's available issue or discussion features if enabled.

---

**Created by Bernie Diener.** Thanks for taking an interest in Kumulus!

