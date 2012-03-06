As you write stuff for the game, things inevitably won't behave as intended, and you'll need to debug them.  Rather than guessing what went wrong, we have some tools that can let you diagnose what's going wrong.

Whilst the game is running, if you press `control-D`, the game will freeze, and a debugging console will appear on the screen (visually, it's not much at the moment, just an insertion point which lets you type).  This allows you to type any formula that's valid in FFL, and have the game output the results of that formula.  You can use this to ask all sorts of things that aren't visually obvious, such as how many hitpoints something has, what something's exact x,y position is, you can check variables - and most importantly, if you have an object that uses variables to keep track of what it's doing, or what's attached to it, you can check what's stored in them.  FFL is able, of course, to not just query values, but **change** them.  You can use the debug console to set any value you want, or run any function you want, just like you would when writing an object.

When you type in a variable like hitpoints, it can't mean anything on its own;  hitpoints are always "of a certain object".  To know which object is being referred to, the debug console lets you click on an object, and select it; frogatto himself (or really, the player object) starts as being selected by default, and you can select anything else by clicking on it, just like you would in the editor.

If I wanted to know how many hitpoints frogatto had, I could open the debug console, and type `hitpoints`.  If I wanted to set frogatto to having only one hitpoint, I could type `set(hitpoints,1)`.

### The debug console also has a few other helpful commands:
* `step` - will advance the *current object* only one frame and keep all other objects unchanged.
* `next` - will advance the game one frame.
* `prev` - will reverse a `next` command. `prev` doesn't work that nicely yet, though and after using it your game probably won't be able to continue outside of debug mode.

