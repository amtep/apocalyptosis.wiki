Welcome to the Apocalyptosis wiki!

This will be a game about running a secret cult in the modern world. Recruit priests, mooks, and goons. Develop bases around the world. Discover deeper secrets of the deeper truths. Stay hidden.

The game design takes a lot of inspiration from [Endgame: Singularity](https://github.com/singularity/singularity). Do check out that game!

## Small TODO
* Get rid of 1-second delay before game date is visible
* Fix hotloading of individual FTL (Fluent) files
* Limit UI frame rate
* Don't recalculate texts every frame, but only when the Fluent files change or the text key changes or a text key is added
* Get images for the game speed arrows, and highlight the current game speed somehow
* Place region labels by their center, not by the top left. This is tricky because the center should be calculated for the region label only, not for the bases under it. (Benefit: label placement does not shift when the screen resolution changes and the text size becomes proportionally bigger or smaller.) (Alternative: make text size independent of screen resolution)
* adjust clippy settings (check tiger validator for examples)
* add doc comments everywhere
* update funds tooltip only when it's opened and while it's open, for efficiency. (But checking every frame whether it's open is probably not an improvement)

## Large TODO
* Add the four suspicion categories: Intelligence agencies (global), Scientific community (global), Police (per region), News (per region).
* Add ability to buy new bases.]
    - Add ability to build new bases, as a project that takes time.
* Add followers: priests, mooks, goons. Start with 1 priest.
* Game intro at start.
* Add pause state to game speed.
* Add an AccessibilityNode tree for accessibility.
* Add game save on exit
* Add a main menu with savegame selection and game load and new game
  - Add an options menu
    + Add a "time advances only on key press" option for accessibility.
    + Input controls remapping