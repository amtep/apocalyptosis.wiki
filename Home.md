Welcome to the Apocalyptosis wiki!

This will be a game about running a secret cult in the modern world. Recruit priests, goons, and minions. Develop bases around the world. Discover deeper secrets of the deeper truths. Stay hidden.

The game design takes a lot of inspiration from [Endgame: Singularity](https://github.com/singularity/singularity). Do check out that game!

## Accessibility Goals
* The game should be playable with keyboard and screenreader. While some on-screen information may not be directly available that way (for example: progress on expeditions), it should be discoverable in some way.  
  Rationale: it's achievable with this kind of game, so we should add to the library of games playable without sight.
  + Related: Game control keys should be discoverable. The easiest way is to provide key mapping in the settings.
  + Related: Provide audio cues when events interrupt the flow of the game.
* The game should be playable with controllers.  
  Rationale: Accessibility aids for people with limited mobility are often based on popular game controllers.
* The UI should not flicker.
  Examples of flicker are a blank frame between scenes, or a UI element jumping between frames, or only being visible for a few frames.  
  Rationale: Flicker is very visually disturbing for some people. It's also a quality issue in general.

## Small TODO
* add doc comments everywhere


## Large TODO
* Put the difficulty in the save metadata and show it in the load menu
* Task display on bases (should hide priest tasks if no priests, minion tasks if no minions)
* UI for switching tasks on bases (maybe combine with task display, if it's a drop-down selector)
* show recruitment progress on bases
* congratulatory popup when first minion is recruited
* explanatory popup when first started recruiting
* Add a "promote minion to priest" task
* UI for transfering followers to another base
* Add discovery tree and make research task work.
  + Add dependencies between discoveries
  + Allow tasks to depend on a discovery to be unlocked.
  + Same for regions
  + UI for research points
  + UI for buying discoveries with research points
  + UI for showing discovered discoveries
* Add ability to build new bases, as a project that takes time.
* Add expeditions that uncover things.
  + Expeditions are local to a region and must be started from a base in that region.
  + Expeditions take a set number of followers of each type and take time.
  + Expeditions have an initial cost and a daily cost.
* Add consequences for negative funds. Pay interest? Bankruptcy and end of game if too negative?
* Add ability to subvert politicians.
  + Politicians are local to a region.
  + They reduce police suspicion but increase intelligence suspicion.
  + Unlocked by a discovery: insider trading, which increases funds by 0.1% per day per politician
  + Starting some expeditions uses up a subverted politician.
  + Random politician names?
* Add an AccessibilityNode tree for accessibility.
* Handle errors on save or load (Needs new moonshine_save release)
* Add an options menu
  + Add video settings:
     * windowed, borderless windowed, fullscreen
     * resolutions
  + Input controls remapping
* keyboard navigation for main menu and its submenus
* keyboard navigation in game
* Add a glossary to main menu and ESC menu