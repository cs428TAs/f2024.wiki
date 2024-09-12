Proposal by Alden Howard (ach222@byu.edu)

## Pitch
The goal of this project is to create the game "spoons" on a set of mobile devices. To play, each player pulls out their device and connects to a room. The players sit in a circle and input their locations in the app (similar to Family Style Co-Op Kitchen). The player's hand, the current card, and a set of spoons (equal to the number of players minus 1) are all displayed on each user's screen. Play then proceeds normally according to the rules of [spoons](https://bicyclecards.com/how-to-play/spoons). The users can pass the current card or a card in their hand (by tapping/swiping on the card). Once they have four of a kind or another spoon has been grabbed, the players can grab a spoon (again by tapping). Players are eliminated as rounds complete.

## Features
* Anonymous game creation (user sets username each time).
* Standard spoons gameplay.
  * Card passing via swipe or tap.
* Multiple rounds and player elimination.
* Announcement of winner.

## Possible Architectures

### Web-based

A similar setup flow to Kahoot.

#### Components

* Server - session/game manager
* Client web app

### BLE/WiFi App

#### Components

* Unified app (possibly multi-platform), clients connect via local discovery; no server per se.