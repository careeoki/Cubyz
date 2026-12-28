## We do not accept low-effort content suggestions

It is easy to suggest something, but often it's much harder to implement and check if it fits the game.
So, before making a suggestion here on github (you can of course freely discuss ideas on the community discord server), please do the following steps:

- check if it follows the [Game Design Principles](https://github.com/PixelGuys/Cubyz/blob/master/docs/GAME_DESIGN_PRINCIPLES.md)
- make a reference implementation in the form of an addon, mod or fork of Cubyz (no content from other games)
- make sure it follows the requirements listed below, if applicable
- create a pull request with the suggested changes or make an issue using the blank issue template, don't forget to add some screenshots

## Requirements

### Textures

[Blockbench's Minecraft Style Guide](https://blockbench.net/wiki/guides/minecraft-style-guide/) is a very good overview of texturing and modelling for any block game. There are some additional things to note, and some ways in which Cubyz differs.


Models

Models in Cubyz can be a bit more detailed. For example, additional planes can be used to 

For further information, ask <img src="https://avatars.githubusercontent.com/u/122191047" width="20" height="20">[careeoki](https://github.com/careeoki) on [Discord](https://discord.gg/XtqCRRG). She has made a majority of the art for Cubyz.

### Structure Building Blocks (SBBs)

- the underground matters, often structures will generate on a slope or above a cave, exposing its underside, so make sure the structure continues underground and contains roots where applicable
- make sure you fill your structures with `cubyz:void` blocks before saving them, unless you actually want it to replace surrounding terrain with air blocks
- for trees and other structures with degradable blocks like leaves and branches, make sure all the blocks are converted to degradable variants using the `/toggledecay` command
- always capture the smallest volume possible, these structures are not cheap
- if your structure appears in bulk, try to split it into multiple randomized parts to avoid clearly visible repetition
- rare fun variants are encouraged (e.g. take inspiration from the bolete mushroom base)
