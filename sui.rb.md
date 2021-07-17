# Constants:  

`DEGREES_TO_RADIANS = Math::PI / 180`  
Multiply by this constant to convert from Degrees to Radians  

# Methods:  

`ui_update`  
Call update/check methods from other sub-modules  

`hex_to_rgb(hexstring)`  
Returns an `array` of `[r, g, b]` converted from `hexstring`
- `hexstring`: `string` containing a color's hex code, e.g. `'#coffee'`  

`randr(min, max)`  
Returns a random `integer` between (inclusive) `min` and `max`
- `min`: `integer` containing the minimum return value
- `max`: `integer` containing the maximum return value  

`guasian(mean, stddev)`  
Returns a random `point` of `[x, y]`. Generates based on a gausian distribution respecting `mean` and `stddev`  
- `mean`: `float` between `0` and `1`. Generated numbers will group around this value.  
- `stddev`: `float` between `0` and `1`. Generated number spread is scaled by this value.