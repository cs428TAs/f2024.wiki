## Pitch
This project aims to develop a digital version of the classic board game "Wahoo" (also known as "Marbles"). While there are existing versions of the game, this version will introduce multiplayer functionality with an option to play against AI as well. All players will share the same game board, but with individualized perspectives. On each player's turn, a dice roll will determine available moves, which will be highlighted for selection, allowing players to advance their marbles accordingly.

## Features
* Wahoo gameplay
  * Players will be able to view and choose from all valid moves, with the game highlighting possible options based on their roll
  * Option to watch other players' turns in real time
  * Time limits for each player's turn
  * Automatic matchmaking for multiplayer sessions
  * In-game chat functionality for teammates
* Game conclusion
  * Automated announcement of the winning player or team.

## Possible Architectures

### Web-based

* Could consider Blazor WASM or Blazor Server-side
* Could consider TypeScript and React

### BLE/WiFi App

* Could consider Unity for mobile or desktop

### Computer game play only App