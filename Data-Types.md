All expressions in Anura are stored as a particular data type.  This is used by our "strict mode", which amongst other things, protects you from accidentally feeding in function parameters that are quite different from what the code you wrote to receive them can handle.  This document describes what the basic types are, how they can be combined into containers, how you can declare type unions, and also talks about about type-casting.

In a sentence, we have automatic type-casting when it's a conversion that wouldn't destroy information.  We have manual type-casting when it would.

As a brief overview, our basic types are:
* int
* decimal
* string
* null
* list
* map
* object
* commands
* any
* functions

I could start with the basic data types (strings, ints and all that); they're described below, but for understanding the engine, I think it's much more important that we cover a different basic data type, first:

## Commands
Firstly, all expressions resolve to a value.  //Period.//  It's a bit confusing, because there are often snippets of code in an Anura game that look like this:
```
on_process: "animation('normal')",
```
That statement says that during the process event (i.e. once every frame of the game), we want to execute the following line of code.  That line of code looks like an instruction to "do something", it doesn't look like a numerical/textual value - how can it resolve to a value?

The trick lies in how our engine handles the core design problem of a "game loop".  During each frame, it runs through a bunch of expressions inside all the different object files (the player, the monsters, etc) that describe what it's supposed to do - these include things like changing an animation, removing/adding an object, subtracting hitpoints, etc.  The big trick is; we don't run through these commands //whilst we're deciding what to do// because they could change what we decide to do as we're in the process of doing it - at worst, we could be expecting to read a number from another object, but end up having a disaster where that object gets removed by something else, first.  That's a whole sea of problems called (http://en.wikipedia.org/wiki/Race_condition)[race conditions], and by designing our engine to avoid them, you don't have to worry about these.

Instead, we pile up all of the changes we want to do at the end of the frame, which ends up eliminating how they 'depend on' other stuff, and then we run them all in sequence.  **An expression that describes one of these "change something" instructions is of the `commands` type.**  Part of why we're able to do this is that - if you look at any complicated expression; once you resolve any part of it (merging, say, `3 + 5` into `8`), everything else 'boils away' and you just get left with a straight list of `commands` to run.  For example:
```
on_process:  "if(cycle = 100, animation('explode'), animation('normal'))",
```
In that expression, you'll never have both sides of that `if()` execute.  Ultimately, once you crunch the expressions (let's say it's cycle 80), all you're left with is merely:
```
animation('normal')
```
And that's just a `command`.  Quite often you'll have a series of them, but at the end, they'll be all that's left.  So commands are a fundamental part of our engine, and they're very frequently the return type of a function.

## Decimals
Decimals store numbers.  They're almost always what you should use.  Our decimals can store any value between `-2^63/10^6 to 2^63/10^6 ... which comes out to (9.2 * 10^12)`.  In english:  up to a trillion.  Fairly roomy, but might break down if you're doing and sort of math that changes orders-of-magnitude, like square-root calculations and such (check out the `hypot()` function if you're doing that, btw, you won't regret it).

If you keep adding and subtracting to one of these for a long time, it will "wrap around" like a clock, and you'll start from the other end. 90,000,000,000 + some more will turn into -90,000,000,000 after adding to it for long enough.

## Int
Integers store whole numbers only, not fractions.  Our integers are "32-bit signed", which means they can be positive or negative, and they can store values from:  ` -2^31 to 2^31 ... which comes out to 2.14 × 10^9` (in english, up to a billion).

The point of using integers isn't any fluff about optimization or memory-usage or any of that crap.  **Use integers when the value you are storing is intrinsically indivisible.**  Like, when you're talking about, say, the number of shots the player has on the screen - there's no such thing as "half of a shot".  If one does come up in your calculations, then it's probably a mistake, and you'll want to know about it and fix it.

If you try to add an int and a decimal (or other arithmetic operations); the result will be a decimal (because that doesn't destroy information).  If you try and set an int to a decimal, implicit rounding would destroy information, so we force you to make a human decision how that's going to be done.  There's an `int()` function which is really just the classic `floor()` function by another name - it always rounds down, so `lib.math.floor(1.9)` would equal `1`.  `lib.math.ceil()` always rounds up.  `lib.math.round()` rounds to the nearest whole number just like you learned in elementary school.

## Strings
Anura has strings, which can be delimited with single-quotes.  `'I am a string'`  They can also be delimited, perl-style with the letter `q`, and whatever character-pair comes *immediately* after that `q`.  For example, parentheses are popular:  `q(I am a string.)`  In part, because this style lets you use single-quotes inside the string:  `q(I'm a string.)`.

Using tildes `~` marks a string as being "translatable", which means if you run gettext on your Anura Module, it'll pull out a giant list of every translatable string, and set them all up to be translated by another person, into a different language.  It also solves the 'escaping quote-marks' problem, so you can use single and double quotes in dialogue just fine.  Dialogue between characters is obviously the big application of this.  

It's worth noting that `\n` acts as a newline, and `\\n` acts as a newline that won't get eaten by the editor when you save a level.  For dialogue that's written inline in a level file, always use `\\n`.

Strings can be concatenated with `+`, for example: `'I'll charge you ' + 4 + ' dollars.'` Strings can also evaluate expressions inline: `'I'll charge you ${4} dollars.'`  Only during these ops is 'number -> string' implicit typecasting considered intentional; if you try to `set(my_string, 1)`, it'll complain.  In this case, the `str()` function will do the explicit cast.  For example, a working chunk of code there would be `set(my_string, str(1) )`.




= Maps =
The map data type is created with the syntax {{{ {'thing_one' -> 1, 'thing_two' -> ~two~, ...} }}} and so on. Now, if we set the variable {{{var}}} to that map, {{{var.thing_one}}} evaluates to {{{1}}}, and {{{var.thing_two}}} would evaluate to the translatable string {{{'two'}}}. This is one of the rarer structures, as most of it's functionality has been absorbed by FormulaList. You can access string types via {{{var['think_one']}}}.

= Lists =
A list in FFL is created using the syntax {{{[thing1, thing2, thing3, ...]}}} and so on. Let's set the variable {{{var}}} to {{{[a, b, c, d]}}}. If we want to access {{{a}}}, we would check {{{var[0]}}}. Similarly, if we wanted to check {{{b}}}, we would look in {{{var[1]}}}. A slice of the list may be obtained using the syntax {{{list[e1:e2]}}}. For example, the statement {{{debug(var[1:3])}}} would print {{{[b, c]}}}. {{{debug(var[2:4])}}} would print {{{[c, d]}}}. If you want to add to a list, you must append another list. For example, {{{var + [e, f]}}} would be {{{[a,b,c,d,e,f]}}}. It is important to remember that you can only assign a variable once per FML event. (See FrogattoMarkupLanguage for more details.)

To iterate over a list, you can use {{{map(list, 'thing', [*code goes here*])}}}. The code in the bit where code goes is executed once for every item in the list, and the item is accessed via the variable {{{thing}}}. eg, {{{set(thing.x, thing.x+1)}}} would set each of the list's elemets's x value to be one higher. It is useful to note that you can iterate through a list by index by saying {{{map(range(size(var)), 'index', var[index])}}}.

To make a list shorter, you can use {{{filter(list, 'thing', *condition*)}}}. This works much the same as {{{map(...)}}}, but instead of returning a list of commands it returns the list you passed in less the elements where the condition did not evaluate to {{{true}}}. For example, {{{filter(var, 'letter', 1d2 = 1)}}} would randomly select half the list.

= Integers =
An integer is a type of variable which contains one whole number. This number may be positive or negative.

= Decimal Numbers =
A decimal number is like an integer, but it has five decimal places. Fixed-point numbers are compatible with fixed-point numbers in operations.
Note: Decimal numbering only came to Frogatto with version 1.4, there is the occasional place where an integer is still implicitly converted to a decimal.

= Strings =
A ~string~ is translatable. A 'string' is not. You can put a {{{variable}}} into a string by saying {{{'bla bla {variable} bla.'}}}. For example, if variable was equal to {{{5}}}, we'd have {{{'bla bla 5 bla'}}} as the string. (Note that a variable can contain code, in addition to a simple value. FFL makes no distinction.)

= Objects =
The most common object is an actor, such as Frogatto, an ant, a shooting flower, and so on. These objects all have common variables, listed in ObjectProperties. For more on working with objects, see the GameObjectProgrammingGuide. Objects such as these may be created with ObjectFunctions  such as {{{object(...)}}} or {{{spawn(...)}}}. Objects are passed by pointer, so setting a variable to an object makes the variable that object too. In addition to the common objects, there is also a level object. This is accessed via the variable {{{level}}}. {{{level.camera}}} returns a list saying where the screen is, and level.chars returns all the objects actually in the level. (The name is a holdover from the very early days of the engine, when we used a _chars_ system instead of the current _objects_ system.)

= Commands =
A command is anything like {{{set(x, 10)}}} or {{{debug('test')}}}. It tells the Frogatto engine to do something. A command is run when it's _exposed_, lost to the ether -- that is to say, it's not being handled by something, or stored, it's just being left unassigned. Almost every command you ever see will be this type. Commands can, of course, be stored in lists. Since ObjectEvents can only have one thing inside them, a list has to be used to store multiple events to be run. This is important, as it means that the entire list is first evaluated to commands and _then_ the commands are run. This is why, if `x` is currently `5`, {{{[set(x, x+10), debug(x)]}}} will actually print `5`! When the list was _exposed_, it didn't consist of instructions like `set x to itself + 10, then print the value of x`. Each element had already been evaluated, so the list was now {{{[Set x to 15. Print 5.]}}} Now that we have our commands evaluated, we actually run them.

Let's look at this common source of baldness.
{{{
on_find_targets="
  map(chars, 'char', 
    set(list, list + [[char.x, char.y]]))
  where chars = filter(level.chars, 'char', char.type = 'target')"
}}} 
Let's say that `list` is set to `[[10,5]]` before this event is fired, and our level has targets at `1,2`, `3,20`, and `0,6`. If we were to `debug(list)` in another event, we would find that `list` contained 
{{{
[[10,5],[0,6]]
}}} 
What's going on? You screwed up your `filter()`? Your `map()` isn't iterating? You _clearly_ set the list to be added to correctly.

Well, not quite.

As we know, a [FormulaMap map(...)] command returns a list. Since `set()` returns a command, and the command is evaluated before it is actually run, what we've executed is a list of commands that looks like: {{{[Set list to [[10,5],[1,2]]. Set list to [[10,5],[3,20]]. Set list to [[10,5],[0,6]].}}} Each time we iterated over our `set(list, ...)` function, we got a fully independent command. Since all the commands were determined before any were ran, we set `list` three times but we could only see what we set it to the final time. The correct way to set our list would be:
{{{
on_find_targets="
  set(list, 
    map(chars, 'char', [char.x, char.y])
  ) where chars = filter(level.chars, 'char', char.type = 'target')"
}}}

= Properties =
A property is like a [Functions function], but it can access all the variables an event can. Instead of being declared with a functions="...", a property is described like this:
{{{
[properties]
  fun = "def(var_in), *your code here using var_in*"
  prop = "*your code here*"
[/properties]
}}}
In the first case, `fun`, we have some code which returns some [FormulaDataTypes value] and takes a value. You would call it by saying `fun(x)`. The second case, `prop`, just returns a value when it's name comes up. It is used, simply, `prop`.

Properties can be accessed by using the dot operator on an object. If we have the variable `obj` set to be some object with a property `prop`, we can simply access that object's property by saying `obj.prop`. It is important to remember that properties are executed in the context of the object calling them, so if we want to set a variable in the object where we defined the property and we are calling the property from another object, we need to use the syntax `set(me.variable, ...)` instead of just `set(variable, ...)`.

Properties can also recurse. A property with an ALL_CAPS name is treated as a static constant by the engine. Properties can be typed, the details of which can be found at [[http://www.frogatto.com/forum/index.php?topic=533.0|http://www.frogatto.com/forum/index.php?topic=533.0]].

= Booleans =
A boolean statement evaluates to either true or false. Operators that produce a boolean value include =, !=, <, and so on. An integer value of 0 is false, while everything else is true. null() is numerically 0, and as such evaluates to false as well. Objects are always true. An `if()` function takes a boolean value for it's first augment, and a `filter()` function takes one as the last augment.

Boolean functions may be combined with `and`, and can also be prefaced with `not` for negation. You can't say '`and not`', however, so enclose the boolean to be negated in brackets.

= Functions = 
A lambda function which subtracts one could be written as {{{ def(x) x-1 }}}. This may be used with set() as the second arg, or just used in place if needed. Otherwise, functions /may/ be defined in a functions= string, or as a property. The difference is that the property can access any variable of the current object, not merely the ones passed in as args. A function may only operate on the passed-in variables. You can recurs by simply calling the function by name (you can't do this for a lambda function, because it by nature has no name) or you can use the recursion syntax. This example searches for an element in a list.
{{{
    def my_index(ls, item, n)
      base ls = []: -1       #case where we've got to the end of the list and nothing found#
      base ls[0] = item: n   #case where we've found a match#
      recursive: my_index(ls[1:], item, n+1)  #recursive case: no match -- search next item#

}}}

= Derivative Data Types = 
These data types were found in the source code. They are mostly maps.
{{{
david@ubuntu:~/anura$ grep DECLARE_CALLABLE src/*.hpp
src/bar_widget.hpp:     DECLARE_CALLABLE(bar_widget);
src/button.hpp: DECLARE_CALLABLE(button);
src/camera.hpp: DECLARE_CALLABLE(camera_callable);
src/color_picker.hpp:           DECLARE_CALLABLE(color_picker);
src/custom_object_widget.hpp:           DECLARE_CALLABLE(custom_object_widget);
src/data_blob.hpp:      DECLARE_CALLABLE(data_blob);
src/dialog.hpp:DECLARE_CALLABLE(dialog);
src/draw_primitive.hpp: DECLARE_CALLABLE(draw_primitive);
src/formula_callable_definition.hpp:#define DECLARE_CALLABLE(classname) \
src/grid_widget.hpp:    DECLARE_CALLABLE(grid);
src/isochunk.hpp:               DECLARE_CALLABLE(chunk);
src/isoworld.hpp:               DECLARE_CALLABLE(logical_world);
src/isoworld.hpp:               DECLARE_CALLABLE(world);
src/label.hpp:  DECLARE_CALLABLE(label);
src/layout_widget.hpp:          DECLARE_CALLABLE(layout_widget);
src/level.hpp:  DECLARE_CALLABLE(level);
src/lighting.hpp:               DECLARE_CALLABLE(sunlight);
src/lighting.hpp:               DECLARE_CALLABLE(lighting);
src/pathfinding.hpp:    DECLARE_CALLABLE(directed_graph);
src/pathfinding.hpp:    DECLARE_CALLABLE(weighted_directed_graph);
src/shaders.hpp:        DECLARE_CALLABLE(program)
src/shaders.hpp:        DECLARE_CALLABLE(shader_program)
src/skybox.hpp:         DECLARE_CALLABLE(skybox);
src/text_editor_widget.hpp:     DECLARE_CALLABLE(text_editor_widget);
src/view3d_widget.hpp:          DECLARE_CALLABLE(view3d_widget);
src/voxel_model.hpp:    DECLARE_CALLABLE(voxel_model);
src/voxel_object.hpp:   DECLARE_CALLABLE(voxel_object);
src/widget.hpp:DECLARE_CALLABLE(widget);
}}}