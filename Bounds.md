Bound is a smallest rectangle that containing the associated shape.
It is usually used to accelerate the geometric computing such like
containing point test or interaction test.

### Properties
* `target`: Shape - Which shape is this bounds linked to.
* `x1`: number - The x coordinate of this bound's left edge.
* `y1`: number - The y coordinate of this bound's top edge.
* `x2`: number - The x coordinate of this bound's right edge.
* `y2`: number - The y coordinate of this bound's bottom edge.
* `isEmpty`: bool - `true` when width and height of this bound are both 0.
* `point1`: Vector - Left top corner of this bound.
* `point2`: Vector - Right bottom corner of this bound.
* `strokeStyle`: style - What color is the border of this bound.
* `fillStyle`: style - What color is this bound filled with.
* `dashOffset`: number - Change this will make the dashed border has a flow effect.

### Methods

* `containsPoint`: bool - Calculate whether a point is in this bound.
* `clear`: null - Clear this bound. Often used to recalculate.
* `expandByPoint` - Expand this bound to contain the given point.
* `expandByCircle` - Expand this point to contain the given circle (not only the center point).
