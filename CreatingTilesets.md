#summary One- A start-to-finish guide for adding a new tileset to the game
Current at r4325 or feb 10 2011

###Visible elements inside frogatto are made of 3 different things:
- "Backgrounds" - Non-interactive images can be placed in background (or foreground) parallax layers; these are typically large images (256-512px) wide, and have fairly limited options for placement.
- "Objects" - Objects are our most flexible in-game entity.  They can be any size, and can be placed anywhere you want.  They can also interact with the player in any way we want.
- "Tiles" - Tiles are considerably less flexible than objects.  They can be placed only on a 16x16 grid, and their only form of interactivity is to be solid or not.  They exist in our engine for optimization reasons, and for convenience of placement/layout.  This convenience is mostly in the form of "autotiling", where the game automatically chooses the individual tile graphics for you, as you lay out a large section of a tile type, automatically placing edges pieces where they belong, and randomly picking interior pieces to fill in the center areas.

Tiles are divided into tilesets; for example, in the first (seaside) environment of the game, the solid brown rocks are one tileset, and the grey rocks behind you are another tileset.  Placing tilesets in the game is a bit like using a "paint" program; you select a tileset to place, and you paint that tileset onto the map.  There is no means in the editor to place individual tiles, if you want a specific feature in a specific place.  What's best to do in that circumstance is to create that feature as an object that merely "looks like" a tile, and place it in game.  We have found in practice that most purely decorative features, such as variations in rock shape, are best just left to purely random distribution;  if an individual feature shows up in a bad place in-game, you simply shuffle the tiles around a bit, and its location will change.

Tiles are represented in-game by a mnemonic; a 3-letter abbreviation for the tile.  For example, `grk` might be shorthand for "grey rock".  When our level files are created, they have inside them enormous matrices of tiles, each row being something like `grk, grk, grk,   , grk, grk, grk`, etc.  The mnemonic indicates the presence of a tile, the lack of it indicates an empty tile.

Tiles are coded by writing a tileset definition file, which lists all of the different arrangements/patterns which there are individual graphics to represent.  For example, if you have drawn an upper-right-corner edge tile, you will have a pattern corresponding to that in the tileset definition.  Because the list of potential edges for single tiles is a deterministic set about about 26 arrangements, we've made a pre-built arranagement for which you can run a perl-script to generate a full set of tile pattern definitions.


###To create a tileset, you do the following:
1. Draw the tileset, and save the image in `~/images/`.   Most tilesets go in `~/images/tiles`.
One formatting concern is worth pointing out; make sure the tileset image is a multiple of 16 pixels in dimension (outright being a power of 2 is probably a good idea for future-proofing).

2. Create a tileset definition file, and place it inside `~/data/tiles/`.  This is the most complicated step, and is covered below.

3. Link to this file inside `data/tiles.cfg` - the game will only look for tileset definitions in the specific files listed there (this is an optimization).  Just look at the ones there, and follow by example - it's the tile mnemonic, followed by a comma-separated list of files that define it's tiling patterns.

4. To make the tile placeable in the editor, create a listing for it in `data/editor.cfg`.  Each listing there is very short, and you can mostly follow by example, but I'll describe the fields it uses:
 * `category` - tiles are offered in a drop down menu in the editor, and this menu has a series of submenus.  This determines which one this tile-type goes in.
 * `type` - the mnemonic which represents the tile that will be placed.
 * `zorder` - which zorder layer a tile is placed in.  Although tiles can occupy the same zorder, it's strongly recommended that you do not have them share zorders, because some tiling patterns require empty tiles, not just tiles of a different type around them, and will malfunction if placed next to each other.  Also, note that at the time of this writing, zorders are written into the level files, which means you can't easily globally change them.  This sucks and we want to fix it.
 * `preview` - this is an arrangement of tiles, like a little one-zorder level-in-miniature, which will be displayed over on the sidebar of the editor when you have this tile type selected.  This is defined manually because not all tiles can display all arrangements, so this lets you define an arrangement that will actually display (some tiles for example, like pipes, may only go in strips one tile wide).
 * `x_speed` and `y_speed` - seeing a name like this, one might incorrectly expect that this makes a set of tiles outright "move" in-game, even if the player is standing still (like, perhaps, a conveyor-belt).  What it actually does, is it controls "parallax" - different sets of tiles can be given a parallax value (where 100 is the baseline), and will move either more quickly, or more slowly than the layer the player is on, thus appearing to be in the foreground or background.  Values greater than 100 are background, and lesser, foreground.

### Writing Tileset Definitions:
