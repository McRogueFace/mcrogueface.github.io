---
title: TextureWarning
layout: default
mcrf:
  objects:
    - TextureWarning
  diataxis: reference
  source: generated
  verified: 0.5.0
  verified_commit: ""
---

# TextureWarning

{% raw %}Warns about the texture a grid draws with: drawn with no texture, so mcrfpy.default_texture was assigned; or a TileLayer was written a tile index above its texture's highest sprite index (it will not be rendered). Silence with warnings.simplefilter('ignore', mcrfpy.TextureWarning).{% endraw %}

## Properties

| Property | Description |
| --- | --- |
| `args` |  |

## Methods

### `add_note($self, note, /)`

{% raw %}Add a note to the exception{% endraw %}

### `with_traceback($self, tb, /)`

{% raw %}Set self.__traceback__ to tb and return self.{% endraw %}
