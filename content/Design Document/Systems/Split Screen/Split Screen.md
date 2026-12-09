# Context

Trolly Trolls is a couch game for up to 4 players on one screen. Every player needs a clear view of their own cart, while still being able to see the shared timer and shopping list.

# Design

## Systems

  * **Player Views**
      * Each player gets their own part of the screen with a camera following their cart.

| Players | Layout                                      |
| ------- | ------------------------------------------- |
| 1       | Full screen                                 |
| 2       | Left and right halves                       |
| 3       | Three quarters, the fourth is left empty    |
| 4       | Four quarters                               |

  * **Borders**
      * Black borders split each player's view so it's clear where one screen ends and the next begins, similar to Mario Kart.
      * With 3 players the empty quarter is filled black.

  * **Shared HUD**
      * There is one timer and one shopping list for everyone, placed where all players can see them.
      * The HUD moves depending on the number of players so it never covers the middle of anyone's view. With 3 players it sits in the empty quarter.

  * **Joining and Leaving**
      * When a player joins or leaves, the screen rearranges for the new number of players.

## Edge cases

  - The timer and list should always draw on top of the borders.
  - Online players don't get a view on this screen, only players on this PC do.

# Research and testing

| Stage of development | Type of testing      | Comments |
| -------------------- | -------------------- | -------- |
| Concept              | User interviews      |          |
| Prototype            | Internal playtesting |          |
| Build                | External playtesting |          |
