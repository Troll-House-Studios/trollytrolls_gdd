# Context

Shelves are where the groceries live in the store. They are what the players are hunting for and shooting at with the spear, and they make up most of every level.

# Design

## Systems

  * **Store Sections**
      * Shelves can be any part of a store: freezers, produce stands, bakery sections, etc.
      * Each shelf holds one kind of item. A bakery shelf might hold croissants, a produce stand might hold tomatoes.

  * **Stocked Shelves**
      * Every shelf is always full of its item so the store looks stocked and alive.
      * Only some shelves have an item that can actually be grabbed. These are the shelves with an item from the shopping list (see [[Shopping List System]]).
      * Each shelf can only give out an item once per round.
      * To indicate to the player that a shelf will have an item. They will contain a highlight around the actual shelf as well as arrow indicator pointing down.

  * **Grabbing from a Shelf**
      * Players shoot a shelf with the spear to grab its item (see [[Collection System]]).
      * Shooting a shelf with nothing to grab gets you nothing, so aiming at the right shelf matters.

  * **Building Levels**
      * Shelves are building blocks. Level designers place a shelf, pick its item and pick how the items are arranged on it.
      * Arrangements can be shared, so all shelves of the same type look the same.

## Edge cases

  - If two players hit the same shelf at the same time, only one of them gets the item.
  - Shelves should be solid. Carts bump into them, they don't drive through them.

# Research and testing

| Stage of development | Type of testing      | Comments |
| -------------------- | -------------------- | -------- |
| Concept              | User interviews      |          |
| Prototype            | Internal playtesting |          |
| Build                | External playtesting |          |
