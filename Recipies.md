This page contains recipes for common actions that you will want to do sometime, along with a short discussion about each one.
## Adding A New Object (And Referencing It)
How to create a new object and keep a reference to it for later modification.

	on_create: "[
		set(alpha, self.vars.max_alpha), 
		set(brightness, 255),
		spawn(self.type + '.underlay', mid_x, mid_y+10, facing, [
			set(self.underlay, child),
			set(child.parent, self),
			])
		]",

Here, we have an on_create statement which does some stuff and then spawns our underlay sub-object. (A sub-object is defined in the same file as an object, and is accessed by a dot. So, `self.type + '.underlay'` is constructed this way so if we change our main object's ID the spawn statement won't need updating too.) We then have access, in the spawn statement list of commands, to our new unspawned object by the `child` variable. We set self.underlay to the child so we can mutate the child later.

	on_create: "[
		set(alpha, self.vars.max_alpha), 
		set(brightness, 255),
		[	add_object(obj),
			set(self.underlay, obj),
			set(obj.parent, self),
		] where obj = object('${self.type}.underlay', mid_x, mid_y+10, facing)
		]",

This is equivalent to the previous code. The only difference is that it's a bit longer, and we used the `${}` style string substitution instead of the addition operator for the object name. This last method is preferred in some cases because you don't have to create the object using the where `obj = object(…)` - it can be an object from anywhere. (eg, remove_object() from level, stored it in a variable `obj`, and the above code could be repurposed to add it back in. (Perhaps `where obj = if(obj, obj, object(…))`?)