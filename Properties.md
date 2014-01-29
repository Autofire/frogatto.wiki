An object may have a complex data type called a property. This is our attempt to solve a problem of variables in a program. A variable that is manually updated against a value, may, by accident, simply stop being updated one day. For example, say you had a variable in a GUI panel, `screen_width_with_padding`, which updated when the size of the window was changed. Several months later, you refactor part of the panel, and the line which recalculates the `screen_width_with_padding value` goes missing. The initial call to the function is still there, so everything looks good when you start it up and it was only a minor edit anyway and well that was the last time anyone tested the panel before release.

Properties allow you to state the relationship of the value of the property, so you don't have to update the variable. It keeps the definition of the value in one place, to reduce errors. It introduces some meta-data into the variable definition, such as persistence, explicit internal state, and types. 

Properties are aggressively cached by the engine, so they are not slow to use.

This document discusses properties in the context of game [[objects|Game-Object-Programming-Guide]]. However, this basically applies to [[classes|Ffl-classes]] as well. (You might want to have a look at the sample there.)

Objects' properties are, simply, specified in the `properties: {}`. (As with all maps, this is defined using our Friendly [JSON](http://en.wikipedia.org/wiki/JSON) format. Simple key quotes are optional, and comments are allowed.) For example, a `screen_width_with_padding` property might look like:
```
properties: {
	_padding: "[15,15]", //Vertical and horizontal padding in pixels.
	screen_width_with_padding: "zip(level.camera_position[2:4], _padding, a-b*2)",
}
```
Now there is no danger of our screen_width_with_padding value loosing sync with the actual screen width. In addition, if _padding is renamed, the engine will complain when it tries to load the object - not when the property is used. This can save a lot of work trying to track down a fault in a hard-to-trigger property. (The examples on this page assume the object is has `is_strict: true` set. This mode enables a very strict type checking mode. Without it, much of the load-time error checking won't happen.)

A property is private to the object if it is prefaced with an underscore, such as `_padding` is in the previous example.

A property map can have the following keys. A sensible default for all these are implied by the previous single-string formats.
* `type`: A pipe-delimited list of types. eg, `"string|null"`.
* `default`: The initial value for the variable. Interpreted as ffl, so strings must be quoted like `"'standard'"`.
* `editor_info`: A map containing the editor entry definition for the property. eg, `editor_info: {type: "boolean", value: "false",}`. An object exposing a property like this will need an editor_info entry, which looks like `editor_info: {category: 'for the drop-down menu', help: 'text to display on mouseover'}`. (This is generally placed before the `properties: {}` definition, after single-line variables are initialized. See the [[style guide|Style-Guide-for-2014]] for more on organization.)
  * `type`: Probably one of `"enum"` (various types), `"boolean"` (bool type), `"int"` (int, compatible with decimal), `"points"` ([[int, int]] or [Point2d] from lib_2d, I think.), `"decimal"` (decimal), or `"label"` (string label of another object).
  * `value`: Initial value for the variable, eg, `"'standard'"` or `"mid_x-(7*32)"`. (Conflicts with default of property, probably shouldn't use both at once.) Generally specified for everything but label.
  * `enum_values`: If `type` is set to `enum`, this is what's in the list. eg: `["none", "standard", "iPhone", "iPad"]`
  * `min_value`: For an `int` or `decimal`, the minimum value of the slider. Defaults to -100, iirc. 
  * `max_value`: Defaults to +100.
* `get`: A plain property, specifies the value of the property. For example, `get: "x+5"` would make the property always return our x position with an offset.
* `set`: A single-arg function, runs when the property is set to a value. For example, `set: def(int x_in) -> commands set(me.x, x_in-5)` would set our current x position to the value passed in less the offset. (Note: I believe there is some way to access property-specific storage, so you could theoretically make tiny little state machines.)
* `set_type`: If `set` is set to a plain string, such as `set(me.x, value-5)`, `set_type` would be set to `int`. This would be equivalent to the example for `set`. `get_type` is just the `type` field.
* `init`: A function run when the object is initialized. Exact details hazy, but useful for whatever a storage-backed property is.
* `variable`: `true` (default) or `false`. If false, disables `persistent`, `dynamic_initialization`, and changing.
* `persistent`: The value of the property is saved when you save the game.
* `dynamic_initialization`: I'm not sure about this one. I think it defers the type-check of the variable until after the object is actually made and any setters have been run, eg in `[[spawn|https://github.com/frogatto/frogatto/wiki/Object-Functions]]()`.

Properties can be switched around from constant to variable to get/set to function without any change required in other areas of code. This means you don't have to specify something, for example, as `unsure_of_the_future: "def() 5"` because you might need to scale 5 to some other variable later. The system before this, still in use in places, was to set functions in a `functions: ""` block (accessed via me.name), variables that we wanted saved in `vars: {}` (accessed by `me.name` or `me.vars.name`), constants (eg, `variable: false`) in `consts: {}` (accessed by `consts.name`), and temporary variables which we didn't want saved (eg, `persistent: false`) in `tmp: {}` (accessed via `tmp.name`). This made it difficult to switch between, say, a constant 5 and a functionally-derived 5. An additional historical note, but functions were purely functional - they didn't get the current object passed to them for free like properties do. This mean we would often see functions taking `level`, `me`, or its deprecated synonym `self` as their first arg. This proved to be annoying, and was removed for properties. While properties are more verbose, they are much more flexible and we would not have discovered what we needed if we hadn't been able to go through the original system first.

For further reading, refer to the developer reference at the bottom of the wiki [[home]] page. For examples, check [frogatto_playable.cfg](https://github.com/frogatto/frogatto/blob/master/data/objects/playable/frogatto_playable.cfg) and [camera_controller.cfg](https://github.com/frogatto/frogatto/blob/master/data/objects/effects/control/camera_controller.cfg). For a nice, simple example, check the [ant_flying.cfg](https://github.com/frogatto/frogatto/blob/master/data/object_prototypes/enemies/ant_flying.cfg) prototype.