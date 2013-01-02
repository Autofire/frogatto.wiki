Q: How do I run the game in a different language?

A: Frogatto automatically detects and uses the system language by default. However, you can force it to use a different language by setting the `LANG` environment variable.

For example, to force Frogatto to display English on Mac and Linux, run `LANG=en frogatto`.

And on Windows, you can use BAT files @DDR0 posted in this [thread](http://www.frogatto.com/forum/index.php?topic=247.msg1260#msg1260), or run the following in a command prompt.
```
set LANG=en
start Frogatto.exe
```

In the future, an easier way to manually select language in game may be added.

---
Q: Frogatto keeps walking left as soon as I start the game.

A: This has happened to a few people on Linux, and it is due to the system incorrectly recognizing an input device such as mouse as a joystick. A workaround is turn off joystick support in Frogatto. Run `frogatto --no-joystick`, and this will be saved in the preferences. Alternatively you can edit `~/.frogatto/preferences.cfg` and add the entry `"joystick": false,`. Check [issue #74](https://github.com/frogatto/frogatto/issues/74) for updates.