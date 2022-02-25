**The MockPlayer Class is an extension class of the PolyWall class but is more advanced than other extensions.**

# The MockPlayer Class

MockPlayers are non-solid fake players that can be customized and transformed. The MockPlayer class is an extension class, similar to the parameter classes, but is much more advanced and behaves in a similar way to the PolyWall class as it contains its own layer system. However, the MockPlayer class has no ability to create or destroy these layers as that is only reserved for the PolyWall class. In practice, the PolyWall class ensures that the layer system of its MockPlayer extension is exactly the same as itself. This layer system is used so that MockPlayer functions can also be recursive.

## Special Objects

* `MockPlayer[i][j] ... [k][l]`
  * Directly indexing a layer with a number returns the corresponding MockPlayer sublayer. If there is no sublayer, indexing returns `nil`. This can be chained repeatedly to access any MockPlayer layer from the current layer.

* `MockPlayer.L`
  * A table of all sublayers of the current layer. This isn't usually used in practice since directy indexing a MockPlayer class with a number returns the corrsponding sublayer.
  
* `MockPlayer.W`
  * A table of all MockPlayers contained in the current layer. Every MockPlayer has a unique table as a key and a primitive layer as its value.
> This is very similar to how the PolyWall class stores its walls.

## Parameters

* `MockPlayer.angle`
  * The MockPlayer angle.
  * This is a [Discrete Numeric](PolyWall) class.
  * Its default value is defined by the actual player angle.
* `MockPlayer.offset`
  * The MockPlayer angle offset.
  * This is a [Discrete Numeric](PolyWall) class.
  * Its default value is 0.
* `MockPlayer.distance`
  * The distance from the center to the tip of the MockPlayer triangle.
  * This is a [Discrete Numeric](PolyWall) class.
  * Its default value is defined by the distance from the center to the tip of the actual player.
* `MockPlayer.height`
  * Height of the MockPlayer triangle.
  * This is a [Discrete Numeric](PolyWall) class.
  * Its default value is defined by the actual player height.
* `MockPlayer.width`
  * With of the MockPlayer triangle.
  * This is a [Discrete Numeric](PolyWall) class.
  * Its default value is defined by the actual player width.
* `MockPlayer.vertex`
  * This is a [Quad Vertex](PolyWall) class.
> **IMPORTANT**: Vertex 3 of this class is unused by the MockPlayer class as a MockPlayer is always a triangle and thus does not need the information of all 4 verticies of the QuadVertex class.

> **IMPORTANT**: The MockPlayer vertex class inherits its values from the PolyWall class that it extends, NOT the previous MockPlayer layer
* `MockPlayer.accurate`
  * Cuts out some calculations for positioning the MockPlayer when false. Usually the MockPlayer is rather small and small inaccuracies in its shape are unnoticable.
  * This is a [Discrete Boolean](PolyWall) class.
  * Its default value is false.

## Functions

> Recursive functions are marked with an asterisk (*). For more details on how they work visit [PolyWall](PolyWall).

* `MockPlayer:construct(parent, a0, ofs, d, h, w, r, g, b, a, pol, cart, col, acc)`  
  Creates the most primitive layer object. In practice, this is only used by MockPlayers which don't need all features of an actual layer. This object lacks the ability to create new layers.  

  **Parameter Initializations**  
  
  The arguments of this function are used to initialize the parameter classes with certain values and are listed below:
  |Name| Parameter
  |-|-
  | `<parent>` | The object from which the new `vertex` class will inherit from.
  | `<a0>` | `angle`
  | `<ofs>` | `offset`
  | `<d>` | `distance`
  | `<h>` | `height`
  | `<w>` | `width`
  | `<r>` | Red channel (all verticies)
  | `<g>` | Green channel (all verticies)
  | `<b>` | Blue channel (all verticies)
  | `<a>` | Alpha channel (all verticies)
  | `<pol>` | Polar transformation (all verticies)
  | `<cart>` | Cartesian transformation (all verticies)
  | `<col>` | Color transformation (all verticies)
  | `<acc>` | `accurate` mode

* `MockPlayer:new(...)`  
  Creates a new standalone layer. This layer is disconnected from its superclass layer but still inherits its values. In practice, it is indirectly used when the PolyWall class creates layers to ensure that the MockPlayer layer structure is identical to itself. It's arguments are exactly the same as `MockPlayer:construct`.

* `MockPlayer:create(depth, ...)` *  
  Creates a MockPlayer.

* `MockPlayer:wremove(key)`  
  Removes a MockPlayer with key `<key>`.  
  **Legacy Name:** `rmWall`

* `MockPlayer:wxremove(depth)` *  
  Removes all MockPlayers.  
  **Legacy Name:** `rrmWall`

* `MockPlayer:step(depth, mFocus, ...)` *  
  Updates the location of MockPlayers. If `<mFocus>` is true, MockPlayers will be shrunk accordingly. Any arguments provided in the variadic (`...`) are sent to the transformation functions. Note that all transformations recieve the same arguments.

* `MockPlayer:tint(depth, r, g, b, a)` *  
  Changes the color values of all verticies of all MockPlayers to `<r>`, `<g>`, `<b>`, and `<a>`. Does not update wall colors.

* `MockPlayer:fill(depth, ...)` *  
  Updates MockPlayer colors. Any `color` transformations are also applied. Any arguments provided in the variadic (`...`) are sent to the transformation functions. Note that all transformations recieve the same arguments.

* `MockPlayer:shade(depth, r, g, b, a, ...)` *  
  Union of `tint` and `fill`.

* `MockPlayer:draw(depth, mFocus, r, g, b, a, ...)` *  
  Union of `step` and `shade`.