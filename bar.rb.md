# Methods
`bar(x:, y:, percent:, w: 100, h: 20, border: true, bar_color: [0, 0, 0], border_color[0, 0, 0], padding: 2, algin: :left)`  
Returns an `array` containing `primitive` `hashes` that compose the bar. The bar's length is scaled by `percent`.
- `x`: `integer` or `float` containing the bar's `x` origin.
- `y`: `integer` or `float` containing the bar's `y` origin.
- `percent`: `float` between `0` and `1`. The bar's length is scaled by this value.  
(Optional)  
- `w`: `integer` or `float` containing the bar's width in pixels. (Default: `100`)
- `h`: `integer` or `float` containing the bar's height in pixels. (Default: `20`)
- `border`: `bool` that determines if the bar should have a border. (Default: `true`)
- `bar_color`: `array` of `[r, g, b]` containing the bar's color. (Default: `[0, 0, 0]`)
- `border_color`: `array` of `[r, g, b]` containing the border's color. Unused if `border` is `false`. (Default: `[0, 0, 0]`)
- `padding`: `integer` that determines how much space should be between the border and the bar. Unused if `border` is `false`. (Default: `2`)
- `align`: `symbol` that determines the alignment of the bar inside the border. Accepted values are `:left`, `:center`, `:right`. (Default: `:left`)

# Additional Methods
The following methods have the same functionality and keywords as `bar` excluding `align`. They are called by `bar` to return the correctly aligned result.  

`bar_left`  
Returns a left aligned bar.  

`bar_center`  
Returns a centered bar.

`bar_right`  
Returns a right aligned bar.