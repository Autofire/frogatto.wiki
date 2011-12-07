  * {{{ add_object(object) }}}: inserts the given object into the level. The object should not currently be present in the level. The position of the object is tweaked to make sure there are no solid overlaps, however if it is not possible to reasonably place the object without a solid overlap, then the object will not be placed and the object and caller will both receive the event add_object_fail.
  * {{{ add_particles(string id) }}}: adds the particle system with the given id to the object
  * {{{ add_water(int x1, int y1, int x2, int y2, (optional)[r,g,b,a]=[70,0,0,50]) }}}: adds water of the given color in the given rectangle.
  * {{{ add_wave(int x, int y, int x velocity, int height, int length, int delta_height, int delta_length) }}}: will add a wave with the given characteristics at the surface of the water above the (x,y) point. (x,y) must be within a body of water. Waves are a visual effect only and may not display at all on slower devices.
  * {{{ angle_to(obj a, obj b) }}}: Get the rotation that a would require set to face b. Has helper method p_angle_to to calculate rotation.
  * {{{ animation(string id) }}}: changes the current object's animation to the given animation. time_in_animation is reset to 0.
  * {{{ best_between(list a, list b, boolean function(a,b)) }}}: Returns a list with each element pulled either from list a or list b, depending on the boolean function. For example, {{{debug(best_between([0,1,2], [3,2,1], def(a,b) a<b))}}} returns {{{[0,1,1]}}}. A use case could be, given two members in an RPG party who have gone for the combo attack, finding the combined highest attack and highest defense. See best_of() for a general solution for the entire party.
  * {{{ best_of(list of lists, boolean function(a,b)) }}}: For each index of the lists in the list, return the value for which the boolean function is true for each comparison. For example, {{{debug(best_of([[0,1,2], [3,2,1], [5,-1,5]], def(a,b) a<b))}}} would print {{{[0,-1,1]}}} to the console. If we reversed the less-than sign in the function passed in, we would get {{{[5,2,5]}}} printed to the console. A use case might be a boss taunting a party in an RPG, where he would name the lowest attack, lowest defense, and lowest health you're bringing to the fight. "You! You only have 25hp? Heh heh heh… wuss."
  * {{{ begin_script(string id) }}}: begins the script with the given ID.
  * {{{ blur(int alpha=0, int fade=10, int granularity=1) }}}: creates a motion blur for the current object.
  * {{{ can_load_game() }}}: returns true if there is a saved game available to load
  * {{{ checkpoint_game() }}}: saves a checkpoint of the game
  * {{{ collides(object a, string area_a, object b, string area_b) -> boolean }}}: returns true if area_a within object a collides with area_b within object b.
  * {{{ collides_with_level(object) -> boolean }}}: returns true if the given object collides with the level.
  * {{{ constrain(min, value, max) }}}: Returns value, limited to the range between and including min and max. For example, {{{constrain(0,-10,100)}}} would return 0. If we make {{{-10}}} int {{{10}}}, then the value returned would be 10.
  * {{{ cos(x) }}}: returns the cosine of x, with x specified in degrees
  * {{{ debug(...) }}}: outputs arguments to the console
  * {{{ debug_console() }}}: provides an interactive debugging console
  * {{{ debug_fn(formula x, formula y) }}}: This command returns the results of `y` unchanged while printing the results of `x`. For example, if you wanted to know what the variable `magic` was in the boolean function `f(magic)`, you could write `f(debug_fn('The value of magic is: {magic}', magic))`.
  * {{{ die() }}}: causes the current object to die. The object will receive the on_die signal and may even use it to resurrect itself. Use remove_object() to remove an object from play without it receiving on_die.
  * {{{ distance(int x1, int x2, int x3, int x4 }}}: returns the distance between two points, point x1,y1 and point x2,y2. See also distance.
  * {{{ distance(obj, obj) }}}: Returns the distance between two objects' midpoints. See also length.
  * {{{ distortion(int, int, int) }}}: (currently unsupported)
  * {{{ end_game() }}}: exits the game
  * {{{ end_script() }}}: ends the most recent script to have begun.
  * {{{ execute(object context, command cmd) }}}: this function will execute the command or list of commands given by cmd on the object given by context. For instance, animation('foo') will set the current object to animation 'foo'. execute(obj, animation('foo')) can be used to set the object given by obj to the animation 'foo'.
  * {{{ facing(int new_facing) }}}: changes the current object's facing according to the value of new_facing (1 for right, otherwise left).
  * {{{ filter(x, y, z) }}}: For each element in list {{{x}}}, exectute FFL {{{z}}} with the current element in the list accessable via a variable who's name is specified in string {{{y}}}. If {{{z}}} return a true value, append the current element being evaluated to a list which will be returned when we are finished evaluating all the elements in {{{x}}}.
  * {{{ find(x, y, z) }}}: For each element in list {{{x}}}, exectute FFL {{{z}}} with the current element in the list accessable via a variable who's name is specified in string {{{y}}} -- but only until z evaluates to a true value, at which point return the current element of the list.
  * {{{ fire_event((optional) object target, string id, (optional)callable arg) }}}: fires the event with the given id. Targets the current object by default, or target if given. Sends arg as the event argument if given
  * {{{ flatten(list) }}}: Flattens a list to a depth of one.
  * {{{ get_object(level, string label) -> object }}}: returns the object that is present in the given level that has the given label
  * {{{ group_size(level, int group_id) -> int }}}: gives the number of objects in the object group given by group_id
  * {{{ if(x, y[, z]) }}}: If {{{x}}} is true, then return the contents of {{{y}}}. If {{{x}}} is not true, then return {{{z}}} if {{{z}}} has been given -- otherwise, return {{{0}}}.
  * {{{ join(list )}}}: Makes the list into a string. Alias of {{{list_cat}}}. 
  * {{{ join_d(list, delimiter }}}: Makes the list into a string, but puts the delimiter string between the elements. Alias of {{{list_cat_delim}}}. 
  * {{{ length(x1, y1, x2, y2) }}}: Returns the length between the point x1,y1 and x2,y2.
  * {{{ list_cat(list) }}}: Takes a list of strings and returns one long string made by concatenating each element. For example: {{{list_cat(['Cat says ', list_get_random(['meow', 'purr']), '.'])}}} might return {{{Cat says meow.}}} While this example could be accomplished by simple addition, the real problem occurs when you have a variable-length list which must be handled recursively.
  * {{{ list_cat_delim(list, delimiter)}}} -- Concatenates each element in list as a string, and places between each element the delimiter string. For example, {{{'There`s a ' + list_cat_delim(['dog', 'cat'], ' an` a ') + '.'}}} produces {{{'There`s a dog an` a cat.'}}}
  * {{{ list_get_random(list)}}}: returns a random element from _list_.
  * {{{ list_replace_elements(list, index, data) }}}: pastes the list in {{{data}}} over top of the {{{list}}}, starting at element {{{index}}}. "{{{eg., args [1,2,3,4,5], 2, ['a', 'b'] would return [1,2,'a','b',5].}}}"
  * {{{ list_str(string) }}}: Returns a string as a list. {{{'Hi!'}}} would be turned into {{{['H','i','!']}}}. There is a known bug, in that some string-type input will produce garbage. For instance, {{{list_str(self.type)}}} will return random characters. It seems this can be worked around for now by using a where statement, like {{{list_str(foo) where foo = self.type}}}.
  * {{{ list_tween(list one, list two, percentage) }}}: A new list is returned containing elements between the two lists. For example, {{{list_tween([100,100], [0,50], 0.50)}}} would return {{{[50,75]}}}.
  * {{{ load_game() }}}: loads the saved game
  * {{{ map(x, y, z) }}}:  For each element in list {{{x}}}, exectute FFL {{{z}}} with the current element in the list accessable via a variable who's name is specified in string {{{y}}}. Hovewer, you should probably use {{{transform()}}} instead, it's much faster.
  * {{{ move_to_standing() }}}: tries to move the object downwards if it's in the air, or upwards if it's in solid space, until it's standing on solid ground.
  * {{{ music(string id) }}}: plays the music file given by 'id' in a loop
  * {{{ music_onetime(string id) }}}: plays the music file given by 'id' once
  * {{{ object(string type_id, (optional) (int midpoint_x, int midpoint_y, int facing,)  (optional) map properties) -> object }}}: constructs and returns a new object. Note that the difference between this and spawn is that spawn returns a command to actually place the object in the level. object only creates the object and returns it. It may be stored for later use. If you want to specify a midpoint_ or facing value, you must specify both midpoints and the facing value.
  * {{{ orbit_obj(x,y, rotation, distance) }}}: returns a list [x, y] containing the location of the point distance away from x,y at a rotation angle.
  * {{{ p_angle_to(int, int) }}}: Takes two sides of a triangle and computes the correct value of sine for them, `*`100. Helper method to: angle_to. Probably best to not use.
  * {{{ paused_speech_dialog(...) }}}: like speech_dialog(), except the game is paused while the dialog is displayed.
  * {{{ radial_current(int intensity, int radius) -> current object }}}: creates a current generator with the given intensity and radius
  * {{{ rect_current(int x, int y, int w, int h, int x velocity, int y velocity, int strength) -> current generator object }}}: creates a current generator object that has a current with the given parameters. Set the return value of this function to an object's rect_current to attach it to an object and thus place it in the level.
  * {{{ remove_object(object) }}}: removes the given object from the level. If there are no references to the object stored, then the object will immediately be destroyed. However it is possible to keep a reference to the object and even insert it back into the level later using add_object()
  * {{{ remove_water(int x1, int y1, int x2, int y2) }}}: removes water that has the given rectangular area.
  * {{{ report(obj, string1, string2)}}}: Adds a stats tag to be uploaded containing the position of the obj (usually self), and a field called string1 equal to string2. For example, report(self, 'on', 'false') would upload: {{{[custom]	pos="480,309"	on="false"[/custom]}}} to the server. **Please be sparing when using this!**
  * {{{ resolve_solid(object, int xdir, int ydir, int max_cycles=100) }}}: will attempt to move the given object in the direction indicated by xdir/ydir until the object no longer has a solid overlap. Gives up after max_cycles
  * {{{ save_game() }}}: saves the current game state
  * {{{ schedule(int cycles_in_future, list_of_commands) }}}: Evaluates each command in list_of_commands, and then executes the results cycles_in_future later. The object must be valid (not destroyed) and still present in the level for the commands to be run. 
  * {{{ screen_flash(list int[4] color, (optional) list int[4] delta, int duration) }}}: flashes the screen the given color, and keeps the flash going for duration cycles. If delta is given, the color of the flash will be changed every cycle until the duration expires.
  * {{{ scroll_to(object target) }}}: scrolls the screen to the target object
  * {{{ set_group((optional)int group_id) }}}: sets the current object to have the given group id, or to be in no group if group_id is not given
  * {{{ set_solid(x1, y1, x2, y2, boolean is_solid=false) }}}: modifies the solidity of the level such that the rectangle given by (x1, y1, x2, y2) will have its solidity set to the value of is_solid
  * {{{ set_var(string varname, variant value) }}}: sets the variable named varname within the current object. Note that you should generally use set(vars.blah, x) rather than set_var('blah', x). The only exception is if you want to create the command and save it for later execution on an object you don't yet have access to -- most useful with the spawn() function.
  * {{{ shake_screen(int x_offset, int y_offset, int x_velocity, int y_velocity) }}}: makes the screen camera shake
  * {{{ sin(x) }}}: returns the sine of x, with x specified in degrees
  * {{{ solid(level, int x, int y, (optional)int w=1, (optional) int h=1) -> boolean, (optional) 'debug'}}}: returns true if the level contains any solid space within the given (x,y,w,h) rectangle. If you have {{{'debug'}}} as the last arg, the function will draw a blue rectangle for one frame where it is checking.
  * {{{ sort(list [, boolean])}}}: Sorts `list`. If the optional boolean statement is given, it sorts the list based on it's results. The statement compares two elements given as `a` and `b`. Example: {{{sort([2,4,1,3], a > b)}}} would result in `[4,3,2,1]`. {{{sort([2,4,1,3])}}} would result in `[1,2,3,4]`. 
  * {{{ sound(string id) }}}: plays the sound file given by 'id'
  * {{{ sound_loop(string id) }}}: plays the sound file given by 'id' in a loop
  * {{{ sound_volume(int volume) }}}: sets the volume of sound effects
  * {{{ spawn(string type_id, int midpoint_x, int midpoint_y, int facing, (optional) list of commands cmd) }}}: will create a new object of type given by type_id with the given midpoint and facing. Immediately after creation the object will have any commands given by cmd executed on it. The child object will have the spawned event sent to it, and the parent object will have the child_spawned event sent to it.
  * {{{ spawn_player(string type_id, int midpoint_x, int midpoint_y, int facing, (optional) list of commands cmd) }}}: identical to spawn except that the new object is playable.
  * {{{ speech_dialog(...) }}}: schedules a sequence of speech dialogs to be shown modally. Arguments may include a list of strings, which contain text. An integer which sets the duration of the dialog. An object which sets the speaker. A string by itself indicates an option that should be shown for the player to select from. A string should be followed by a list of commands that will be executed should the player choose that option.
  * {{{ sqrt(int x) }}}: returns the square root of x
  * {{{ stop_sound(string id) }}}: stops the sound that the current object is playing with the given id
  * {{{ str(x) }}}: Attempts return x as a string. (verification requested)
  * {{{ strstr(m, n) }}}: Returns true if n is in m. (verification requested)
  * {{{ sum(x) }}}: Add all the elements of list {{{x}}} up, and return that value. For example, {{{sum([1,2])}}} would return {{{3}}}.
  * {{{ swallow_event() }}}: when used in an instance-specific event handler, this causes the event to be swallowed and not passed to the object's main event handler.
  * {{{ tan(x) }}}: returns the tangent of x, with x specified in degrees
  * {{{ teleport(string dest_level, (optional)string dest_label, (optional)string transition) }}}: teleports the player to a new level. The level is given by dest_level, with null() for the current level. If dest_label is given then the player will be teleported to the object in the destination level with that label. If transition is given, it names are type of transition (such as 'flip', 'iris' or 'fade') which indicates the kind of visual effect to use for the transition.
  * {{{ text(string text, (optional)string font='default', (optional)int size=1) }}}: adds text for the current object
  * {{{ time() }}}: returns the current real time, in seconds since... unix epoch?
  * {{{ time_hours() }}}: Like above, not localized.
  * {{{ time_minutes() }}}:
  * {{{ time_seconds() }}}:
  * {{{ title(string text, int duration=50) }}}: shows level title text on the screen for duration cycles
  * {{{ transform(list, list of commands) }}}: Executes list of commands for each element in the first list. In the list of commands' ffl, the element (from the first list) currently being evaluated is called {{{v}}}.
  * {{{ transient_speech_dialog(...) }}}: schedules a sequence of speech dialogs to be shown. Arguments may include a list of strings, which contain text. An integer which sets the duration of the dialog. An object which sets the speaker.