Widgets are components of Frogatto's built-in GUI capabilities. They behave much like regular objects in FFL, but with a limited number of events. To use a widget, you must attach it to an object via set_widgets() or add_widgets(). (See [Object-Functions](Object Functions) for the complete set.) Some widgets have dedicated controllers which can be used in the graphical editor, but the interface for those isn't covered here. All widgets can be scripted without the use of widgets if different behaviour is needed. For a live example of how to use widgets, you could have a look at ~/modules/frogatto/data/objects/experimental/button_controller.cfg.

## common
Common to all widgets.
### Variables
* type: A string, like "button" or "text_editor". See below for details.
* align_h: Horizontal alignment. One of "top", "center", or "bottom".
* align_v: Vertical alignment. One of "top", "center", or "bottom".

## button
A button you can click on.
### Variables
* label: A widget specifying the face text of the button.
* padding: A list containing x/y padding values. For example, [12,6] would give us 12 pixels of horizontal padding between the text and the outer edge of the button, and only half that vertically. (This could also be given by the variables hpad and vpad, but it's neater to do it with padding.)
* resolution: Either "normal" or "double". Double makes the button render pixelly, so it's in style with the rest of Frogatto.
* style: Either "default" or "normal". Difference unknown.

### Events
* on_click: Run when the button is clicked on and then released. (This is the proper behaviour for any buttons.)

## text_editor
A text-entry box with editing control.
### Variables
* width: How wide the text-box is.
* font_size: How many points should the font be?
* color: What colour should the text be?

### Events
* on_change: Fired when the text is edited.
* on_move_cursor: The cursor is moved.
* on_enter: The return key was pressed.
* on_tab: Tab-completion should run. (Tab was pressed.)
* on_escape: The escape key was pressed.
* on_begin_enter: Unknown.
* on_change_focus: Focus is lost or gained.

<!--## 
### Variables
### Events -->