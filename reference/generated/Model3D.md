---
title: Model3D
layout: default
mcrf:
  objects:
    - Model3D
  diataxis: reference
  source: generated
  verified: 0.6.0
  verified_commit: ""
---

# Model3D

{% raw %}Model3D(path: str = "")

A 3D model resource that can be rendered by Entity3D.

Args:
    path (str, optional): Path to .glb file to load. Omitted or empty creates an empty model (None is not accepted).

Raises:
    RuntimeError: loading a file (or cube/plane/sphere) with no display, or with
        OpenGL unavailable: meshes are uploaded to the GPU when built (#585).

Class Methods:
    cube(size: float = 1.0, color: Color | tuple[int, int, int] | tuple[int, int, int, int] | str | None = None) -> Model3D: Create a cube (vertex colour white, or color)
    plane(width: float = 1.0, depth: float = 1.0, segments: int = 1, color: Color | tuple[int, int, int] | tuple[int, int, int, int] | str | None = None) -> Model3D: Create a flat plane
    sphere(radius: float = 0.5, segments: int = 16, rings: int = 12, color: Color | tuple[int, int, int] | tuple[int, int, int, int] | str | None = None) -> Model3D: Create a UV sphere
    cylinder(radius: float = 0.5, height: float = 1.0, segments: int = 12, color: Color | tuple[int, int, int] | tuple[int, int, int, int] | str | None = None) -> Model3D: Capped cylinder, axis +y, centred
    cone(radius: float = 0.5, height: float = 1.0, segments: int = 12, color: Color | tuple[int, int, int] | tuple[int, int, int, int] | str | None = None) -> Model3D: Capped cone, apex +y, centred
    from_mesh(vertices, faces, *, face_colors=None, vertex_colors=None, uvs=None, smooth=False, unlit=None, texture=None, name='mesh') -> Model3D: Build from vertex/face data

Properties:
    name (str, read-only): Model name
    vertex_count (int, read-only): Total vertices across all meshes
    triangle_count (int, read-only): Total triangles across all meshes
    has_skeleton (bool, read-only): Whether model has skeletal animation data
    bounds (tuple[tuple[float, float, float], tuple[float, float, float]], read-only): AABB as ((min_x, min_y, min_z), (max_x, max_y, max_z))
    mesh_count (int, read-only): Number of submeshes
    bone_count (int, read-only): Number of bones in skeleton
    animation_clips (list[str], read-only): List of animation clip names
    texture (Texture | None): Texture drawn on the faces that have UVs{% endraw %}

## Properties

| Property | Description |
| --- | --- |
| `animation_clips` | {% raw %}List of animation clip names (list[str], read-only){% endraw %} |
| `bone_count` | {% raw %}Number of bones in skeleton (int, read-only){% endraw %} |
| `bounds` | {% raw %}Axis-aligned bounding box (tuple[tuple[float, float, float], tuple[float, float, float]], read-only) as ((min_x, min_y, min_z), (max_x, max_y, max_z)){% endraw %} |
| `has_skeleton` | {% raw %}Whether model has skeletal animation data (bool, read-only){% endraw %} |
| `mesh_count` | {% raw %}Number of submeshes (int, read-only){% endraw %} |
| `name` | {% raw %}Model name (str, read-only){% endraw %} |
| `texture` | {% raw %}Texture drawn on the faces that have UVs (Texture \| None). Nearest sampling; the texel colour multiplies the vertex colour and the per-draw tint, and follows Viewport3D.enable_affine. Primitives (cube, plane, sphere, cylinder, cone) and glTF meshes with TEXCOORD_0 have UVs. Setting a Texture on a model without UVs raises ValueError; None clears it.{% endraw %} |
| `triangle_count` | {% raw %}Total triangle count across all meshes (int, read-only){% endraw %} |
| `vertex_count` | {% raw %}Total vertex count across all meshes (int, read-only){% endraw %} |

## Methods

### `cone(radius: float = 0.5, height: float = 1.0, segments: int = 12, color: Color | tuple[int, int, int] | tuple[int, int, int, int] | str | None = None) -> Model3D`

*classmethod*

{% raw %}cone(radius: float = 0.5, height: float = 1.0, segments: int = 12, color: Color | tuple[int, int, int] | tuple[int, int, int, int] | str | None = None) -> Model3D

A capped cone: apex up at y = height/2, base at y = -height/2, centred on the origin, flat-shaded sides. 2 * segments - 2 triangles. color is baked into the vertex colour; default white. Has UVs.


Raises:
    ValueError: segments < 3, or radius or height not finite and > 0
{% endraw %}

### `cube(size: float = 1.0, color: Color | tuple[int, int, int] | tuple[int, int, int, int] | str | None = None) -> Model3D`

*classmethod*

{% raw %}cube(size: float = 1.0, color: Color | tuple[int, int, int] | tuple[int, int, int, int] | str | None = None) -> Model3D

Create a cube centered at origin. color (Color, tuple or name) is baked into the vertex colour; default white.

Raises:
    RuntimeError: no display, or OpenGL unavailable (the meshes are uploaded to the GPU now).{% endraw %}

### `cylinder(radius: float = 0.5, height: float = 1.0, segments: int = 12, color: Color | tuple[int, int, int] | tuple[int, int, int, int] | str | None = None) -> Model3D`

*classmethod*

{% raw %}cylinder(radius: float = 0.5, height: float = 1.0, segments: int = 12, color: Color | tuple[int, int, int] | tuple[int, int, int, int] | str | None = None) -> Model3D

A capped cylinder: axis along +y, centred on the origin (y from -height/2 to height/2), flat-shaded sides. 4 * segments - 4 triangles. color is baked into the vertex colour; default white. Has UVs: u runs round the side from +z, v down from the top; each cap maps onto the texture's inscribed circle.


Raises:
    ValueError: segments < 3, or radius or height not finite and > 0
{% endraw %}

### `from_mesh(vertices: Sequence[tuple[float, float, float]] | Buffer, faces: Sequence[Sequence[int]] | Buffer, *, face_colors: Color | tuple[int, int, int] | tuple[int, int, int, int] | str | None | Sequence[Color | tuple[int, int, int] | tuple[int, int, int, int] | str] = None, vertex_colors: Sequence[Color | tuple[int, int, int] | tuple[int, int, int, int] | str] | None = None, uvs: Sequence[Sequence[tuple[float, float]] | None] | None = None, normals: Sequence[tuple[float, float, float]] | Buffer | None = None, smooth: bool = False, unlit: bool | Sequence[bool] | None = None, texture: Texture | None = None, name: str = 'mesh') -> Model3D` {% include api_badge.html kind="changed" version="0.6.0" %}

*classmethod*

{% raw %}from_mesh(vertices: Sequence[tuple[float, float, float]] | Buffer, faces: Sequence[Sequence[int]] | Buffer, *, face_colors: Color | tuple[int, int, int] | tuple[int, int, int, int] | str | None | Sequence[Color | tuple[int, int, int] | tuple[int, int, int, int] | str] = None, vertex_colors: Sequence[Color | tuple[int, int, int] | tuple[int, int, int, int] | str] | None = None, uvs: Sequence[Sequence[tuple[float, float]] | None] | None = None, normals: Sequence[tuple[float, float, float]] | Buffer | None = None, smooth: bool = False, unlit: bool | Sequence[bool] | None = None, texture: Texture | None = None, name: str = 'mesh') -> Model3D

Build a model from vertex positions and faces. The given coordinates are in the model's own space: their origin is the pivot it is placed, rotated and scaled about. A face is 3 or more vertex indices: a planar, convex polygon, fan-triangulated from its first corner. Counter-clockwise seen from outside is the front; back faces are culled (not drawn).


See also: Building models from data (docs/3D_SYSTEM_GUIDE.md)

Note:
    Bulk input: vertices, normals and faces may be C-contiguous buffers; float64 and integer formats are converted by value, with the same finite and range checks as the sequence path. face_colors, vertex_colors and uvs take sequences only.
Args:
    vertices: (x, y, z) per vertex, finite numbers: anything with __float__ or __index__ (int, float, bool, numpy scalars)
    faces: per face, a sequence of 3+ indices into vertices: ints or anything with __index__ (numpy integers; a float is a TypeError)
    face_colors: one colour for every face, or one per face. Not with vertex_colors. Default white
    vertex_colors: one colour per vertex, interpolated across faces. Not with face_colors
    uvs: per face, one (u, v) per corner, 0..1 across the whole texture with (0, 0) its top-left pixel (v runs down like image rows), or None for a face drawn untextured. Values outside 0..1 clamp to the edge texels
    normals: one (x, y, z) per vertex, finite and not zero (normalized for you), used for lighting instead of the computed normals; interpolated across a face. Length must equal vertices. Not with smooth=True (ValueError: smooth computes normals); smooth=False is fine. Does not change which side of a face is the front (winding)
    smooth: False: flat shading, each face lit by its own normal. True: a vertex's normal is the area-weighted average of the faces using it (a corner whose faces cancel, back to back, keeps its face's normal)
    unlit: True for every face, or one bool per face: those faces draw at full brightness (ambient + light colour, as billboards), whatever the light direction; still fogged
    texture: a Texture sampled (nearest) on the faces with uvs; needs uvs. The texel colour multiplies the face/vertex colour and the per-draw tint (add_mesh color=, Entity3D.color)
    name: the model's name

Returns:
    a new Model3D. Bounds cover the vertices the faces use. Lit/unlit and textured/untextured faces become separate submeshes (mesh_count)

Raises:
    TypeError: a value of the wrong type or a buffer of the wrong format; IndexError: an index out of range; ValueError: wrong lengths (a buffer not a multiple of 3, normals not one per vertex), a zero normal, normals together with smooth=True, fewer than 3 corners, a repeated index, non-finite numbers, a zero-area, non-planar (a corner farther than 1e-3 x the face's longest edge from its plane) or non-convex face (including a corner collinear with the first, which leaves an empty fan triangle), both colour arguments, or a texture without uvs. The message names the offending index
{% endraw %}

### `plane(width: float = 1.0, depth: float = 1.0, segments: int = 1, color: Color | tuple[int, int, int] | tuple[int, int, int, int] | str | None = None) -> Model3D`

*classmethod*

{% raw %}plane(width: float = 1.0, depth: float = 1.0, segments: int = 1, color: Color | tuple[int, int, int] | tuple[int, int, int, int] | str | None = None) -> Model3D

Create a flat plane. color is baked into the vertex colour; default white.

Raises:
    RuntimeError: no display, or OpenGL unavailable (the meshes are uploaded to the GPU now).{% endraw %}

### `sphere(radius: float = 0.5, segments: int = 16, rings: int = 12, color: Color | tuple[int, int, int] | tuple[int, int, int, int] | str | None = None) -> Model3D`

*classmethod*

{% raw %}sphere(radius: float = 0.5, segments: int = 16, rings: int = 12, color: Color | tuple[int, int, int] | tuple[int, int, int, int] | str | None = None) -> Model3D

Create a UV sphere. color is baked into the vertex colour; default white.

Raises:
    RuntimeError: no display, or OpenGL unavailable (the meshes are uploaded to the GPU now).{% endraw %}
