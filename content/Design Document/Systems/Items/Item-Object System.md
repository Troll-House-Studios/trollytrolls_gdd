# Context

Items are the groceries the players are collecting. They are physical objects that bounce around in the cart, can fall out, and make the cart heavier, which ties collecting into how the cart drives.

# Design

## Systems

  * **Groceries**
      * Each item is a real grocery like a croissant, pie, tart, tomato, pumpkin or bell pepper.
      * Each item has its own size and weight. A pumpkin is big and heavy, a tomato is small and light.

  * **Items in the Cart**
      * Grabbed items drop into the player's cart and stay there as physical objects.
      * The heavier the cart, the slower its top speed, but the faster it goes downhill (see [[Shopping Trolly]]).
      * Items stay in the cart during tricks. Crashing or landing badly makes items fall out.
      * Items that fall out can be picked up by anyone.

  * **Special Items (future)**
      * Items can be given extra behaviors later without making a whole new system.

## Values

  **Weight** - How heavy each item is, which slows down the cart.

  **Size** - How much space each item takes up in the cart.

## Edge cases

  - Items should never push the cart around from inside the basket.
  - An item that falls out of the world should not be lost for good.

# Research and testing

| Stage of development | Type of testing      | Comments |
| -------------------- | -------------------- | -------- |
| Concept              | User interviews      |          |
| Prototype            | Internal playtesting |          |
| Build                | External playtesting |          |
