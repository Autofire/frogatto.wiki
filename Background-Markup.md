Besides drawing pixels on the screen via objects and tiles, frogatto has one other primary means to blit stuff to the screen, heavily inspired by historic 8/16-bit games:  the ability to blit large, repeating textures, typically used for a parallax background (such as a distant horizon).

## Using Backgrounds

Each level can only have one background;  this is specified via a top-level `background: "background_name",` tag in the level file.  This background can have two modifications applied to it in a level:  it can be given a palette-shift via `background_palette: "palette_name",` (and this can be the same as a palette used for the level objects/tiles), and it can be given a positional offset via `background_offset: [x,y],`.  The positional offset is useful for backgrounds that need to line up with tiles or objects (such as a floor that recedes into the distance), since the only alternative to make them line up would be to simultaneously shift all objects and tiles on a level.

## Defining Backgrounds

Backgrounds are defined in the `~/data/backgrounds/` folder of your module.  The name of each background's file is the name of the background when referenced in a level.  Backgrounds have a few global values (mostly colors), and otherwise are entirely defined via layers which correspond to individual graphics drawn onscreen.

### Global Values

* `bottom: "RRGGBB"` and `top` are hexadecimal color values.  If you simply set them to the same value, they result in a single flat color being applied to the furthest backdrop of your level.  If you combine them with the `height` value, then they split the backdrop color for your level into two halves an upper half, and a lower half.  We used to use this on e.g. frogatto's seaside background to provide a bright-blue flat color in the "sky area" above, and a dark blue for the "underwater area" below, stretching on forever.  However, there's a major caveat at the moment which is the reason we don't use this in frogatto:  the "height" value does not play well with adjusting the level zoom.  This is a known bug which would need to be fixed if you intend to use this in your module.
* `top` a hexadecimal color value; see `bottom`.
* `height` an integer value corresponding to level coords, denotes where the top and bottom background colors meet.  See `bottom`'s description for more info.
* `width` how wide, in level coords, the background is drawn.

### Layer Values