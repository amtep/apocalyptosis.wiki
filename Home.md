Welcome to the Apocalyptosis wiki!

This will be a game about running a secret cult in the modern world. Recruit priests, goons, and minions. Develop bases around the world. Discover deeper secrets of the deeper truths. Stay hidden.

The game design takes a lot of inspiration from [Endgame: Singularity](https://github.com/singularity/singularity). Do check out that game!

## Small TODO
* Fix hotloading of individual FTL (Fluent) files. (This works fine on Michael's machine but it hangs the game on Richard's machine)
* Recalculate texts when the Fluent files change or the text key changes or a text key is added
* Get images for the game speed arrows and the pause button
* adjust clippy settings (check tiger validator for examples)
* add doc comments everywhere
* update funds tooltip only when it's opened and while it's open, for efficiency. (But checking every frame whether it's open is probably not an improvement)
* change main menu buttons to react to Clicked instead of Pressed
* tooltip for follower display

## Large TODO
* Add the four suspicion categories: Intelligence agencies (global), Scientific community (global), Police (per region), News (per region).
* Add ability to buy new bases.
    - Add ability to build new bases, as a project that takes time.
* Game intro at start.
* Add an AccessibilityNode tree for accessibility.
* Add game save on exit
* Add a main menu with savegame selection and game load and new game
  - Add an options menu
    + Add a "time advances only on key press" option for accessibility.
    + Input controls remapping