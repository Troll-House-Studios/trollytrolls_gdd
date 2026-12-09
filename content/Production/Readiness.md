# Readiness

Current state as of the end of Fall 2026. Update this at the end of every cycle.

| # | Category                              | Stage      |
| - | ------------------------------------- | ---------- |
| 1 | Playable Prototype                    | Validating |
| 2 | Creative Vision & Content Development | Exploring  |
| 3 | Technical Foundations                 | Validating |
| 4 | Quality Assurance & Validation        | Exploring  |
| 5 | Production Planning & Team Readiness  | Exploring  |

# 1. Playable Prototype - Validating

**Evidence**
  * Driving, drifting, air tricks and self righting on the shopping trolly ([[Shopping Trolly]]).
  * Collection spear: aim, shoot while driving, grab an item off a shelf and drop it in the cart ([[Collection System]]).
  * Shelves with items, a shared shopping list built from the shelves, and items appearing over the round ([[Shelf System]], [[Shopping List System]]).
  * Round timer, split screen for up to 4 local players with borders ([[Split Screen]]).
  * Checkout register prototype in the Shopping Cart Gymnasium.

**Gaps**
  * The loop has no real ending yet: no winner, no score screen.
  * Checkout lanes opening and closing at random is not in yet.
  * Players can't easily find active shelves yet (highlight and arrows are planned).
  * No stealing between players yet.

**Next steps**
  * Finish one full round: list → collect → checkout → winner.
  * Add the shelf highlight and offscreen arrows.

# 2. Creative Vision & Content Development - Exploring

**Evidence**
  * GDD with pitch, pillars (Replayability, Competition, Chaos), game loops and system pages.
  * Style guide image and reference board in the Art Document.
  * Asset list with props, animations, VFX, materials and items.
  * Art Gymnasium with the troll animations, cart, harpoon gun and shelves (our Art Zoo).
  * Audio test scene and Wwise in the project.

**Gaps**
  * No audio style guide or audio asset list yet.
  * No "beautiful corner" showing the target look.
  * No written art or audio pipeline (naming, folders, review, import settings).
  * Checkout, Enhancement and Customization GDD pages are still templates.
  * Level ideas page needs to be rewritten for Trolly Trolls maps.

**Next steps**
  * Write the audio style guide and asset list; turn the audio test scene into an Audio Zoo.
  * Build a beautiful corner in the Art Gymnasium.
  * Write a one page asset pipeline (art and audio).
  * Fill in the Checkout and Trolly Enhancement GDD pages.

# 3. Technical Foundations - Validating

**Evidence**
  * Godot 4 C# project on Perforce with export presets.
  * Keyboard & mouse and controller input for driving and shooting.
  * Steam lobby and online networking for carts are working in testing.
  * Debug tools (ImGui menu, scene hotkeys, match and network windows).

**Gaps**
  * Online sync for shelves, items, the list and checkout is not done.
  * 8 player online has not been tested.
  * No written build instructions or target machine performance check (1080p, 30 FPS).
  * Plugins and third party assets are not tracked in one place.

**Next steps**
  * Write build instructions and a plugin / license list.
  * Pick a target machine and measure FPS in the busiest scene.
  * Plan the online sync for items, shelves and checkout.

# 4. Quality Assurance & Validation - Exploring

**Evidence**
  * Testing plan tables on each GDD system page.
  * Internal testing in the gymnasium scenes.

**Gaps**
  * No QA checklist for builds.
  * No recorded playtest results.

**Next steps**
  * Make a build QA checklist (build id, launch, core loop, known issues).
  * Run and record one internal playtest per cycle, one external playtest from Cycle 2 on.

# 5. Production Planning & Team Readiness - Exploring

**Evidence**
  * This production folder: [[True Scope]], [[Milestones]], [[Risks]], [[Team]].
  * Task list in TrollyTrolls_Production.xlsx.

**Gaps**
  * Roster, roles and advocates need to be filled in and agreed by the team.
  * Task owners need to be confirmed.

**Next steps**
  * Team review of scope, milestones and owners before the end of Fall.
