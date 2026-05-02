Welcome to the Apocalyptosis wiki!

This will be a game about running a secret cult in the modern world. Recruit priests, goons, and minions. Develop bases around the world. Discover deeper secrets of the deeper truths. Stay hidden.

The game design takes a lot of inspiration from [Endgame: Singularity](https://github.com/singularity/singularity). Do check out that game!

## Accessibility Goals
* The game should be playable with keyboard and screenreader. While some on-screen information may not be directly available that way (for example: progress on expeditions), it should be discoverable in some way.  
  Rationale: it's achievable with this kind of game, so we should add to the library of games playable without sight.
  + Related: Game control keys should be discoverable. The easiest way is to provide key mapping in the settings.
  + Related: Provide audio cues when events interrupt the flow of the game.
* The game should be playable with controllers.  
  Rationale: Accessibility aids for people with limited mobility are sometimes based on popular game controllers.
* The game should have a mode where game time only advances when a key is pressed.  
  Rationale: This helps people who need a lot of time to examine the screen or react to changes.

## Small TODO
* add doc comments everywhere
* update funds tooltip only when it's opened and while it's open, for efficiency. (But checking every frame whether it's open is probably not an improvement)
* tooltip for follower display
* fix spacing of speed buttons

## Large TODO
* Add an ESC menu that pauses the game and allows Load Game, Settings, Exit, Resume
* Add ability to build new bases, as a project that takes time.
* Add an AccessibilityNode tree for accessibility.
* Add game save on exit
* Handle errors on save or load (Needs new moonshine_save release)
* Add an options menu
  + Add video settings:
     * windowed, borderless windowed, fullscreen
     * resolutions
  + Add a "time advances only on key press" option for accessibility.
  + Input controls remapping
* keyboard navigation for main menu and its submenus
* keyboard navigation in game
* Add a glossary to main menu and ESC menu