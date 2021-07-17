# Information
Checkboxes are stored in `$gtk.args.state.sui_checkboxes` as a hash of type  
`{:id=>{:id, :x, :y, :w, :h, :box_color, :fill_color, :padding, :checked}}`  

Checkbox states can be changed directly by accessing `$gtk.args.state.sui_checkboxes`:  
`$gtk.args.state.sui_checkboxes[:id_symbol][:checked] = false`

Checkboxes are not modified by calling `checkbox` again with the same `id`. It is recommended to `remove_checkbox(id: :id)` then call `checkbox` again to replace an existing checkbox.

Checkboxes are not set to default when hotloaded.

# Methods
`checkbox(id:, x:, y:, w: 20, h: 20, box_color: [0, 0, 0], fill_color: [0, 0, 0], padding: 2, checked: false)`  
Returns an `array` containing `primitive` `hashes` that compose the checkbox. The checkbox state is determined by `checked:`.  

- `id`: `symbol` containing the name of this checkbox. Used to refer to this specific checkbox by the sub-module.
- `x`: `integer` or `float` containing the checkbox's `x` origin.  
- `y`: `integer` or `float` containing the checkbox's `y` origin.  
(Optional)  
- `w`: `integer` or `float` containing the checkbox's width in pixels. (Default: `20`)
- `h`: `integer` or `float` containing the checkbox's height in pixels. (Default: `20`)
- `box_color`: `array` of `[r, g, b]` containing the checkbox's border color. (Default: `[0, 0, 0]`)
- `fill_color`: `array` of `[r, g, b]` containing the checkbox's fill color. (Default: `[0, 0, 0]`)
- `padding`: `integer` that determines how much space should be between the checkbox's border and the fill. (Default: `2`)
- `checked`: `bool` that determines the default state of the checkbox. This only sets the initial state, the current state is tracked seperately.  

`checkboxes_check_click`  
Determines if the mouse was clicked in a checkbox by waiting for a mouse click then iterating over each checkbox and checking if the mouse is inside of the checkbox's rectange (`[x, y, w, h]`). Inverts the value of `checked` if the checkbox was clicked.  

`def set_checkbox(id:, checked:)`  

`def checkbox_value(id:)`  

`def remove_checkbox(id:)`  

`def clear_checkboxes`  
set `$gtk.args.state.sui_checkboxes` to `nil`.