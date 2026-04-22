Welcome to the Apocalyptosis wiki!

This will be a game about running a secret cult in the modern world. Recruit priests, goons, and minions. Develop bases around the world. Discover deeper secrets of the deeper truths. Stay hidden.

The game design takes a lot of inspiration from [Endgame: Singularity](https://github.com/singularity/singularity). Do check out that game!

## Small TODO
* Fix hotloading of individual FTL (Fluent) files. (This works fine on Michael's machine but it hangs the game on Richard's machine)
* Recalculate texts when the Fluent files change or the text key changes or a text key is added
* Get images for the game speed arrows and the pause button
* Place region labels by their center, not by the top left. This is tricky because the center should be calculated for the region label only, not for the bases under it. (Benefit: label placement does not shift when the screen resolution changes and the text size becomes proportionally bigger or smaller.) (Alternative: make text size independent of screen resolution)
* adjust clippy settings (check tiger validator for examples)
* add doc comments everywhere
* update funds tooltip only when it's opened and while it's open, for efficiency. (But checking every frame whether it's open is probably not an improvement)
* stop base labels from stretching if they're under a long region name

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
* Make the pause and speed buttons indicate the current pause and speed state