# FSON Post Processor

Frogatto's FSON data format features a post-processor that is executed on documents after they are parsed. One of the key ideas of the post-processor is to ensure the document is legal FSON both before and after processing.

All post processor directives occur inside FSON strings. Any FSON string containing post processor directives begins with a '@' symbol followed by the directive.

Basic directives:

### Including other files

To include another file in an FSON document, you can use a @include directive:
`{ a: 4, x: 7, attr: "blah", name: "@include somefile.cfg" }`

The string "@include somefile.cfg" will be replaced with the parsed contents of somefile.cfg. somefile.cfg must itself be a complete, legal FSON document.

Now suppose you have a list of files that you want to include. Each of these files defines one or more objects and you want all of the objects in a list. You can use @include with multiple files and it will concatenate objects in the files as lists.

For instance:

filea.cfg: `{x: 4, y: 7}`
fileb.cfg: `[{x: 9, y: 2}, {x: 2, y: 9}]`

If you use

`"@include filea.cfg fileb.cfg"`

you will end up with,

`[{x: 4, y: 7}, {x: 9, y: 2}, {x: 2, y: 9}]`

Note that an @include with one argument will always just take whatever is in that file and substitute it. An @include with multiple files expects the files to contain lists and will concatenate these lists. If any of the files contains something other than a list, it will make it into a singleton list with whatever item is in the file.

### Flatten

A limitation of @include is that the file included must itself be a complete, legal FSON document. So suppose we had several entities like this, where each of the entities are actually big complex objects:

`[A, B, C, D, E]`

We wanted to break them into files to make them more manageable, so we created two files; file1.cfg contains `A, B, C` and file2.cfg contains `D, E`. This wouldn't be possible simply by going,

`["@include file1.cfg", "@include file2.cfg"]`

Because file1.cfg would contain `A, B, C` which isn't a legal FSON document. However, we could make file1.cfg contain `[A, B, C]` -- a list, which is a legal FSON document -- and file2.cfg contain `[D, E]`, also a legal FSON document. However, when the @include expansion was completed we'd have a final document like this:

`[ [A, B, C], [D, E] ]`

Which is not what we want. Fortunately we can use the @flatten directive in a list to flatten out any contained lists. E.g.

`["@flatten", [A, B, C], [D, E]] -> [A, B, C, D, E]`

So we can write our include statements thusly:

`["@flatten", "@include file1.cfg", "@include file2.cfg"]`

### Eval

If you want to evaluate an expression, you can do so using the @eval directive. For instance,

`"@eval 4 + 5"` becomes simply `9`. This can be useful for a number of reasons, but is especially useful to deserialize objects, which cannot be represented otherwise in FSON. e.g. `"@eval deserialize('0xaf2902')"`

Note that while @eval can be given any FFL formula, the values it has access to are only those that are available while parsing files -- that is, global game constants.

### Base

Suppose you have a list of objects, and these objects share many similar features. You don't want to repeat the same attributes over and over. You can make the first item in the list a 'base' object using the base directive:

`[{"@base": true, image: "frogatto.png", solid: true}, {x:4, y:5}, {x: 8, y: 24}]`

This becomes,

`[{image: "frogatto.png", solid: true, x: 4, y: 5}, {image: "frogatto.png", solid: true, x: 8, y: 24}]`

Note that the @base object itself is not considered a 'real' object and is removed from the list.

### Derive

To specify defaults for a FSON object, we can derive it from another object.

`{"@derive": "@include data/level/cube-trains/header-info.cfg"}`

This line makes the file which it is in have the attributes of the @included file. Both files must be valid objects.

### Merge

`{"@merge": "@include data/level/cube-trains/header-info.cfg"}`

Probably different than `@derive`.

## Advanced Usage

### Macros - Introduction

The FSON post-processor allows you to create _macros_ -- objects that may be created and then later referenced elsewhere in the document. For instance, suppose you had a certain location that you wanted to refer to throughout your file. You could set up a macro for it:

`"@macro key_loc": { x: 45, y: 87 }`

Then later, you can _call_ your macro:

`{"@call": "key_loc"}`

This object will be replaced with the contents of key_loc.

### Macros - Arguments

Using macros like this is somewhat useful, but it is rare that you want to use the exact same object multiple places in a document. Macros support _arguments_ that you can pass in to customize the object you're receiving.

Suppose we wanted to define an animation object we were going to use in many places. However, each place would want the area of the animation to be a little different. We might do this:

`"@macro anim": { area: ["@eval x", "@eval y", 32, 32], velocity_x: 100, velocity_y: 200 }`

Note the use of @eval. When you call a macro, the macro is evaluated, using the object that "@call" is found in as an accessible object. So, you can now call your macro like this:

`{ "@call": "anim", x: 10, y: 16 }`

The macro call will be evaluated and you'll end up with an object like this:

`{ area: [10, 16, 32, 32], velocity_x: 100, velocity_y: 200 }`

Macros are designed to allow avoidance of highly repetitive FSON code by repeating similar objects easily.

##See Also
If you want to include a value from a file in FFL, refer to the get_document('path/to/file') function as documented in [[Object-Functions]].