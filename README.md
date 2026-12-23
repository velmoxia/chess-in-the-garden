# Chess in the Garden

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25568463.svg)](https://doi.org/10.5281/zenodo.25568463)

A calm game of chess against Luna, an opponent on film. Version 0.50 (build jardim-50), 23 December 2026.

**[Play in your browser](https://velmoxia.com/chess-in-the-garden/)** · free, no account, phone or computer

![Luna at the garden table, with the board halfway through a game](images/luna.jpg)

Luna sits across the table in a garden. She thinks, reacts, moves the right piece with her own hand, talks to you and shakes your hand at the end. The game is created by Bernardo Ramos Coelho (Velmoxia, Lisbon). This repository presents the project and is the place to report mistakes. The source code is not here (see below).

## What is original here

1. **An opponent on film that never loops.** Luna's waiting gestures are short clips shuffled at random. Between any two of them there is a passage made in advance, only at moments when the hands, the face and the shoulders of both clips really match: 231 passages in this version. When nothing matches, the film cuts to her face, as cinema does.
2. **The true position on the filmed board.** The table was filmed with an empty board. The pieces are drawn on it in perspective, with their shadows, and the filmed hands, hers and yours, reach for the right square and pick up the right piece.
3. **Cinema during a real game.** Close-ups of the piece that has just landed and of her face, chosen by what is happening on the board.
4. **An expression that follows the game.** Neutral in the opening, then confident, focused or surprised, from the evaluation of the engine and both clocks.
5. **A conversation with closed answers.** You choose from a few lines that make sense at that moment, and she remembers a bet or a promised opening.
6. **Human pace.** She takes time to think, more when it is hard, and speaks when you go quiet. The clock does not charge her for the cinema.

| | |
|---|---|
| ![Luna thinking](images/thinking.jpg) | ![A knight lands on its square](images/close-up.jpg) |
| ![Luna, close](images/luna-close.jpg) | ![The start page asks if you want to give your games to science](images/start-page.jpg) |

## Your games and science

Before the first game you are asked if you want to give your games to [Mox Open Games](https://github.com/velmoxia/mox-open-games), an open collection of games used to evaluate [Human Mox](https://velmoxia.com/en/human-mox/) (FCT project 2026.08728.CPCA). Nothing is chosen for you, the game is the same either way, and you can leave out any game when it ends. No name, no email, no day. What each game records is described in [DATA.md](https://github.com/velmoxia/mox-open-games/blob/main/DATA.md).

## This is a trial version

In English, against a man, with Luna playing Black or White. If you see something odd, press **Report** inside the game: it copies the version, the last shots and the moves, ready to paste into a message or into an [issue](https://github.com/velmoxia/chess-in-the-garden/issues) here.

## Source code

The source code is closed. All rights reserved. It is archived on Zenodo with restricted access, under the DOI below. Anyone can see the description and the fingerprint of the archived file:

`velmoxia-chess-in-the-garden-0.50-code.zip`
SHA-256 `35b0d60b7db1d2e617af1c1841010f153b18c57cc8ca90eb12f21cfb145cd5e9`

Interested in the code, a partnership or a licence? Write to velmoxia@gmail.com, open an issue in this repository, or use "Request access" on the Zenodo record.

## Cite

Ramos Coelho, B. (2026). *Velmoxia Chess in the Garden: a chess game against an opponent on film* (0.50, build jardim-50) [Software]. Zenodo. https://doi.org/10.5281/zenodo.25568463

## Credits

Idea, direction and decisions: Bernardo Ramos Coelho. Code: written with Claude (Anthropic). Video: made with Grok (xAI) and, in earlier versions, Leonardo.Ai. Hands in close-up: pictures by ChatGPT (OpenAI). Voice and garden sounds: ElevenLabs. Music: "Still Garden", by the author with Suno (paid plan). **Luna and her garden do not exist: they were made with AI.**

Luna's moves come from [Stockfish](https://stockfishchess.org) 19 lite (GPL-3.0), a separate program. Rules: chess.js (BSD-2-Clause). Piece drawings on the small board: Colin M.L. Burnett (CC BY-SA 3.0).

© 2026 Bernardo Ramos Coelho. All rights reserved, except the third-party parts listed above.
