**A description of every function and parameter of the PolyWall class and all of its extension classes.**

- [The Discrete Class](#the-discrete-class)
- [The Channel Class](#the-channel-class)
  - [Parameters](#parameters)
  - [Functions](#functions)
- [The Discrete Vertex Class](#the-discrete-vertex-class)
  - [Parameters](#parameters-1)
  - [Functions](#functions-1)
- [The Quad Vertex Class](#the-quad-vertex-class)
  - [Parameters](#parameters-2)
  - [Functions](#functions-2)
    - [Color Channel Management](#color-channel-management)
    - [Polar Transformation Management](#polar-transformation-management)
    - [Cartesian Transformation Management](#cartesian-transformation-management)
    - [Color Transformation Management](#color-transformation-management)
- [The Dual Limit Class](#the-dual-limit-class)
  - [Parameters](#parameters-3)
  - [Functions](#functions-3)
- [The Dual Angle Class](#the-dual-angle-class)
  - [Parameters](#parameters-4)
  - [Functions](#functions-4)
- [The PolyWall Class](#the-polywall-class)
  - [Special Objects](#special-objects)
  - [Parameters](#parameters-5)
  - [Functions](#functions-5)
    - [Layer Creation and Deletion](#layer-creation-and-deletion)
    - [Wall Creation and Deletion](#wall-creation-and-deletion)
    - [Layer Organization and Arrangement](#layer-organization-and-arrangement)
    - [Wall Movement and Animation](#wall-movement-and-animation)

# The Discrete Class
  The Discrete class is the most primitive extension class and only manages a single value of a specific type. (Common types are Numeric, Function, and Boolean.) All discrete parameters such as thickness, position, etc. have been given their own class instances which allows them to inherit values from other instances. Each of these discrete classes has five functions.

* `Discrete:set(val)`  
  Sets the value of class to `<val>`. Setting `<val>` to `nil` or an invalid type will cause the class value to be cleared.

* `Discrete:get()`  
  Gets the class value. If the class has no value, the function will return the superclass value.

* `Discrete:rawget()`  
  Gets the raw class value. Ignores inheritance.

* `Discrete:define(fn)`  
  Defines a class's value to be a function. This function will be called every time the value needs to be assessed. The function provided cannot have any arguments and must always return one and only one value that is of the same type of the class (i.e. if the class is a Discrete Numeric class, the function must return one number).

* `Discrete:freeze()`  
  Sets the value of the class to be it's closest inherited value. This function is equivalent to running:
    ```lua
    Discrete:set(nil)
    Discrete:set(Discrete:get())
    ```

---
# The Channel Class

The Channel class contains four [Discrete Numeric](#the-discrete-class) classes, one for each color channel. It also provides some functions to modify those four Discrete classes simultaneously.

## Parameters
These four channels are [Discrete Numeric](#the-discrete-class) classes.

* `Channel.r`
  * The red (`r`) channel.
  * Its default value is defined by the red channel of the level's main color.

* `Channel.g`
  * The green (`g`) channel.
  * Its default value is defined by the green channel of the level's main color.

* `Channel.b`
  * The blue (`b`) channel.
  * Its default value is defined by the blue channel of the level's main color.

* `Channel.a`
  * The alpha (`a`) channel.
  * Its default value is defined by the alpha channel of the level's main color.


## Functions

* `Channel:set(r, g, b, a)`  
  Sets the `r`, `g`, `b`, and `a` channels to `<r>`, `<g>`, `<b>`, and `<a>`, respectively.

* `Channel:sethsv(h, s, v)`  
  Sets the `r`, `g`, and `b` channels according to the hue, saturation, and value of `<h>`, `<s>`, and `<v>`. The alpha channel is ignored.

* `Channel:get()`  
  Returns the values of the `r`, `g`, `b`, and `a` channels in that order.

* `Channel:rawget()`  
  Same as above but ignores inheritance.

* `Channel:define(rfn, gfn, bfn, afn)`  
  Defines the `r`, `g`, `b`, and `a` channels to the functions `<rfn>`, `<gfn>`, `<bfn>`, and `<afn>`, respectively.

* `Channel:freeze()`  
  Sets the `r`, `g`, `b`, and `a` channels to their closest inherited values.

---
# The Discrete Vertex Class
The Discrete Vertex class is mostly just a wrapper class that packages three transformation functions and a color channel class together.

## Parameters

* `DiscreteVertex.ch`
  * This is a [Channel](#the-channel-class) class.
* `DiscreteVertex.pol`
  * The polar transformation parameter.
  * This is a [Discrete Function](#the-discrete-class) class.
  * Its default value is the function:
    ```lua
    function (r, a) return r, a end
    ```
* `DiscreteVertex.cart`
  * The cartesian transformation parameter.
  * This is a [Discrete Function](#the-discrete-class) class.
  * Its default value is the function:
    ```lua
    function (x, y) return x, y end
    ```
* `DiscreteVertex.col`
  * The color transformation parameter.
  * This is a [Discrete Function](#the-discrete-class) class.
  * Its default value is the function:
    ```lua
    function (r, g, b, a) return r, g, b, a end
    ```

## Functions

* `DiscreteVertex:result(...)`  
  Returns the `r`, `g`, `b`, and `a` channels of the channel parameter with the color transformation applied. Any arguments passed to the variadic are passed to the color transformation function starting at the 5th parameter.

> For more on transformation functions, visit [Transformations](Transformations).

---
# The Quad Vertex Class

## Parameters

These four verticies are [DiscreteVertex](#the-discrete-vertex-class) classes.

* `QuadVertex[0]`
* `QuadVertex[1]`
* `QuadVertex[2]`
* `QuadVertex[3]`

## Functions

### Color Channel Management

* `QuadVertex:chset(r, g, b, a)`  
  Sets all channels of all 4 verticies to `<r>`, `<g>`, `<b>`, and `<a>`.

* `QuadVertex:chsethsv(h, s, v)`  
  Sets all channels of all 4 verticies to the hue, saturation, and value of `<h>`, `<s>`, and `<v>`. Alpha channels are ignored.

* `QuadVertex:chget()`  
  Returns 16 values: the `r`, `g`, `b`, and `a` channel values of vertex 0, then 1, then 2, and finally 3.

* `QuadVertex:chrawget()`  
  Same as above but ignores inheritance.

* `QuadVertex:chdefine(rfn, gfn, bfn, afn)`  
  Defines all channels of all 4 verticies to the functions `<rfn>`, `<gfn>`, `<bfn>`, and `<afn>`.
  
* `QuadVertex:chfreeze()`  
  Sets all channels of all 4 verticies to their closest inherited values.

* `QuadVertex:chresult(...)`  
  Returns 16 values: the `r`, `g`, `b`, and `a` channel values of vertex 0, then 1, then 2, and finally 3, with respective color transformations applied. Arguments passed to the variadic (`...`) will be passed to each of the transformations starting at the 5th argument.

### Polar Transformation Management

* `QuadVertex:polset(pol)`  
  Sets the polar transformation of all 4 verticies to `<pol>`.

* `QuadVertex:polget()`  
  Returns the polar transformations of verticies 0, 1, 2, and 3 in that order.

* `QuadVertex:polrawget()`  
  Same as above but ignores inheritance.

* `QuadVertex:poldefine(fn)`  
  Defines the polar transformation function of all 4 verticies to the function `<fn>`.

* `QuadVertex:polfreeze()`  
  Sets the polar transformation of all 4 verticies to the closest inherited value.

### Cartesian Transformation Management

* `QuadVertex:cartset(cart)`  
  Sets the cartesian transformation of all 4 verticies to `<cart>`.

* `QuadVertex:cartget()`  
  Returns the cartesian transformations of verticies 0, 1, 2, and 3 in that order.

* `QuadVertex:cartrawget()`  
  Same as above but ignores inheritance.

* `QuadVertex:cartdefine(fn)`  
  Defines the cartesian transformation function of all 4 verticies to the function `<fn>`.

* `QuadVertex:cartfreeze()`  
  Sets the cartesian transformation of all 4 verticies to the closest inherited value.

### Color Transformation Management

* `QuadVertex:colset(col)`  
  Sets the color transformation of all 4 verticies to `<col>`.

* `QuadVertex:colget()`  
  Returns the color transformations of verticies 0, 1, 2, and 3 in that order.

* `QuadVertex:colrawget()`  
  Same as above but ignores inheritance.

* `QuadVertex:coldefine(fn)`  
  Defines the color transformation function of all 4 verticies to the function `<fn>`.

* `QuadVertex:colfreeze()`  
  Sets the color transformation of all 4 verticies to the closest inherited value.

---
# The Dual Limit Class

Limits determine the radial range where walls can appear. Walls always start at the `origin` limit (unless otherwise specified) and move towards the `extent` limit. If a wall's thickness or position causes it to exceed its limits, it is culled by those limits.

## Parameters
These two parameters are [Discrete Numeric](#the-discrete-class) classes.  

* `DualLimit.origin`
  * Its default value is 1600.

* `DualLimit.extent`
  * Its default value is defined by the radius of the center polygon.

## Functions

* `DualLimit:set(lim0, lim1)`  
  Sets the `origin` limit to `<lim0>` and the `extent` limit to `<lim1>`.

* `DualLimit:get()`  
Returns the `origin` limit and the `extent` limit in that order.

* `DualLimit:rawget()`  
  Same as above but ignores inheritance.

* `DualLimit:define(lim0fn, lim1fn)`  
  Defines the `origin` limit to the function `<lim0fn>` and the `extent` limit to the function `<lim1fn>`.

* `DualLimit:freeze()`  
  Sets the `origin` limit and `extent` limit to their closest inherited values.

* `DualLimit:swap()`  
Swaps the values of each limit. This causes the direction of walls to reverse.
> **WARNING**: Swapping does not swap parameter definition functions. Parameters that are defined by a function are unaffected by swapping. This will be addressed in a future update.

* `DualLimit:order()`  
Returns both limits in order from smaller to larger.

* `DualLimit:dir()`  
Returns 1 if the `origin` limit is greater than or equal to the `extent` limit, -1 otherwise.

---
# The Dual Angle Class

Angles determine the shape of walls. There are two, one for the left side and one for the right side of the wall. The `origin` angle governs the radial axis of verticies 0 and 3 while the `extent` angle governs the radial axis of verticies 1 and 2. Both angles can be offset by the `offset` parameter.

## Parameters
These three parameters are [Discrete Numeric](#the-discrete-class) classes.  
They all have default values of 0.

* `DualAngle.origin`
* `DualAngle.extent`
* `DualAngle.offset`

## Functions

* `DualAngle:set(a0, a1, ofs)`  
  Sets the `origin` angle, `extent` angle, and `offset` parameters to `<a0>`, `<a1>`, and `<ofs>`, respectively.

* `DualAngle:get()`  
  Returns the `origin` angle, `extent` angle, and `offset` in that order.

* `DualAngle:rawget()`  
  Same as above but ignores inheritance.

* `DualAngle:define(a0fn, a1fn, ofsfn)`  
  Defines the `origin` angle, `extent` angle, and `offset` to the functions `<a0fn>`, `<a1fn>`, and `<ofsfn>`, respectively.

* `DualAngle:freeze()`  
  Sets the `origin` angle, `extent` angle, and `offset` to their closest inherited values.

* `DualAngle:result()`  
  Returns two angles, the result of the `origin` angle plus the `offset` and the `extent` angle plus the `offset`.

---

# The PolyWall Class

The PolyWall class contains functions that operate directly on layers. They are mainly used to create, destroy, and organize layers and walls. The class also facilitates the movement and animation of walls.

## Special Objects
* `PolyWall[i][j] ... [k][l]`
  * Directly indexing a layer with a number returns the corresponding sublayer. If there is no sublayer, indexing returns `nil`. This can be chained repeatedly to access any layer from the current layer.

* `PolyWall.L`  
  * A table of all sublayers of the current layer. This isn't usually used in practice since directy indexing a PolyWall class with a number returns the corrsponding sublayer.

* `PolyWall.W`
  * A table of all walls contained in the current layer. Every wall has a unique table as a key and a primitive layer as its value.
> For more on wall keys, visit [Walls](Walls)

* `PolyWall.P`
  * This is a [MockPlayer](MockPlayer) class.

## Parameters

* `PolyWall.thickness`
  * This is a [Discrete Numeric](#the-discrete-class) class.
  * Its default value is `THICKNESS` or 40.  

* `PolyWall.speed`
  * This is a [Discrete Numeric](#the-discrete-class) class.
  * Its default value is defined by the level's current speed and difficulty multipliers.
  
* `PolyWall.position`
  * This is a [Discrete Numeric](#the-discrete-class) class
  * Unlike other parameters, position does not inherit its value from the superclass layer but the current layer's origin limit value. For example, if the current layer's origin limit is 1600 (the default) then position will inherit the value of 1600.

* `PolyWall.vertex`
  * This is a [Quad Vertex](#the-quad-vertex-class) class.

* `PolyWall.angle`
  * This is a [Dual Angle](#the-dual-angle-class) class.

* `PolyWall.limit`
  * This is a [Dual Limit](#the-dual-limit-class) class.

## Functions

>**A note about recursive functions**: Many of the functions below are recursive. This is indicated by their first argument being the `<depth>` value. This value specifies how many layers deep the function should be run relative to the current layer. For example, if the depth is `2` then the function operation will performed on every layer two layers down from the current layer. Layers in between are unaffected with the exception of `PolyWall:sort(depth, descending)`. An asterisk (*) indicates functions which are recursive.

### Layer Creation and Deletion

* `PolyWall:construct(th, sp, p, r, g, b, a, pol, cart, col, a0, a1, ofs, lim0, lim1)`  
  Creates the most primitive layer object. In practice, this is only used by walls which don't need all features of an actual layer. This object lacks the ability to create new layers and does not contain a MockPlayer extension class.  

  **Parameter Initializations**  
  
  The arguments of this function are used to initialize the parameter classes with certain values and are listed below:
  |Name| Parameter
  |-|-
  | `<th>` | `thickness`
  | `<sp>` | `speed`
  | `<p>` | `position`
  | `<r>` | Red channel (all verticies)
  | `<g>` | Green channel (all verticies)
  | `<b>` | Blue channel (all verticies)
  | `<a>` | Alpha channel (all verticies)
  | `<pol>` | Polar transformation (all verticies)
  | `<cart>` | Cartesian transformation (all verticies)
  | `<col>` | Color transformation (all verticies)
  | `<a0>` | `origin` angle
  | `<a1>` | `extent` angle
  | `<ofs>` | `offset` angle
  | `<lim0>` | `origin` limit
  | `<lim1>` | `extent` limit

> Note that the arguments of this function are commonly repeated amongst other functions that involve the creation of something where values may need to be initialized. This will be indicated by a dagger symbol (†). If such a function has a variadic (`...`), all of these parameters are copied over exactly in this order to the variadic. Otherwise, these parameters will be listed with the same names.

* `PolyWall:new(...)` †  
  Creates a new standalone layer. This layer is disconnected from its superclass layer but still inherits its values. In practice, this function is only used once to create a root layer for other layers to branch off of.

* `PolyWall:add(n, ...)` †  
  Creates a new layer with numerical index `<n>` and links it to the current layer.

* `PolyWall:radd(depth, n, ...)` * †  
  Same as `add` but acts recursively.

* `PolyWall:remove(n)`  
  Removes layer `<n>` of the current layer. All sublayers and walls are also destroyed.  
  **Legacy Name:** `rmLayer`

* `PolyWall:rremove(depth, n)`  
  Similar to `remove` but acts recursively.

* `PolyWall:xremove(depth)` *  
  Removes all layers.  
  **Legacy Name:** `rrmLayer`

### Wall Creation and Deletion

* `PolyWall:wremove(key)`  
  Removes a wall of the current layer with key `<key>`.  
  **Legacy Name:** `rmWall`

* `PolyWall:wxremove(depth)` *  
  Removes all walls.  
  **Legacy Name:** `rrmWall`

* `PolyWall:wall(depth, t, ...)` * †  
  Creates walls. The mode `<t>` can be one of three strings `'s'`, `'n'`, or `'d'` indicating the type of wall to be spawned. If depth is zero, returns the key of the created wall.

* `PolyWall:sWall(depth, ...)` * †  
  Creates a standard wall. If depth is zero, returns the key of the created wall.

* `PolyWall:nWall(depth, ...)` * †  
  Creates a non-solid wall. If depth is zero, returns the key of the created wall.

* `PolyWall:dWall(depth, ...)` * †  
  Creates a deadly wall. If depth is zero, returns the key of the created wall.
> For more on wall keys, visit [Walls](Walls)

* `PolyWall:pivotCap(depth, r, g, b, a, pol, cart, col, a0, a1, ofs)` * †  
  Creates a non-solid imitation of a section of the center polygon cap.

* `PolyWall:pivotBorder(depth, r, g, b, a, pol, cart, col, a0, a1, ofs)` * †  
  Creates a non-solid imitation of a section of the center polygon border.

* `PolyWall:hasWalls(depth)` *  
  Returns true if any layer `<depth>` layers down has one or more walls.

### Layer Organization and Arrangement

* `PolyWall:template(depth, n, ...)` *  
  Creates `<n>` layers with indicies `0, 1, ... , n - 2, n - 1`.

* `PolyWall:regularize(depth, shape, ofs)` *  
  Modifies the `origin` and `extent` angles of the layers `0, 1, ... , shape - 2, shape - 1` such that they take the shape of a regular polygon with angle offset `<ofs>`. Any layers that aren't included in the sequence are ignored. The `<shape>` parameter must be a valid side count, otherwise it will default to the level's current side count.

* `PolyWall:distribute(depth, shape, ofs)` *  
  Modifies the `offset` angles of the layers `0, 1, ... , shape - 2, shape - 1` such that they are evenly distributed from 0 to 2π with angle offset `<ofs>`.

* `PolyWall:proportionalize(depth, ofs, ...)` *  
  Modifies the `origin` and `extent` angles of layers in proportion to a ratio provided in the variadic (`...`) with angle offset `<ofs>`. The range of layers affected is `0, 1, ... , #{...} - 2, #{...} - 1`. (`#{...}` symbolizes the length of the ratio). The sum of all numbers in the ratio must be greater than zero but individual numbers in the ratio can equal zero. (They'll just have an arc length of zero making them invisible.)

### Wall Movement and Animation

* `PolyWall:advance(depth, mFrameTime)` *  
  Advances the `position` of all walls according to `speed` and direction. Does not update wall positions.

* `PolyWall:step(depth, ...)` *  
  Updates all wall positions according to `position`, `thickness`, and direction. Any polar and cartesian transformation functions are also applied. Any arguments provided in the variadic (`...`) are sent to the transformation functions. Note that all transformations recieve the same arguments.

* `PolyWall:move(depth, mFrameTime, ...)` *  
  Union of `advance` and `step`.

* `PolyWall:tint(depth, r, g, b, a)` *  
  Changes the color values of all verticies of all walls to `<r>`, `<g>`, `<b>`, and `<a>`. Does not update wall colors.

* `PolyWall:fill(depth, ...)` *  
  Updates wall colors. Any `color` transformations are also applied. Any arguments provided in the variadic (`...`) are sent to the transformation functions. Note that all transformations recieve the same arguments.

* `PolyWall:shade(depth, r, g, b, a, ...)` *  
  Union of `tint` and `fill`.

* `PolyWall:arrange(depth, mFrameTime, r, g, b, a)` *  
  Union of `advance` and `tint`.

* `PolyWall:update(depth, ...)` *  
  Union of `step` and `fill`.

* `PolyWall:draw(depth, mFrameTime, r, g, b, a, ...)` *  
  Union of `arrange` and `update`. Any arguments provided in the variadic (`...`) are sent to the transformation functions. Note that all transformations recieve the same arguments.

> For more on how to pass arguments to transformation functions, visit [Transformations](Transformations).

* `PolyWall:sort(depth, descending)` *  
  Sorts wall CW handles such that lower numbered handles are moved to lower layers and higher numbered handles to higher layers. The order can be reversed by setting the `<decending>` parameter to true. Enables wall layering based on layer indicies. Only affects currently existing walls so this function should be run regularly to maintain proper layering. (However, do not run this function too frequently as it is very computationally expensive.) Layering of walls within a single layer is unstable and will very likely change. MockPlayers are also affected and will always be prioritized above walls within their own layers. Layers closer to the root layer are prioritized above deeper layers.

> **IMPORTANT**: This is the only function that affects layers in between the current layer and all layers `<depth>` layers deep.

> **WARNING**: Sorting does not update the collision state of walls so solid and non-solid walls will get shuffled around. This problem will be addressed in a future update.