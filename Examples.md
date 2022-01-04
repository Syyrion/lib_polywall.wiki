**A catalog of common layer and wall setups.**

- [Creating a New PolyWall Instance](#creating-a-new-polywall-instance)
- [Creating and Indexing Layers](#creating-and-indexing-layers)
- [Configuring Layers](#configuring-layers)
- [Creating Layers *Fast*](#creating-layers-fast)
- [Regularized Walls](#regularized-walls)
- [Proportionalized Walls](#proportionalized-walls)
- [Creating Walls](#creating-walls)
- [Overriding `cWall()`](#overriding-cwall)
- [Why are there 9 Animation Functions?](#why-are-there-9-animation-functions)
- [Freezing Parameters](#freezing-parameters)
- [Fake Polygons](#fake-polygons)
- [Defining Parameters](#defining-parameters)
- [The SPL Effect](#the-spl-effect)

# Creating a New PolyWall Instance

Create a new instance of PolyWall and assign it to a variable.
```lua
PW = PolyWall:new()
```
> The rest of the examples in this page will use the variable `PW`.

> The code in one example does not necessarily have any relation to the previous example or any other example.

# Creating and Indexing Layers

Add a layer with index 0 to the root layer (`PW`).
```lua
PW:add(0)
```
Index layer 0.
```lua
PW[0]
-- OR
PW.L[0] -- Not recommended
```
Add a layer with index 1 to layer 0 (the one we just created).
```lua
PW[0]:add(1)
```
Index layer 0, 1.
```lua
PW[0][1]
```

# Configuring Layers

Set root layer speed to 30.
```lua
PW.speed:set(30)
```
Set the color of all verticies of layer 0 to red.
```lua
PW[2].vertex:chset(255, 0, 0, 255)
```

Set the cartesian transformation of vertex 0 of layer 4.
```lua
PW[4].vertex[0].pol:set(function(x, y) return x * 0.5, y * 0.5 end)
```

Get the alpha channel of vertex 2 of layer 2, -1.
```lua
PW[2][-1].vertex[2].ch.a:get()
```

# Creating Layers *Fast*

Recursively create layers using the template function.
```lua
PW:template(0, 2)
PW:template(1, 3)
PW:template(2, 4)
```
This creates 2 layers on the root layer. Then it creates 3 layers on each of those 2 layers for a total of 6 new layers. Then on each of those 6 layers, 4 new layers are created for a total of 24 new layers.

**Resulting structure:**

<p align="center">    
    <img src="images/recursiveexample.png">
</p>

# Regularized Walls

Set up a regular hexagon on the root layer.
```lua
PW:template(0, 6)
PW:regularize(0, 6)
```
Set up regular triangles on all sublayers 2 layers down from the root layer with an angle offset of -0.25 radians
```lua
PW:template(2, 3)
PW:regularize(2, 3, -0.25)
```

# Proportionalized Walls

Set up an irregular pentagon on layer 2 with one side's arc length half as long as the others and an angle offset of 0.5 radians. 
```lua
PW[2]:template(0, 5)
PW[2]:proportionalize(0, 0.5, 2, 2, 2, 2, 1) -- Ratio of 2:2:2:2:1
```

# Creating Walls

Create a standard wall on layer 2
```lua
PW[2]:sWall()
```

Create a non-solid wall on every layer 2 layers down from layer 3.
```lua
PW[3]:nWall(2)
```

# Overriding `cWall()`

Overriding the default `cWall()` function will change it's behavior in all patterns that use it. This is desireable if you want to use PolyWalls with normal pattern functions without having to rewrite all of the functions.

Create a new `cWall()` function at the initialization of a level script to override it's functionality.
> Remember to use `t_eval()` for non-timeline functions.
```lua
function cWall(side)
    t_eval([[
        PW[%d]:sWall()
    ]]:format(side % l_getSides()))
end
```
> PolyWall has no "sides" system like the previous version. Each "side" is it's own layer that must be indexed to create walls on specific sides.  
> 
> To prevent indexing out of bounds and restore the cyclic nature of side indicies, use a modulo operator (`%`) with the corresponding correct side count.

# Why are there 9 Animation Functions?

The 9 animation functions: `advance`, `step`, `move`, `tint`, `fill`, `shade`, `arrange`, `update`, and `draw`, are used to provide finer control over wall animations.

* `advance`  
  Internally advances the position of walls based on speed and direction but does not visually update them.

* `step`  
  Visually updates walls to their calculated positions based on position, thickness, angles, and limits.

* `move`  
  Does both `advance` and `step` one after another.

* `tint`  
  Internally changes the color of walls but does not visually update them.

* `fill`  
  Visually updates wall colors.

* `shade`  
  Does both `fill` and `shade` one after another.

* `arrange`  
  Union of `advance` and `tint`. This performs an internal update but keeps everything looking visually the same.

* `update`  
  Union of `step` and `fill`. Performs an update on all wall aspects.

* `draw`  
  Union of `arrange` and `update`. Does all of the above.

Animation functions with an `<mFrametime>` argument are usually called continuously in `onUpdate` or `onInput`.

# Freezing Parameters

When a level increments, none of the walls currently around the player suddenly speed up. All walls remain at the same speed until new walls are spawned. However, PolyWall dynamically calculates its speed values which means that walls will instantly speed up the moment a level increments. To prevent this from happening, parameters can be frozen and updated manually:

```lua
function onLoad()
    -- Freeze the speed parameter to prevent dynamic updating.
    PW.speed:freeze()
end

function onIncrement()
    t_waitS(2) -- Wait until all existing walls have despawned.
    t_eval([[PW.speed:freeze()]]) -- Reset the speed parameter.
end
```

# Fake Polygons

# Defining Parameters

Defining parameters allows the library to dynamically get values by customizing the `get` functions. This is most effective when used with values that change often. For example:

Define the thickness parameter of layer 0 to the level's pulse.

```lua
PW[0].thickness:define(function()
    return l_getPulse()
end)
```


# The SPL Effect

The effect that Super Probably Level uses is free axis scaling. Instead of scaling walls along the usual x or y axis, the level scales along an axis that constantly rotates. This is achieved with transformations by rotating all walls to a certain angle, scaling like usual along the x or y axis, then rotating everything back.

Polar transfromation:
```lua
PW.vertex:polset(function(r, a, rd, _)
    -- Rotate everything backwards by <rd>.
    return r, a - rd 
end)
```

Cartesian transformation:
```lua
PW.vertex:cartset(function(x, y, rd, scl)
    -- Scale along the x axis by <scl> and rotate everything forward again by <rd>.
    return rotate2DPointAroundOrigin(rd, x * scl, y)
end)
```
> Remember that polar and cartesian transformations are only applied once each per wall vertex.

<p align="center">    
    <img src="images/spl.jpeg">
</p>