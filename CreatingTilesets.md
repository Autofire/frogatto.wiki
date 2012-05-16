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
There are two kinds of tile patterns we have; one is called a (single) `tile_pattern`, and the other is called a `multi_tile_pattern`.  I'm going to briefly describe their function here, but for readability, I'll describe our intent in this nonexistant linked tutorial; this assumes you know what we're doing.

A single tile pattern picks which graphic and solidity data will be applied to a given position in game.  It does this by looking at the immediately adjacent tiles (only in the same zorder layer!) and querying what tile types are present there.  Inside a tile configuration file, a tile_pattern looks like this:

    tile_pattern: 	{
    		image: "tiles/pipes-small.png",
    		tiles: "03|13|23|33|43|53",
    		pattern: ".*   ,(pps)?,.*,
    		         !(pps), pps  ,!(pps),
    		          .*   ,(pps)?,.*",
     		},

The valid parameters are:
* `image` - This is relative to the images folder.
* `tiles` - This is the YX position of the tile in the spritesheet, measured in units of individual tiles - **no, that's not a typo**, dave found it more convenient to measure y first, then x.  We use an unusual numerical base here to ensure we only need 2 characters, which is base-52; numbers 0-9, then a-z, then A-Z (though you might hit 52 first before Z).
* `reverse` - A lot of tilesets have a given pattern, and need to have the exact same thing, flipped horizontally.  Rather than forcing you to make that by hand, as long as you're okay with recycling the same, horizontally flipped graphic, setting this to "yes" will spare you that time.
* `solid` - This lets you make a given tile graphic correspond to something solid, or non-solid.  Besides the obvious `yes` and `no` booleans, this also allows upward slopes (we currently have no provision for sloped ceilings, just floors, but would like to correct this).  There are two patterns for 45° slopes - `diagonal` and `reverse_diagonal`, which respectively are a slope with the bottom on the left and the top on the right, and vice-versa.  We also have patterns for 22° slopes (i.e. slopes that take two tiles sideways to go upwards by one tile).  These require two patterns for each direction, since on the first tile, the slope has to make it only halfways up the tile, and then on the second tile, you need a slope that starts at the halfway mark, and carries on to the top.  These are: `quarter_diagonal_lower`, `quarter_diagonal_upper`, `reverse_quarter_diagonal_lower`, and `reverse_quarter_diagonal_upper`.
* `passthrough` - this is simply a boolean; it takes a solid tile's upper-surface, and makes it "passthrough", which in our parlance means a bridge you can walk on, but which you can deliberately jump down through, and jump up through.  To spare duplication of information, the shape for this comes from `solid`; if you want something diagonal, as we use on our wooden bridges in frogatto, make this true, and then use a diagonal pattern for `solid`.
* `damage` - if a tile has a solid area, that solid area will deal this much damage when something bumps into it.
* `pattern` - this is the big enchilada; this is a 3x3 (or 5x5) grid which describes what tiles, around the actual tile being drawn, must be present.  Each of the cells is a [regex](http://en.wikipedia.org/wiki/Regular_expression);  our tiles are represented by a 3-letter mnemonic, such as `grs` for grass, or `rok` for rock.  Using `rok` as an example, the regex in a cell describes whether the tile should be empty (which is represented by whitespace `  `), whether the tile must be present`rok`, whether the tile is optional `(rok)?` (which means the tile can be either empty, or have that tile type in it, but can't have anything *other* tile type), whether the tile must have "anything but" a certain tile type `!(rok)`, whether a tile can be one of a set of various possible tiles `(rok|grs)`, or whether a tile can be anything, empty or not `.*`.  So for a simple example, the following code would display the "upper surface", aka the floor, of a hypothetical rock tile type:
    	{
   		image: "tiles/rock.png",
    		tiles: "01",
    		pattern: "(rok)?,     ,(rok)?,
                          (rok) ,(rok) ,(rok) ,
                          (rok)?,(rok)?,(rok)?",
    	},

Note that tile patterns are evaluated in order, and only the first one that matches is used.  This is important because some tile patterns, as used on later tiles in a set, have to have patterns that would conflict with earlier tiles in the set (e.g. they have to have a fairly general layout of matching to work at all, and if they were first, they would "claim" the tiles that another, very specific tile pattern needs to match with.
