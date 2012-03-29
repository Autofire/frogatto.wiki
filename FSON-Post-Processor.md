# FSON Post Processor

Frogatto's FSON data format features a post-processor that is executed on documents after they are parsed. One of the key ideas of the post-processor is to ensure the document is legal FSON both before and after processing.

All post processor directives occur inside FSON strings. Any FSON string containing post processor directives begins with a '@' symbol followed by the directive.

Basic directives:

### Including other files

To @include another file into an FSON document, you can use a @include directive:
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

### Eval

If you want to evaluate an expression, you can do so using the @eval directive. For instance,

`"@eval 4 + 5"` becomes simply `9`. This can be useful for a number of reasons, but is especially useful to deserialize objects, which cannot be represented otherwise in FSON. e.g. `"@eval deserialize('0xaf2902')"`

### Base

Suppose you have a list of objects, and these objects share many similar features. You don't want to repeat the same attributes over and over. You can make the first item in the list a 'base' object using the base directive:

`[{"@base": true, image: "frogatto.png", solid: true}, {x:4, y:5}, {x: 8, y: 24}]`

This becomes,

`[{image: "frogatto.png", solid: true, x: 4, y: 5}, {image: "frogatto.png", solid: true, x: 8, y: 24}]`

Note that the @base object itself is not considered a 'real' object and is removed from the list.

### Derive

To specify defaults for a FSON object, we can derive it from another object.

`["@derive": "@include data/level/cube-trains/header-info.cfg",]`

This line makes the file which it is in have the attributes of the @included file. Both files must be valid objects.