---
title: VoxelRegion
layout: default
mcrf:
  objects:
    - VoxelRegion
  diataxis: reference
  source: generated
  verified: 0.5.0
  verified_commit: ""
---

# VoxelRegion

{% raw %}VoxelRegion - Portable voxel data for copy/paste operations.

Created by VoxelGrid.copy_region(), used with paste_region().
Cannot be instantiated directly.

Properties:
    size (tuple[int, int, int], read-only): Dimensions as (width, height, depth)
    width, height, depth (int, read-only): Individual dimensions{% endraw %}

## Properties

| Property | Description |
| --- | --- |
| `depth` | {% raw %}Region depth (int, read-only).{% endraw %} |
| `height` | {% raw %}Region height (int, read-only).{% endraw %} |
| `size` | {% raw %}Dimensions (tuple[int, int, int], read-only) as (width, height, depth) of the region.{% endraw %} |
| `width` | {% raw %}Region width (int, read-only).{% endraw %} |
