---
title: Billboard
layout: default
mcrf:
  objects:
    - Billboard
  diataxis: reference
  source: generated
  verified: 0.6.0
  verified_commit: ""
---

# Billboard

{% raw %}Billboard(texture: Texture | None = None, sprite_index: int = 0, pos: tuple[float, float, float] = (0, 0, 0), scale: float = 1.0, facing: str = 'camera_y', opacity: float = 1.0, visible: bool = True)

A camera-facing 3D sprite for trees, items, particles, etc.

Billboards are not directionally shaded: a billboard's colour is its texture times
clamp(viewport.ambient_color + viewport.light_color, 0, 1) times its opacity, so it
follows a day/night tint of the lights but looks the same from every side.

Args:
    texture (Texture, optional): Sprite sheet texture. Default: None
    sprite_index (int): Index into sprite sheet. Default: 0
    pos (tuple): World position (x, y, z). Default: (0, 0, 0)
    scale (float): Uniform scale factor. Default: 1.0
    facing (str): Facing mode - 'camera', 'camera_y', or 'fixed'. Default: 'camera_y'
    opacity (float): Opacity 0.0 (transparent) to 1.0 (opaque). Default: 1.0
    visible (bool): Visibility state. Default: True

Properties:
    texture (Texture): Sprite sheet texture
    sprite_index (int): Index into sprite sheet
    pos (tuple): World position (x, y, z)
    scale (float): Uniform scale factor
    facing (str): Facing mode - 'camera', 'camera_y', or 'fixed'
    theta (float): Horizontal rotation for 'fixed' mode (degrees)
    phi (float): Vertical tilt for 'fixed' mode (degrees)
    opacity (float): Opacity 0.0 (transparent) to 1.0 (opaque)
    visible (bool): Visibility state{% endraw %}

## Properties

| Property | Description |
| --- | --- |
| `facing` | {% raw %}Facing mode: 'camera', 'camera_y', or 'fixed' (str){% endraw %} |
| `opacity` | {% raw %}Opacity (float) from 0.0 (transparent) to 1.0 (opaque). Must be finite; clamped to the range, like a 2D drawable's.{% endraw %} |
| `phi` | {% raw %}Vertical tilt for 'fixed' mode in degrees (float){% endraw %} |
| `pos` | {% raw %}World position (tuple[float, float, float]) as (x, y, z); finite numbers{% endraw %} |
| `scale` | {% raw %}Uniform scale factor (float, finite and > 0){% endraw %} |
| `sprite_index` | {% raw %}Index into the texture's sprite sheet (int, 0 <= index < texture.sprite_count; IndexError otherwise, also when a texture assignment would leave it out of range){% endraw %} |
| `texture` | {% raw %}Sprite sheet texture (Texture \| None){% endraw %} |
| `theta` | {% raw %}Horizontal rotation for 'fixed' mode in degrees (float){% endraw %} |
| `visible` | {% raw %}Visibility state (bool){% endraw %} |
