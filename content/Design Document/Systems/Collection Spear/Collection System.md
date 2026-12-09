# Context

This is one of the core mechanics for trolly trolls. It is what will allow the differing players to be able grab items around the level and from each other.

## Hypothesis

This system should be fluid and  not add to the mental load while a player is driving around. The goal of the spear is to be able to shoot and drive at the same time.

## Measuring success

This feature is successful if the player is able to drive and shoot without have a mental stutter trying to know what mechanic they need to press

# Design

## Systems

  * **Aiming**
      * The spear sits on the cart and can aim in any direction, separate from where the cart is driving.
      * An indicator around the cart shows where the spear is pointing.

  * **Shooting**
      * The spear head fires out on a chain, then pulls back to the cart.
      * It pulls back early if it hits something.
      * Players can keep driving while the spear is out, so they can shoot while passing a shelf.

  * **Grabbing Items**
      * Hitting a shelf that has an item ready grabs that item.
      * The item rides back on the spear head and drops into the cart.
      * The spear can only carry one item at a time.

  * **Stealing (planned)**
      * Hitting another player with the spear will let you take an item from their cart.

## Inputs

| Action | Controller  | Keyboard         |
| ------ | ----------- | ---------------- |
| Aiming | Right Stick | Mouse location   |
| Shoot  | Left Bumper | Left Mouse Click |

## Values

  **Range** - How far the spear reaches.

  **Speed** - How fast the spear shoots out and pulls back.

## Edge cases

  - Hitting a wall or anything that isn't a shelf or a player pulls the spear back with nothing.
  - If the cart crashes while the spear is pulling back, the item should still end up in the cart.

# Research and testing

| Stage of development | Type of testing      | Comments |
| -------------------- | -------------------- | -------- |
| Concept              | User interviews      |          |
| Prototype            | Internal playtesting |          |
| Build                | External playtesting |          |
