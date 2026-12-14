---
title: Texture
layout: default
mcrf:
  objects:
    - Texture
  diataxis: reference
  source: generated
  verified: 0.6.0
  verified_commit: ""
---

# Texture {% include api_badge.html kind="changed" version="0.5.0-dev" %}

{% raw %}Texture(filename: str, sprite_width: int, sprite_height: int, display_size: tuple = None, display_origin: tuple = None)

A texture atlas for sprites and tiles.

Args:
    filename: Path to an image file (PNG, BMP, etc.).
    sprite_width: Width of each sprite cell in pixels (1 to the image width).
    sprite_height: Height of each sprite cell in pixels (1 to the image height).
    display_size: Optional (w, h) actual content size within each cell.
    display_origin: Optional (x, y) content offset within each cell.

Properties:
    sprite_width, sprite_height (int, read-only): Cell dimensions.
    sheet_width, sheet_height (int, read-only): Grid dimensions in cells.
    sprite_count (int, read-only): Total number of sprite cells.
    source (str, read-only): File path used to load this texture.
    display_width, display_height (int, read-only): Content size within cells.
    display_offset_x, display_offset_y (int, read-only): Content offset within cells.

Font atlases (EXPERIMENTAL, not part of the 1.0 freeze; Texture.from_font, index, glyph, is_wide):
    missing, clipped, variant_missing, variant_clipped, variants, white_tile, box_tile, ascent,
    underline_position/_thickness, strikethrough_position/_thickness: None on any other texture.
{% endraw %}

## Properties

| Property | Description |
| --- | --- |
| `ascent` | {% raw %}Pixels from the top of a cell to the text baseline (int, read-only, EXPERIMENTAL). None on a texture not built by from_font.{% endraw %} |
| `box_tile` | {% raw %}Index of the box tile drawn for a codepoint the texture lacks; always 0 (int, read-only, EXPERIMENTAL). None on a texture not built by from_font.{% endraw %} |
| `clipped` | {% raw %}Codepoints whose regular-face glyph was larger than the cell and was cut off (list[int], read-only, EXPERIMENTAL). None on a texture not built by from_font.{% endraw %} |
| `display_height` | {% raw %}Display height of sprite content within each cell (int, read-only). Defaults to sprite_height.{% endraw %} |
| `display_offset_x` | {% raw %}X offset of sprite content within each cell (int, read-only). Default 0.{% endraw %} |
| `display_offset_y` | {% raw %}Y offset of sprite content within each cell (int, read-only). Default 0.{% endraw %} |
| `display_width` | {% raw %}Display width of sprite content within each cell (int, read-only). Defaults to sprite_width.{% endraw %} |
| `missing` | {% raw %}Codepoints requested from Texture.from_font that the (regular) font lacks (list[int], read-only, EXPERIMENTAL). They have no tile; index() returns 0 (the box tile). None on a texture not built by from_font.{% endraw %} |
| `sheet_height` | {% raw %}Number of sprite rows in the texture sheet (int, read-only). Calculated as texture_height / sprite_height.{% endraw %} |
| `sheet_width` | {% raw %}Number of sprite columns in the texture sheet (int, read-only). Calculated as texture_width / sprite_width.{% endraw %} |
| `source` | {% raw %}Source filename path (str, read-only). The path used to load this texture.{% endraw %} |
| `sprite_count` | {% raw %}Total number of sprites in the texture sheet (int, read-only). Equals sheet_width * sheet_height.{% endraw %} |
| `sprite_height` | {% raw %}Height of each sprite in pixels (int, read-only). Specified during texture initialization.{% endraw %} |
| `sprite_width` | {% raw %}Width of each sprite in pixels (int, read-only). Specified during texture initialization.{% endraw %} |
| `strikethrough_position` | {% raw %}Pixels from the top of a cell to the top of the font's strike-through stripe (int, read-only, EXPERIMENTAL). None on a texture not built by from_font.{% endraw %} |
| `strikethrough_thickness` | {% raw %}Thickness of the font's strike-through in pixels, at least 1 (int, read-only, EXPERIMENTAL). None on a texture not built by from_font.{% endraw %} |
| `underline_position` | {% raw %}Pixels from the top of a cell to the top of the font's underline stripe (int, read-only, EXPERIMENTAL). None on a texture not built by from_font.{% endraw %} |
| `underline_thickness` | {% raw %}Thickness of the font's underline in pixels, at least 1 (int, read-only, EXPERIMENTAL). None on a texture not built by from_font.{% endraw %} |
| `variant_clipped` | {% raw %}(codepoint, bold, italic) for each bold/italic glyph cut off by the cell (list[tuple[int, bool, bool]], read-only, EXPERIMENTAL). None on a texture not built by from_font.{% endraw %} |
| `variant_missing` | {% raw %}(codepoint, bold, italic) for each codepoint a bold/italic face lacks (list[tuple[int, bool, bool]], read-only, EXPERIMENTAL). None on a texture not built by from_font.{% endraw %} |
| `variants` | {% raw %}The faces in this atlas: 'regular', plus 'bold' and/or 'italic' when those fonts were given (tuple[str, ...], read-only, EXPERIMENTAL). None on a texture not built by from_font.{% endraw %} |
| `white_tile` | {% raw %}Index of the reserved solid white tile, for drawing backgrounds and lines as tinted quads (int, read-only, EXPERIMENTAL). None on a texture not built by from_font.{% endraw %} |

## Methods

### `composite(layers: list[Texture], sprite_width: int, sprite_height: int, name: str = '<composite>') -> Texture`

*classmethod*

{% raw %}composite(layers: list[Texture], sprite_width: int, sprite_height: int, name: str = '<composite>') -> Texture

Alpha-composite multiple texture layers into a single texture.

Args:
    layers: List of Texture objects, composited bottom-to-top
    sprite_width: Width of each sprite cell in the result
    sprite_height: Height of each sprite cell in the result
    name: Optional name for the composite texture

Returns:
    Texture: New texture with all layers composited

Raises:
    ValueError: If layers have different dimensions or list is empty

Note:
    This is a class method. Uses Porter-Duff 'over' alpha compositing.
{% endraw %}

### `copy() -> Texture`

{% raw %}copy() -> Texture

A new, independent texture with the same pixels and geometry (sprite size, display bounds, source, and a font atlas's tile tables).


Returns:
    Texture: a new texture that shares nothing with this one

Raises:
    RuntimeError: no display (#451)
{% endraw %}

### `cp437() -> str`

*classmethod*

{% raw %}cp437() -> str

EXPERIMENTAL. Code page 437, the PC character set, as 256 characters in byte order: cp437()[b] is the character for byte b. Pass it as from_font's codepoints for an atlas of all of it; the engine font has every one, none clipped.


Returns:
    str: 0x01-0x1F and 0x7F are the PC's glyphs (smileys, card suits, arrows, house); 0x00 is U+2007 FIGURE SPACE, a blank

Note:
    This is a class method.

See also: TerminalLayer guide: coverage (docs/terminal.md)
{% endraw %}

### `from_bytes(data: bytes, width: int, height: int, sprite_width: int, sprite_height: int, name: str = '<generated>') -> Texture`

*classmethod*

{% raw %}from_bytes(data: bytes, width: int, height: int, sprite_width: int, sprite_height: int, name: str = '<generated>') -> Texture

Create a Texture from raw RGBA pixel data.

Args:
    data: Raw RGBA bytes (length must equal width * height * 4)
    width: Image width in pixels
    height: Image height in pixels
    sprite_width: Width of each sprite cell
    sprite_height: Height of each sprite cell
    name: Optional name for the texture (default: '<generated>')

Returns:
    Texture: New texture containing the pixel data

Raises:
    ValueError: If data length does not match width * height * 4

Note:
    This is a class method. Useful for procedurally generated textures.
{% endraw %}

### `from_font(font: Font, size: int, codepoints=[(0x20, 0x7E), (0x2500, 0x257F)], cell: tuple[int, int] = None, bold: Font = None, italic: Font = None) -> Texture` {% include api_badge.html kind="changed" version="0.5.0-dev" %}

*classmethod*

{% raw %}from_font(font: Font, size: int, codepoints=[(0x20, 0x7E), (0x2500, 0x257F)], cell: tuple[int, int] = None, bold: Font = None, italic: Font = None) -> Texture

EXPERIMENTAL (not part of the 1.0 freeze). Rasterise a font once into a static tile atlas of white-on-transparent glyphs. Tile 0 is a box (drawn for codepoints the texture lacks), tile 1 is a solid white tile, then the glyphs in codepoint order, then the bold and italic faces' glyphs. A wide (East Asian Wide/Fullwidth) glyph takes two adjacent tiles. The underline and strike-through stripes are kept inside the cell.

Args:
    font: The Font to rasterise
    size: Pixel size, 1 to 2048 (a Caption's font_size)
    codepoints: A str (each character), or an iterable of ints, 1-char strs and inclusive (first, last) pairs
    cell: (width, height) of one tile; default is the font's ascent + descent by the ceiling of the widest advance among the codepoints, so no glyph between ascender and descender is clipped; box-drawing and block elements (U+2500-U+259F) are stretched to the cell so they tile
    bold: Font for the bold face; its glyphs for the same codepoints go in the same atlas
    italic: Font for the italic face

Returns:
    Texture: sprite_width/height is the cell; use index() to map codepoints to tiles

Raises:
    ValueError: size, cell or codepoints is invalid, no codepoint is in any of the fonts, a glyph is a colour bitmap, or the atlas would exceed the maximum texture size

Raises:
    TypeError: font/bold/italic is not a Font, codepoints has the wrong type (a bare (a, b) tuple is rejected as ambiguous; a bool is not a codepoint), or cell is not a pair of ints

Raises:
    RuntimeError: no display (#451), or an MCRF_HEADLESS build with no font rasterizer

Note:
    Glyphs larger than the cell are clipped and listed in clipped (variant_clipped). Bold-italic is not a face of its own: index(..., bold=True, italic=True) gives the bold tile.

Note:
    Coverage: code page 437 (Texture.cp437()) is the baseline every font should convert cleanly; the engine font has all of it. Anything beyond it is an extra. Check the glyphs you plan to use (missing, clipped) and ship a prebuilt texture if a font does not convert cleanly.

See also: TerminalLayer guide: building an atlas (docs/terminal.md)
{% endraw %}

### `glyph(tile: int) -> tuple[int, bool, bool] | None`

{% raw %}glyph(tile: int) -> tuple[int, bool, bool] | None

EXPERIMENTAL. Reverse of index(): (codepoint, bold, italic) of the glyph in a tile, bold/italic naming the face it came from.

Args:
    tile: Tile index

Returns:
    The tuple, or None for the box tile, the white tile, the right half of a wide glyph, or a padding tile

Raises:
    IndexError: tile is outside the texture's tiles

Raises:
    ValueError: the texture was not built by from_font
{% endraw %}

### `hsl_shift(hue_shift: float, sat_shift: float = 0.0, lit_shift: float = 0.0) -> Texture`

{% raw %}hsl_shift(hue_shift: float, sat_shift: float = 0.0, lit_shift: float = 0.0) -> Texture

Create a new texture with HSL color adjustments applied.

Args:
    hue_shift: Hue rotation in degrees [0.0, 360.0)
    sat_shift: Saturation adjustment [-1.0, 1.0] (default 0.0)
    lit_shift: Lightness adjustment [-1.0, 1.0] (default 0.0)

Returns:
    Texture: New texture with color-shifted pixels

Note:
    Preserves alpha channel. Skips fully transparent pixels.
{% endraw %}

### `index(codepoint: str | int, bold: bool = False, italic: bool = False) -> int`

{% raw %}index(codepoint: str | int, bold: bool = False, italic: bool = False) -> int

EXPERIMENTAL. Tile index of a codepoint in a texture built by from_font; the left half's index for a wide glyph (the right half is index + 1). A requested bold/italic face that the texture lacks, or that lacks this codepoint, falls back to the regular tile (glyph(tile) says which face a tile is from, so the caller can fake the style). Returns 0, the box tile, only when no usable face has the codepoint.

Args:
    codepoint: A one-character str or an int
    bold: Look in the bold face, if the texture has one
    italic: Look in the italic face, if the texture has one (bold wins when both are given)

Returns:
    int: tile index

Raises:
    ValueError: the texture was not built by from_font, or codepoint is not a single character / valid codepoint

Raises:
    TypeError: codepoint is not a str or int
{% endraw %}

### `is_wide(codepoint: str | int) -> bool`

{% raw %}is_wide(codepoint: str | int) -> bool

EXPERIMENTAL. Whether a codepoint takes two terminal cells, so from_font gives it two tiles (index() and index() + 1). The table follows libghostty-vt's width rule (East Asian Wide/Fullwidth, regional indicators, U+2E3A/B; marks are never wide; Unicode 18), so a TerminalLayer draws it across the cells its terminal gives it. Depends on the codepoint only, not on the texture.

Args:
    codepoint: A one-character str or an int

Returns:
    bool

Raises:
    ValueError: the texture was not built by from_font, or codepoint is invalid
{% endraw %}

### `pixels() -> bytes`

{% raw %}pixels() -> bytes

The texture's pixels as RGBA8 bytes, row-major from the top row down: pixel (x, y) is at offset (y * width + x) * 4.


Returns:
    bytes: a copy (never a live view), width * height * 4 long, where width = sheet_width * sprite_width and height = sheet_height * sprite_height for an evenly divided sheet

Note:
    Read from the texture's CPU copy of its pixels, so it works headless and on the web without reading the GPU back.
{% endraw %}

### `tinted(color: Color | tuple[int, int, int] | tuple[int, int, int, int] | str) -> Texture`

{% raw %}tinted(color: Color | tuple[int, int, int] | tuple[int, int, int, int] | str) -> Texture

A new texture with every pixel multiplied by color, channel by channel, alpha included: out = (src * color + 127) // 255. White becomes exactly color, grey keeps its shade, and anti-aliased edges keep their alpha. Colour a white or grey sheet with this; hsl_shift cannot, since grey has no hue.

Args:
    color: Anything Color() accepts: a Color, an (r, g, b[, a]) tuple of ints 0-255, or a colour name / '#hex' string

Returns:
    Texture: a new texture with the same geometry; this one is unchanged

Raises:
    TypeError: color is not a colour value

Raises:
    ValueError: a component is outside 0-255, or the colour name is unknown

Raises:
    RuntimeError: no display (#451)
{% endraw %}
