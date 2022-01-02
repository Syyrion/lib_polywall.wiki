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
* `MockPlayer.accurate`
  * Cuts out some calculations for positioning the MockPlayer when false. Usually the MockPlayer is rather small and small inaccuracies in its shape are unnoticable.
  * This is a [Discrete Boolean](PolyWall) class.
  * Its default value is false.

## Functions

* `MockPlayer:construct()`
* `MockPlayer:new()`
* `MockPlayer:create()`
* `MockPlayer:rmWall()`
* `MockPlayer:rrmWall()`
* `MockPlayer:step()`
* `MockPlayer:tint()`
* `MockPlayer:fill()`
* `MockPlayer:shade()`
* `MockPlayer:draw()`