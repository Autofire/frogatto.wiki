Widgets are components of Frogatto's built-in GUI capabilities. They behave much like regular objects in FFL, but with a limited number of events. To use a widget, you must attach it to an object via set_widgets() or add_widgets(). (See [Object-Functions](Object Functions) for the complete set.) Some widgets have dedicated controllers which can be used in the graphical editor, but the interface for those isn't covered here. All widgets can be scripted without the use of widgets if different behaviour is needed.

## common
Common to all widgets.
### Variables
* type: A string, like "button" or "text_editor". See below for details.
* align_h: Horizontal alignment. One of "top", "center", or "bottom".
* align_v: Vertical alignment. One of "top", "center", or "bottom".

## button
A button you can click on.
### Variables
### Events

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