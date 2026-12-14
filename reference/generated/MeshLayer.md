---
title: MeshLayer
layout: default
mcrf:
  objects:
    - MeshLayer
  diataxis: reference
  source: generated
  verified: 0.6.0
  verified_commit: ""
---

# MeshLayer

{% raw %}MeshLayer(name: str | None = None, z_index: int = 0, viewport: Viewport3D | None = None)

A layer of static 3D geometry for a Viewport3D: a terrain mesh built from a
HeightMap, plus Model3D instances placed in the world. The 3D counterpart of
TileLayer/ColorLayer: build it standalone and attach it with
Viewport3D.add_layer(layer), or let Viewport3D.add_layer(name) make one.
A layer removed from its viewport keeps its geometry and can be attached again.

Args:
    name: Layer name, used by Viewport3D.layer(name). Default: unnamed
    z_index: Draw order (lower draws first). Default: 0
    viewport: Viewport3D to attach to now (same as viewport.add_layer(layer))

Properties:
    name (str, read-only): Layer name
    z_index (int): Draw order
    visible (bool): Whether the layer is drawn
    vertex_count (int, read-only): Vertices in the terrain mesh
    mesh_count (int, read-only): Model3D instances on the layer
    viewport (Viewport3D | None): The viewport it is attached to

Example:
    ground = mcrfpy.MeshLayer(name='ground')
    ground.build_terrain(hm, y_scale=4.0)
    crate = ground.add_mesh(mcrfpy.Model3D.cube(1.0), pos=(3.0, 0.0, 4.0))
    vp.add_layer(ground)
    crate.pos = (5.0, 0.0, 4.0)
{% endraw %}

## Properties

| Property | Description |
| --- | --- |
| `chunk_count` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Chunks the terrain splits into with the current chunk_size (int, read-only). 0 with no terrain, a plane, or chunk_size 0.{% endraw %} |
| `chunk_size` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Terrain chunk size in cells per chunk side (int, default 16). build_terrain geometry is drawn as a grid of chunks so chunks outside the camera frustum can be skipped. 0 draws the whole terrain in one call (no chunks, no culling). Takes effect on the next render; the picture does not change. Negative raises ValueError, a non-int TypeError.{% endraw %} |
| `culling` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Whether terrain chunks outside the camera frustum are skipped (bool, default True). False draws every chunk. Does not affect mesh instances.{% endraw %} |
| `mesh_count` | {% raw %}Model3D instances on the layer (int, read-only).{% endraw %} |
| `name` | {% raw %}Layer name (str, read-only). Used for Viewport3D.layer(name) lookup.{% endraw %} |
| `sprite_sheet_layout` | {% raw %}How the texture divides into sprites for apply_texture_ranges (tuple \| None). None until set. Changing it does not touch the UVs already written: call apply_texture_ranges again after a layout change. Set a 2-sequence of positive ints; anything else raises (ValueError for non-positive counts or the wrong length, TypeError for non-ints). The layout must fit the texture: more columns than the texture is wide, or more rows than it is tall, raises ValueError when ranges are applied.{% endraw %} |
| `texture` | {% raw %}Sprite sheet drawn on the terrain (Texture \| None). None draws the terrain from its vertex colours. With a texture each terrain cell shows the whole sheet until apply_texture_ranges picks sprites; the texture multiplies the vertex colour. Mesh instances keep their own textures. Anything but a Texture or None raises TypeError.{% endraw %} |
| `vertex_count` | {% raw %}Vertices in the terrain mesh (int, read-only).{% endraw %} |
| `viewport` | {% raw %}The Viewport3D this layer is attached to, or None (Viewport3D \| None). Setting it moves the layer there (as viewport.add_layer(layer)); None detaches it. A layer that outlives its viewport reports None.{% endraw %} |
| `visible` | {% raw %}Whether the layer (terrain and every instance) is drawn (bool).{% endraw %} |
| `z_index` | {% raw %}Draw order (int). Lower draws first.{% endraw %} |

## Methods

### `_debug_quad_uvs() -> list[tuple[float, float, float, float]]`

{% raw %}_debug_quad_uvs() -> list[tuple[float, float, float, float]]

Diagnostic: one (u0, v0, u1, v1) UV rectangle per terrain quad, in build order. Empty when the layer has no terrain. For tests: it is how the half-texel sprite inset is verified.


Returns:
    UV rectangles actually written (the whole texture per cell before any apply_texture_ranges call)
{% endraw %}

### `add_mesh(model: Model3D, pos: tuple[float, float, float], rotation: float = 0.0, scale: float | tuple[float, float, float] = 1.0, color: Color | tuple[int, int, int] | tuple[int, int, int, int] | str | None = None, pitch: float = 0.0, roll: float = 0.0) -> MeshInstance`

{% raw %}add_mesh(model: Model3D, pos: tuple[float, float, float], rotation: float = 0.0, scale: float | tuple[float, float, float] = 1.0, color: Color | tuple[int, int, int] | tuple[int, int, int, int] | str | None = None, pitch: float = 0.0, roll: float = 0.0) -> MeshInstance

Place a Model3D instance on this layer.

Args:
    model: Model3D to draw
    pos: World position as (x, y, z)
    rotation: Yaw in degrees about the Y axis (0 faces +Z, positive turns toward +X)
    scale: Uniform scale (float) or per-axis (sx, sy, sz); every factor > 0
    color: Colour multiplied into this instance's vertex colour; None draws the model as it is
    pitch: Nose-up tilt in degrees (about the instance's own X axis)
    roll: Right-side-down tilt in degrees (about its own Z axis). Orientation is T * Ry(rotation) * Rx(-pitch) * Rz(roll) * S

Returns:
    MeshInstance handle: move, recolour, hide or remove the instance through it

Note:
    The handle is a small object holding (layer, id); keep handle.id instead if you place many props and only touch a few later (layer.mesh(id) gets a handle back).
{% endraw %}

### `apply_terrain_colors(r_map: HeightMap, g_map: HeightMap, b_map: HeightMap) -> None`

{% raw %}apply_terrain_colors(r_map: HeightMap, g_map: HeightMap, b_map: HeightMap) -> None

Colour the terrain per vertex: each HeightMap gives one channel (0-1).

Args:
    r_map: Red channel
    g_map: Green channel
    b_map: Blue channel

Raises:
    ValueError: the layer has no terrain, or a map's size differs from the terrain's heightmap
{% endraw %}

### `apply_texture_ranges(ranges: list[tuple[float, float, int]]) -> None`

{% raw %}apply_texture_ranges(ranges: list[tuple[float, float, int]]) -> None

Pick each terrain cell's sprite from the layer's texture by height: a cell whose mean corner height (the HeightMap values, before y_scale) lies in a range's [min_height, max_height] shows that range's sprite_index; the first matching range wins.

Args:
    ranges: List of (min_height, max_height, sprite_index); the index counts row by row through the sprite_sheet_layout grid

Raises:
    ValueError: no sprite_sheet_layout set, no texture set, no terrain (build_terrain first), an empty list, a range with a non-finite height or min_height > max_height, a sprite_index outside the layout, a tuple not of length 3, a terrain cell that no range covers (nothing is changed), a layout finer than the texture, or a layout with more sprites than a sprite index can address

Raises:
    TypeError: ranges is not a sequence of tuples, or an entry has the wrong types

Note:
    Set texture and sprite_sheet_layout first: the sprites are inset by half a texel of the texture's size so a cell never samples its neighbour. The UVs are written now: changing the layout or the texture afterwards leaves them stale, so call apply_texture_ranges again after either changes.
{% endraw %}

### `build_terrain(heightmap: HeightMap, y_scale: float = 1.0, cell_size: float = 1.0) -> int`

{% raw %}build_terrain(heightmap: HeightMap, y_scale: float = 1.0, cell_size: float = 1.0) -> int

Replace this layer's terrain mesh with one built from a HeightMap: one vertex per heightmap cell at (x * cell_size, height * y_scale, z * cell_size).

Args:
    heightmap: HeightMap of at least 2x2 cells
    y_scale: Vertical exaggeration factor
    cell_size: World-space size of each grid cell (> 0)

Returns:
    Number of vertices in the generated mesh (also vertex_count)

Raises:
    ValueError: heightmap smaller than 2x2, or a non-finite / non-positive size
{% endraw %}

### `clear_meshes() -> None`

{% raw %}clear_meshes() -> None

Remove every mesh instance from this layer. Every MeshInstance handle and id for them becomes invalid; the terrain is kept.

{% endraw %}

### `mesh(id: int, /) -> MeshInstance`

{% raw %}mesh(id: int, /) -> MeshInstance

A handle for the instance with this id (MeshInstance.id).

Args:
    id: Id of an instance on this layer

Returns:
    MeshInstance handle

Raises:
    ValueError: no instance on this layer has that id (never added, removed, or cleared)
{% endraw %}

### `place_blocking_auto(model: Model3D, pos: tuple[float, float, float], rotation: float = 0.0, scale: float | tuple[float, float, float] = 1.0, walkable: bool = False, transparent: bool = False) -> tuple[tuple[int, int], tuple[int, int]]`

{% raw %}place_blocking_auto(model: Model3D, pos: tuple[float, float, float], rotation: float = 0.0, scale: float | tuple[float, float, float] = 1.0, walkable: bool = False, transparent: bool = False) -> tuple[tuple[int, int], tuple[int, int]]

Mark the navigation cells under a model placed as add_mesh places it: the model's bounds, scaled, turned by rotation and moved to pos, seen from above. Every cell they overlap gets walkable and transparent.

Args:
    model: Model3D whose bounds give the footprint
    pos: World position as (x, y, z), as given to add_mesh
    rotation: Yaw in degrees, as given to add_mesh
    scale: Uniform scale (float) or per-axis (sx, sy, sz); every factor > 0
    walkable: Walkability given to the cells
    transparent: Transparency given to the cells

Returns:
    (grid_pos, footprint) of the cells marked, as Viewport3D.place_blocking takes them: place_blocking(*rect, walkable=True, transparent=True) reopens those cells (including any that were blocked before)

Raises:
    ValueError: the footprint lies wholly outside the grid

Raises:
    RuntimeError: the layer is not attached to a Viewport3D, or it has no grid_size

Note:
    Cell (x, z) covers world [x, x + 1) * cell_size on each axis. The part of a footprint past the grid's edge is left out of the result.
{% endraw %}
