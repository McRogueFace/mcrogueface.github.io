---
title: MeshInstance
layout: default
mcrf:
  objects:
    - MeshInstance
  diataxis: reference
  source: generated
  verified: 0.5.0
  verified_commit: ""
---

# MeshInstance

{% raw %}A Model3D instance placed on a MeshLayer, returned by MeshLayer.add_mesh() and
MeshLayer.mesh(id). Not constructed directly.

A handle names the instance by its id, which stays the same for the instance's
life and is never reused. Handles for one instance compare equal. Once the
instance is removed (remove(), or the layer's clear_meshes()), every use of the
handle except .id raises ValueError.

Properties:
    id (int, read-only): Stable id within the layer
    layer (MeshLayer, read-only): The layer holding the instance
    model (Model3D, read-only): The model drawn
    pos (tuple[float, float, float]): World position
    rotation (float): Yaw in degrees
    pitch (float): Nose-up tilt in degrees
    roll (float): Right-side-down tilt in degrees
    scale (tuple[float, float, float]): Per-axis scale (set a float for uniform)
    color (Color | None): Tint multiplied into the model's colour; None = none
    visible (bool): Whether the instance is drawn
{% endraw %}

## Properties

| Property | Description |
| --- | --- |
| `color` | {% raw %}Tint multiplied into the model's vertex colour (Color \| None). None draws the model as it is.{% endraw %} |
| `id` | {% raw %}Stable id within the layer (int, read-only). Never reused; valid after the instance is removed, for MeshLayer.mesh(id) to report it gone.{% endraw %} |
| `layer` | {% raw %}The MeshLayer holding the instance (MeshLayer, read-only).{% endraw %} |
| `model` | {% raw %}The Model3D drawn (Model3D, read-only).{% endraw %} |
| `pitch` | {% raw %}Nose-up tilt in degrees about the instance's own X axis (float).{% endraw %} |
| `pos` | {% raw %}World position (tuple[float, float, float]) as (x, y, z); finite numbers.{% endraw %} |
| `roll` | {% raw %}Right-side-down tilt in degrees about the instance's own Z axis (float).{% endraw %} |
| `rotation` | {% raw %}Yaw in degrees about the Y axis (float). 0 faces +Z, positive turns toward +X.{% endraw %} |
| `scale` | {% raw %}Per-axis scale (tuple[float, float, float]). Set a float for uniform scale; every factor > 0.{% endraw %} |
| `visible` | {% raw %}Whether the instance is drawn (bool).{% endraw %} |

## Methods

### `remove() -> None`

{% raw %}remove() -> None

Remove this instance from its layer. Other instances keep their ids.


Raises:
    ValueError: the instance was already removed
{% endraw %}
