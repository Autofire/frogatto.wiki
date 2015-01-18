Widgets are components of Frogatto's built-in GUI capabilities. They behave much like regular objects in FFL, but with a limited number of events. To use a widget, you must attach it to an object via set_widgets() and they can be cleared from an object with clear_widgets(). (See [Object-Functions](Object Functions) for the complete set.) All widgets can be scripted without the use of widgets if different behavior is needed. For a live example of how to use widgets, you could have a look at ~/modules/frogatto/data/objects/experimental/button_controller.cfg. The FSON that describes the widget acts like a template to create the widget from.

## common
Common to all widgets.
### Variables
* type: A string, like "button" or "text_editor". See the widget types list for details. This field is required so that the factory function that builds widgets knows what sort of widget to create.
* id: A string that can be used to identify the widget
* x/y/width/height/rect/draw_area: Different ways of specifying the position and area of the widget.
* on_process: FFL formula that is performed every cycle.
* tooltip: A string containing the tooltip to be displayed when the mouse is hovering over the widget.
* visible: A boolean indicating whether the widget is visible or not.
* enabled: A boolean indicating whether the widget process events.

### Variables that should be avoided when possible
* zorder: Specifies the z-ordering to use when the widget is grouped with other widgets.
* align_h: Horizontal alignment. One of "top", "center", or "bottom". 
* align_v: Vertical alignment. One of "top", "center", or "bottom".

## button
A button you can click on.
### Variables
* label: A widget specifying the face text of the button. This can be *any* other widget. To be consist with frogatto style of dialogs the graphical_font widget should be used.
* padding: A list containing x/y padding values. For example, [12,6] would give us 12 pixels of horizontal padding between the text and the outer edge of the button, and only half that vertically. (This could also be given by the variables hpad and vpad, but it's neater to do it with padding.)
* resolution: Either "normal" or "double". Makes the border of the button either single or double sized. 
* style: Either "default" or "normal". Difference unknown.

## image
An example of an image widget which, when ran in the debug console, spawns a half-heart above frogatto's head.

	set_widgets(
		widget(me, {
			type: 'image', 
			image: 'gui/hud3.png', 
			area: [52,49,68,65], 
			x: 0, 
			y: -50,
		})
	)

### Events
* on_click: Run when the button is clicked on and then released. (This is the proper behavior for any buttons.)

## text_editor
A text-entry box with editing control.
### Variables
* width: How wide the text-box is.
* font_size: How many points should the font be?
* color: What color should the text be?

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

## Reference
### Types of Widgets
This list is taken from `~/src/widget_factory.cpp`, and contains all the widget types available in Anura.
* animation_widget
* animation_preview (editor builds only)
* border_widget
* button
* checkbox
* combobox or listbox
* dialog
* drag_widget (editor builds only)
* graphical_font_label
* grid
* image
* section
* key_button
* label
* poly_line_widget
* rich_text_label
* tileset_preview
* scrollbar
* slider
* text_editor
* progress
* selector
* object
* bar
* color_picker
* layout
* file_chooser
* view3d (isomap builds only)
* poly_map
* particle_system
* movie (libvpx builds only)
* tree