I recently had a discussion with Krista, that went something like this:

me: So, let me ask you something, let's say you -- you, yourself -- had to develop a new game, and your family's livelihood development depended on it ... what language would you use to program all the game logic, all the object behavior in? If the game had to be right, and work reliably, and you develop it as quickly and conveniently as possible.
her: Well, there are some choices, FFL, or Python, or C++, or Lua...
me: Yes. And remember, you don't want the "cleanest" or most "elegant". You want the language that is going to get a game delivered that will put food on your table.
her: I'd use C++
me: Yeah. I'd use C++ too.
me: But why? There are these higher level, more elegant languages that are meant to be better for rapid development. Why would we use C++?

We spent some time discussing things, and our basic conclusion was that FFL is roughly in the same 'bucket' as Python and Lua, and similar for productivity. For us though -- and do remember that Krista and I are seasoned developers -- C++ is just more efficient. Why? Largely because it's type safe, mature, and has well-established best practices.

It's a little ... disconcerting ... to say the least, to spend lots of time developing a custom language that we ourselves find less productive than alternatives.

Now, a big advantage of FFL is that its learning curve is much lower than C++. So people who are not me or Krista can be much more productive in it than they would be in C++. But, it would be satisfying if FFL was actually as productive for its intended uses as C++ is, for me and Krista, and ideally *more* productive.

Thus, I want to use this thread to outline, analyze, and introspect on what makes C++ such a usable language for us, and what we can integrate into FFL to make it more usable, enjoyable, and productive -- certainly for seasoned developers, and hopefully for everyone.

There are a number of features of C++ that we felt make it the most productive language for us. But the most important was *static type checking*. That is, in C++, we are very strict about putting in as much type information as possible, and then the compiler telling us about obvious mistakes.

It is also much easier to reason about types, to be able to tell what a function does on first glance, if it is explicit about what types it receives and returns. As such, I've started to introduce some optional type features to FFL.

Before you had something like,

`
	set_light_size: "def(lsize) [set(vars.lightSize, lsize), fire_event(self, 'light_size')]",
`

Now you can add type information like this:

`
	set_light_size: "def(int lsize) -> commands [set(vars.lightSize, lsize), fire_event(self, 'light_size')]",
`

This makes it explicit that the function accepts an int as a parameter, and returns a stream of commands for the game engine as a result.

The legal types we have are,

- int
- decimal
- string
- null
- list
- map
- object
- commands -- a special type which represents a stream of commands such as events return to the game engine.
- any -- can be anything at all. The default if you don't specify anything.

If you pass a function something that it's not expecting, it'll die, on the spot. Likewise, if a function returns something other than promised, it'll also die.

This is good, but we are working toward better. Now that we pass along the types of parameters, our FFL parser tries to analyze code paths and work out at compile time, what type an expression is.

Just having vague types like 'list' doesn't tell you much though. How do you know what kinds of elements the list contains? I've developed a syntax to allow for that. Here are some examples:

- [int] -- a list of integers
- [[int]] -- a list of lists of integers
- {int -> string } -- a map of ints to strings
- { [int] -> {string -> string} } -- a map of lists of integers to a map of strings to strings.

Thus, 'list' is really just a shorthand for [any] and 'map' for {any -> any}. It's better to give more details where possible!

So, you can do things like,

`
def([int] mylist, {string -> string} mymap) -> int
`

to give exact details about what's going in and what's coming out.

We also support *type unions*. A type union is simply a value that may be one of multiple types. Type unions use a very simple syntax:

`
def(object|null obj) -> int|decimal
`

This defines a function taking an object *or* null and returns an integer or decimal.

Note that if a function accepts null it must explicitly say so. This is very intentional. If a function just says it takes an 'object' and you pass it null, you'll get very loud complaints!

One other nicety is the addition of function *overloads*. Suppose you had a function that made objects talk:

`
talk: "def(object obj) ((some code here))
`

But suppose you often found yourself calling this on lists of objects. You want the function to be able to take a list of objects, and when invoked this way, do it for every object in the list. So, you do this:

`
talk: "def(object|[object] obj) if(is_list(obj), map(obj, talk(value)), ((some code here)))"
`

This works, but is somewhat cumbersome, in the type signature as well as the if logic. So, instead we can now create an overloaded function like this:

`
talk: "overload(
  def([object] obj) map(obj, talk(value)),
  def(object obj) ((some code here))
)"
`

When called, this function checks each function signature and uses the first function that matches the types of the arguments.

This is a starting point toward making FFL nicer to work with, and more robust. When working in C++, I can carefully bang out a program that works nice and reliably. I'll make mistakes, of course, but I'll fix them quickly and efficiently. With FFL it's easier for mistakes to linger, for an occasional bizarre unexpected case to occur. We want to move toward eliminating this.

The next step -- which I am working on next -- is to make it so all the built-in objects that Anura has -- things like custom objects, shader objects, variable storage objects, and so forth all have *named types* that are known to FFL.

For instance, we want to be able to make a function that looks like this:

`
def(frogatto_playable frogatto) -> commands frogatto.talk("hello")
`

A function like this should be able to be analyzed as soon as it's parsed, and without executing it once, the engine should do all the following checks:

- Is there a type that has been registered with FFL called 'frogatto_playable'?
- Does frogatto_playable have a property, 'talk'?
- Is this property, 'talk', a function which can be invoked with a single string as its argument?
- Does this frogatto_playable.talk function, when invoked, return commands?

If the answer to any of these is 'no', then the engine will immediately complain. You won't have to wait until the game gets into a situation where it is called.

Achieving this is still a little ways off, but I think once we get there i'll greatly improve FFL's productivity. I intend to add more posts as I go, adding more and more features to make FFL what I would consider an "industrial strength" language.

***

Sneak preview of what I'm working on now:

`
[card.card_type.draw_id | card <- level.chars, card is obj card, card.in_hand, card.marked_as_keep]
`

What is special about this code? I'm working on making it so when the formula is *parsed* the engine works out that 'card' must be a *card* object. Thus, all the lookups such as card.in_hand and card.marked_as_keep are checked to make sure those members exist in card, and if any of them do not, it will throw an error complaining.

Note that this happens at *formula parse time* -- the formula doesn't have to actually be executed, so if it's some obscure formula that hardly ever happens it'll still complain about the error.

In addition, it'll look up card.card_type.draw_id, see that it's an integer, and realize that this expression must evaluate to type [int].

***

**A few goals**

Let's talk about what we want to achieve in some overhauls to FFL. When FFL runs, there three kinds of problems it can encounter:

- Compile-time errors also known as static errors. These occur when the FFL is parsed. This is typically when an object type is loaded into memory, generally the first time you enter a level that uses one of those objects.
- Run-time errors also known as dynamic errors. These occur when FFL is executed and does something illegal.
- Incorrect behavior. This occurs when FFL is running, but the FFL runs without anything the engine considers an error, so execution of the game continues. However, it executes the _wrong_ behavior. Maybe Frogatto starts flashing and doesn't stop flashing when he's meant to. Maybe an object disappears off the screen. In any case, it's not what we expect.

Right now we have plenty of errors of each type. For instance, if you don't have the right number of parentheses in your formula, you will get a compile-time error. If you try to set a variable to an invalid type, you will get a run-time error. And there are plenty of ways to get incorrect behavior.

The biggest premise of our improvements are that _compile-time errors are better than run-time errors and incorrect behavior_. Why is this? Compile-time errors are consistent and reproducible. They will happen right up-front and you can fix them. It's even easy to make a special flag in Anura that will load _all_ objects up-front to ensure that you get every single compile-time error.

You can argue whether a certain situation should result in a _run-time error_ (halting the game) or if the engine should make a best effort to continue and likely cause _incorrect behavior_. However, a compile-time error is strictly better than either. A run-time error always has risk of showing up for customers, while a compile-time error will be weeded out immediately and fixed.

The system I'm working on aims to give some basic strong guarantees that an FFL developer can rely on. As a coder it's so relieving when I can think "I'm not sure if I'm doing the exact right thing here, but I know if I'm not I will get a compile error, and then will just fix it." I do this _all the time_ in C++ and it's a big reason I can be so productive in C++. When programming in a language like Python -- or FFL in its current form -- I feel so much more stress to remember "can I really do this? If I'm wrong I'll end up with some runtime error that will show up who knows when?"

**Fixing the dot operator**

In C++, when I see `level.character.hitpoints` I know that I am safe. When I see `level->character->hitpoints` I think "uh-oh, potential problems. Am I sure this is safe?" Why is this? Because anything you can use "." on in C++ can't possibly be NULL, and the symbols will be checked, so I know level.character.hitpoints will work fine. lThe -> operator works on pointers, though, and they might be NULL. So `level->character->hitpoints` has two possible points of runtime failure.

In FFL, right now if you go `level.character.hitpoints` what will happen? You might get a valid value (presumably an integer) but you might get null, if hitpoints isn't a symbol in level.character. Or you might get a run time error, if level or level.character aren't valid. That's two more possible outcomes than I'd really like. So, the biggest single improvement I want to make to FFL is that so once it's passed compile-time validation, you can be absolutely sure that `level.character.hitpoints` will successfully return the number of hitpoints -- and if this expression isn't valid for some reason, you'll get a sensible error message.

I want this to occur for every possible expression. As a programmer, worrying about symbol lookups like this being safe should not have to occupy your thoughts while coding.

The second biggest improvement is compile-time checking of function arguments. If you call filter(level.characters, value.hitpoints > 5) you should get a compile-time error if you aren't passing the correct types of objects to the filter() function.  The arguments you provide to a function will be checked when FFL is compiled, and this will give you strong assurance that function will behave as you expect.

**What we need to do**

Why is this all hard? It's hard because now every single FFL object has to expose information about the types it presents for use. FFL has to know, at compile time, that 'level' will evaluate to something that contains a 'character' and 'level.character' will evaluate to something that contains 'hitpoints'. It means we have to change the way we define objects and declare functions to accommodate.

The biggest change involves changes to how objects will store their state. Previously we've used tmp and vars as containers for variables, while we've used *properties* to implement dynamic behavior and give objects member functions.

Our current tmp and vars have several problems:

- Distinct containers called 'tmp' and 'vars' based on the persistence pattern of the variables within seems like bad design.
- These variables are accessible from other objects and so provide no support for data hiding and encapsulation
- tmp and vars do not embed any type information
- It's hard to customize the behavior of variables later if we decide we don't like their behavior -- we have to go through and change every call site that accesses them.

**New Style Properties**

I'm simply going to deprecate tmp and vars and have implemented a bunch of new features in properties which allow properties to serve a wide range of data storage and functionality needs.

Properties have been fundamentally overhauled to allow for any and all cases where you want to store a symbol in an object. I'll follow up on how new properties work in my next post.