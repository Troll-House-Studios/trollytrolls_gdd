# Context

The shopping list gives the round its goal. Every player is racing to collect the same list of groceries from around the store, which pushes everyone toward the same shelves and creates chaos and competition.

# Design

## Systems

  * **The List**
      * At the start of each round a new shopping list is made from the groceries that are in the store.
      * The list has one of each item. If bread is on the list there will only ever be one bread.
      * The more players there are, the longer the list.
      * All players share the same list, so every item is a race.
      * Later, some items will be worth more than others.

  * **Items Appearing**
      * Not every item on the list is available right away. Items appear on shelves over the course of the round.
      * More items appear as the round goes on, so the end of the round gets more hectic.
      * When an item appears, it shows up on one random shelf that holds that item, so players can't memorize where things will be.
      * Each item only appears once per round.
      * Later: how fast items appear will also depend on how many items players have already collected.

  * **List UI**
      * The list is always on screen so players know what to look for.
      * When a player has an item, that item will be moved to their section of the UI.
      * If an item falls out or gets stolen, it moves back.

  * **Finding Items (planned)**
      * Each player sees an arrow above shelves that have an item ready to grab.
      * If the shelf is off screen, the arrow sits on the edge of the screen pointing toward it.

## Values

  **List Length** - How many items are on the list for each player count.

  **Item Spawn Rate** - How much of the list has appeared at each point in the round.

## Edge cases

  - If the store has fewer kinds of items than the list wants, the list just uses every kind.
  - Players joining or leaving mid round keep the same list.
  - Restarting the round makes a brand new list.

# Research and testing

| Stage of development | Type of testing      | Comments |
| -------------------- | -------------------- | -------- |
| Concept              | User interviews      |          |
| Prototype            | Internal playtesting |          |
| Build                | External playtesting |          |
