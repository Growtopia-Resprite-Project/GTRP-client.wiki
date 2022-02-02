## Installing a resprite
Resprites mainly comes in `rttex` or `wav`/`ogg` format, and are simply modified versions of the original files. As such, it is very easy to install a resprite. However, there is an exception.

The `cache` is a special folder located in your Growtopia installation. It contains some sprites that can be found in `game`, `audio`, or `interface`. However, sprites in `cache` are prioritized over their original location. Moreover, replacing a sprite in `cache` will just be reverted back to its original by the game.

## Standalone installation
Installing resprites are very easy. Most resprites have a guide for standalone installation. For the most part, they boil down to "Replace the `rttex`/`wav`/`ogg` files in your Growtopia installation folder with the modified one."

However, this is not a possible approach if the original files are contained in `cache`. Some resprites may have a standalone pseudoclient for dealing with `cached` resprites, but for the most part, the GTRP Client is required.

## GTRP Client Installation
The GTRP Client is a pseudoclient that can handle all forms of resprite installations. Apart from automatically replacing files with resprited versions, it can also deal with `cached` resprites. The GTRP Client currently only supports Windows.

