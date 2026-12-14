---
title: VoxelGrid
layout: default
mcrf:
  objects:
    - VoxelGrid
  diataxis: reference
  source: generated
  verified: 0.6.0
  verified_commit: ""
---

# VoxelGrid {% include api_badge.html kind="changed" version="0.6.0" %}

{% raw %}VoxelGrid(size: tuple[int, int, int], cell_size: float = 1.0, pitch: float = 0.0, roll: float = 0.0)

A dense 3D grid of voxel material IDs with a material palette.

VoxelGrids provide volumetric storage for 3D structures like buildings,
caves, and dungeon walls. Each cell stores a uint8 material ID (0-255),
where 0 is always air.

Args:
    size: (width, height, depth) dimensions: a tuple or list of 3 positive ints. Immutable after creation.
        Each is at most 16384 and width * height * depth at most 268435456 (2**28),
        else ValueError. load() and from_bytes() apply the same limits.
    cell_size: World units per voxel: a positive finite number. Default 1.0.
    pitch: Initial nose-up tilt in degrees. Default 0.
    roll: Initial right-side-down tilt in degrees. Default 0.

Properties:
    size (tuple[int, int, int], read-only): Grid dimensions as (width, height, depth)
    width, height, depth (int, read-only): Individual dimensions
    cell_size (float, read-only): World units per voxel
    offset (tuple[float, float, float]): World-space position (x, y, z)
    rotation (float): Yaw about the Y axis in degrees (0 faces +Z, positive turns toward +X)
    pitch (float): Nose (+Z) up tilt in degrees, about the grid's own X axis
    roll (float): Right-side-down tilt in degrees, about the grid's own Z axis
    (rotation is about the offset origin: T(offset) * Ry(yaw) * Rx(-pitch) * Rz(roll))
    material_count (int, read-only): Number of defined materials

Example:
    voxels = mcrfpy.VoxelGrid(size=(16, 8, 16), cell_size=1.0)
    stone = voxels.add_material('stone', color=mcrfpy.Color(128, 128, 128))
    voxels.set(5, 0, 5, stone)
    assert voxels.get(5, 0, 5) == stone
    print(f'Non-air voxels: {voxels.count_non_air()}'){% endraw %}

## Properties

| Property | Description |
| --- | --- |
| `cell_size` | {% raw %}World units per voxel (float, read-only).{% endraw %} |
| `depth` | {% raw %}Grid depth (Z dimension) (int, read-only).{% endraw %} |
| `gpu_upload_count` {% include api_badge.html kind="added" version="0.5.1-dev" %} | {% raw %}Times this grid's mesh was uploaded to the GPU (int, read-only). A grid drawn as a voxel layer uploads once, then once per frame in which it is drawn after its voxels changed; moving, rotating or just drawing it uploads nothing.{% endraw %} |
| `greedy_meshing` | {% raw %}Enable greedy meshing optimization (bool): reduces vertex count for uniform regions.{% endraw %} |
| `height` | {% raw %}Grid height (Y dimension) (int, read-only).{% endraw %} |
| `material_count` | {% raw %}Number of materials in the palette (int, read-only).{% endraw %} |
| `offset` | {% raw %}World-space position (tuple[float, float, float]) as (x, y, z) of the grid origin.{% endraw %} |
| `pitch` | {% raw %}Pitch (float) in degrees, about the grid's own X axis: positive raises the +Z end. Applied after roll, before yaw.{% endraw %} |
| `roll` | {% raw %}Roll (float) in degrees, about the grid's own Z axis: positive lowers the right (-X) side, seen from behind. Applied first.{% endraw %} |
| `rotation` | {% raw %}Yaw (float) in degrees about the Y axis (0 faces +Z, positive turns toward +X), about the offset origin.{% endraw %} |
| `size` | {% raw %}Dimensions (tuple[int, int, int], read-only) as (width, height, depth) of the grid.{% endraw %} |
| `vertex_count` | {% raw %}Number of vertices after mesh generation (int, read-only).{% endraw %} |
| `visible` | {% raw %}Show or hide this voxel grid in rendering (bool).{% endraw %} |
| `width` | {% raw %}Grid width (X dimension) (int, read-only).{% endraw %} |

## Methods

### `add_material(name: str, color: Color | tuple[int, int, int] | tuple[int, int, int, int] | str | None = Color(255, 255, 255), sprite_index: int = -1, transparent: bool = False, path_cost: float = 1.0) -> int`

{% raw %}add_material(name: str, color: Color | tuple[int, int, int] | tuple[int, int, int, int] | str | None = Color(255, 255, 255), sprite_index: int = -1, transparent: bool = False, path_cost: float = 1.0) -> int

Add a new material to the palette. Returns the material ID (1-indexed).

Material 0 is always air (implicit, never stored in palette).
Maximum 255 materials can be added.
path_cost: the nav cost of a cell with this floor: 0 (impassable) or a finite number
in [0.01, 1e6], else ValueError.{% endraw %}

### `clear() -> None`

{% raw %}clear() -> None

Clear the grid (fill with air, material 0).{% endraw %}

### `copy_region(min_coord: tuple[int, int, int], max_coord: tuple[int, int, int], /) -> VoxelRegion`

{% raw %}copy_region(min_coord: tuple[int, int, int], max_coord: tuple[int, int, int], /) -> VoxelRegion

Copy a rectangular region to a VoxelRegion prefab.

Args:
    min_coord: (x0, y0, z0) - minimum corner (inclusive)
    max_coord: (x1, y1, z1) - maximum corner (inclusive)

Returns:
    VoxelRegion object that can be pasted elsewhere.{% endraw %}

### `count_material(material: int, /) -> int`

{% raw %}count_material(material: int, /) -> int

Count the number of voxels with the specified material ID.{% endraw %}

### `count_non_air() -> int`

{% raw %}count_non_air() -> int

Count the number of non-air voxels in the grid.{% endraw %}

### `fill(material: int, /) -> None`

{% raw %}fill(material: int, /) -> None

Fill the entire grid with the specified material ID.{% endraw %}

### `fill_box(min_coord: tuple[int, int, int], max_coord: tuple[int, int, int], material: int, /) -> None`

{% raw %}fill_box(min_coord: tuple[int, int, int], max_coord: tuple[int, int, int], material: int, /) -> None

Fill a rectangular region with the specified material.

Args:
    min_coord: (x0, y0, z0) - minimum corner (inclusive)
    max_coord: (x1, y1, z1) - maximum corner (inclusive)
    material: material ID (0-255)

Coordinates are clamped to grid bounds.{% endraw %}

### `fill_box_hollow(min_coord: tuple[int, int, int], max_coord: tuple[int, int, int], material: int, thickness: int = 1) -> None`

{% raw %}fill_box_hollow(min_coord: tuple[int, int, int], max_coord: tuple[int, int, int], material: int, thickness: int = 1) -> None

Create a hollow rectangular room (walls only, hollow inside).

Args:
    min_coord: (x0, y0, z0) - minimum corner (inclusive)
    max_coord: (x1, y1, z1) - maximum corner (inclusive)
    material: material ID for walls (0-255)
    thickness: wall thickness in voxels (default 1){% endraw %}

### `fill_cylinder(base_pos: tuple[int, int, int], radius: int, height: int, material: int, /) -> None`

{% raw %}fill_cylinder(base_pos: tuple[int, int, int], radius: int, height: int, material: int, /) -> None

Fill a vertical cylinder (Y-axis aligned).

Args:
    base_pos: (cx, cy, cz) - base center position
    radius: cylinder radius in voxels
    height: cylinder height in voxels
    material: material ID (0-255){% endraw %}

### `fill_noise(min_coord: tuple[int, int, int], max_coord: tuple[int, int, int], material: int, threshold: float = 0.5, scale: float = 0.1, seed: int = 0) -> None` {% include api_badge.html kind="changed" version="0.6.0" %}

{% raw %}fill_noise(min_coord: tuple[int, int, int], max_coord: tuple[int, int, int], material: int, threshold: float = 0.5, scale: float = 0.1, seed: int = 0) -> None

Fill region with 3D noise-based pattern (caves, clouds).

Args:
    min_coord: (x0, y0, z0) - minimum corner
    max_coord: (x1, y1, z1) - maximum corner
    material: material ID for solid areas
    threshold: noise threshold (0-1, higher = more solid)
    scale: noise scale (smaller = larger features)
    seed: random seed (0 for default)

Raises:
    ValueError: scale is not finite or above 65536 in magnitude, or threshold is NaN.{% endraw %}

### `fill_sphere(center: tuple[int, int, int], radius: int, material: int, /) -> None`

{% raw %}fill_sphere(center: tuple[int, int, int], radius: int, material: int, /) -> None

Fill a spherical region.

Args:
    center: (cx, cy, cz) - sphere center coordinates
    radius: sphere radius in voxels
    material: material ID (0-255, use 0 to carve){% endraw %}

### `from_bytes(data: bytes, /) -> bool` {% include api_badge.html kind="changed" version="0.6.0" %}

{% raw %}from_bytes(data: bytes, /) -> bool

Load voxel data from a bytes object.

Args:
    data: bytes object containing serialized grid data

Returns:
    True. Failure raises; it never returns False.

Raises:
    ValueError: the data is not a valid voxel grid (see load()).

Note: This replaces the current grid data entirely. A failed load leaves the
grid unchanged.{% endraw %}

### `get(x: int, y: int, z: int, /) -> int`

{% raw %}get(x: int, y: int, z: int, /) -> int

Get the material ID at integer coordinates.

Returns 0 (air) for out-of-bounds coordinates.{% endraw %}

### `get_material(id: int, /) -> dict[str, str | Color | int | bool | float]`

{% raw %}get_material(id: int, /) -> dict[str, str | Color | int | bool | float]

Get material properties by ID.

Returns dict with keys: name, color, sprite_index, transparent, path_cost.
ID 0 returns the implicit air material.{% endraw %}

### `load(path: str, /) -> bool` {% include api_badge.html kind="changed" version="0.6.0" %}

{% raw %}load(path: str, /) -> bool

Load voxel data from a binary file.

Args:
    path: File path to load from

Returns:
    True. Failure raises; it never returns False.

Raises:
    OSError: the file cannot be read.
    ValueError: the file is not a valid voxel grid (bad signature or version,
        dimensions outside the limits of VoxelGrid(), truncated, or voxel data
        that does not fill the grid exactly). The message names the file.

Note: This replaces the current grid data entirely, including
dimensions and material palette. A failed load leaves the grid unchanged.{% endraw %}

### `paste_region(region: VoxelRegion, position: tuple[int, int, int], skip_air: bool = True) -> None`

{% raw %}paste_region(region: VoxelRegion, position: tuple[int, int, int], skip_air: bool = True) -> None

Paste a VoxelRegion prefab at the specified position.

Args:
    region: VoxelRegion from copy_region()
    position: (x, y, z) - paste destination
    skip_air: if True, air voxels don't overwrite (default True){% endraw %}

### `project_column(x: int, z: int, headroom: int = 2, reference: float | None = None) -> dict[str, float | bool]` {% include api_badge.html kind="changed" version="0.5.0-dev" %}

{% raw %}project_column(x: int, z: int, headroom: int = 2, reference: float | None = None) -> dict[str, float | bool]

Project a single column to navigation info.

The column's floor is its highest standing voxel whose top is at or below
reference: a solid voxel with headroom air voxels above it, inside the grid
(the grid's top counts as no air). A roof, or an upper storey, above the
reference is skipped, so the reference picks the storey; None means no limit
(the highest standing surface). A column with no such voxel is not walkable.

Args:
    x: X coordinate in voxel grid
    z: Z coordinate in voxel grid
    headroom: Required air voxels above floor (default 2)
    reference: Height in the units of the returned height (grid-local: the
        grid's offset is not applied). A floor qualifies when its top is
        <= reference, so a returned height passed back selects its own floor.
        None (default): no limit. NaN raises ValueError.

Returns:
    dict with keys:
        height (float): Top of the floor voxel, grid-local. With no floor: the top
            of the highest solid voxel at or below reference (0 if none)
        walkable (bool): True if the column has a floor under the rule above
        transparent (bool): False only if an opaque voxel sits at eye level:
            headroom voxels above the column's own floor if it is walkable (a
            walkway or plateau is see-through), else above the lowest of its own
            height and its 8 neighbours' floors (a pillar or wall blocks), every
            floor taken at the same reference, so sight is judged per storey; or
            the grid's top layer if that is lower (a floor, a
            knee-high step or a ceiling does not block)
        path_cost (float): Path cost of the floor's material (with no floor: of the
            voxel height is the top of){% endraw %}

### `rebuild_mesh() -> None`

{% raw %}rebuild_mesh() -> None

Force immediate mesh rebuild for rendering.{% endraw %}

### `save(path: str, /) -> bool`

{% raw %}save(path: str, /) -> bool

Save the voxel grid to a binary file.

Args:
    path: File path to save to (.mcvg extension recommended)

Returns:
    True on success, False on failure.

The file format includes grid dimensions, cell size, material palette,
and RLE-compressed voxel data.{% endraw %}

### `set(x: int, y: int, z: int, material: int, /) -> None`

{% raw %}set(x: int, y: int, z: int, material: int, /) -> None

Set the material ID at integer coordinates.

Out-of-bounds coordinates are silently ignored.{% endraw %}

### `to_bytes() -> bytes`

{% raw %}to_bytes() -> bytes

Serialize the voxel grid to a bytes object.

Returns:
    bytes object containing the serialized grid data.

Useful for network transmission or custom storage.{% endraw %}
