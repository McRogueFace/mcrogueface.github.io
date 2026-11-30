---
title: TerminalLayer
layout: default
mcrf:
  objects:
    - TerminalLayer
  diataxis: reference
  source: generated
  verified: 0.4.0
  verified_commit: ""
---

# TerminalLayer {% include api_badge.html kind="added" version="0.3.7-dev" %} {% include api_badge.html kind="changed" version="0.3.7-dev" %}

{% raw %}TerminalLayer(name=None, z_index=-1, texture=None, grid_size=None, grid=None, scrollback=1000, on_output=None)

EXPERIMENTAL (not part of the 1.0 freeze). A TileLayer whose cells are a terminal screen,
emulated by libghostty-vt: bytes in through write(), cells out, bytes for the program
through on_output. The layer does no I/O: run a program by connecting a PTY (in Python)
to write() and on_output.

Every change to the cells is terminal input. The curses-style helpers (move, print,
clear, clear_line) write control sequences; the inherited set, fill, fill_rect, layer[x, y] = i
and apply_* print the tile's glyph through the terminal; edit() is read-only.

Size: set by grid_size= at construction, or by the first Grid a 0x0 layer is attached to.
An attached layer is never resized: its size is its Grid's, and attaching it to a Grid of
another size raises ValueError. To change it, detach the layer, resize(cols, rows), attach.

Args:
    name (str): Layer name for Grid.layer(name) lookup. Default: None
    z_index (int): Render order relative to entities. Default: -1
    texture (Texture): A font atlas from Texture.from_font; its cell is the terminal's. Default: None,
        a shared atlas of mcrfpy.default_font at 16 px with from_font's default codepoints.
    grid_size (tuple): (columns, rows). None or (0, 0): the size of the Grid it is attached to.
    grid (Grid): Attach to this Grid at construction. Default: None
    scrollback (int): Lines of history to keep (approximate, see scrollback). Default: 1000
    on_output (callable): Receives the bytes for the program. Default: None (replies dropped; input methods raise RuntimeError)

Drawing: one vertex array per chunk from the one atlas (backgrounds, glyphs, lines). Inverse swaps
colours, faint halves the foreground, bold/italic use the atlas's faces or are faked (drawn twice /
sheared), underline (single, double, curly, dotted, dashed; in the SGR 58 colour if set) / strike /
overline are quads at the font's metrics, blink
follows blink_interval on the engine clock. The cursor is drawn over the cached chunks.
Glyph coverage: code page 437 is the baseline, meaning the engine rasterises those characters
correctly when the font has them; glyphs beyond it are extras. The bundled font
(mcrfpy.default_font) does not have all of code page 437: 42 characters are missing, among them
the card suits, the smiley faces and the triangles; use a font that has them if you need them.
Test the ones your program uses (Texture.missing / clipped) and ship a prebuilt texture if a font
does not convert cleanly; a codepoint the atlas lacks draws the box tile.
Default-background cells are transparent unless background is set. Reverse video (DECSCNM) swaps
the default colours only; cells with explicit colours keep them (as Ghostty draws it).

Placed drawing (set, fill, fill_rect, apply_*, print(pos=), clear_line) saves and restores the
cursor, pen, protection, charsets, origin, insert, autowrap, left/right margins, the open OSC 8
hyperlink (placed cells are not linked), the character REP repeats and the program's own saved
cursor (ESC 7 / CSI s), without any sequence the program uses, and never wraps or scrolls.
While a synchronized-
output hold (mode 2026) lasts, reads (at, screen_text, cursor, edit, GridPoint) show the held
frame, what is on screen, until it ends (by the program, or after 1 s of engine time).
The layer's own input (helpers, set, fill, ...) never splits a program sequence: if the
program's last write() stopped inside one, it waits and is applied the moment that sequence
completes in a later write(); reads show it only from then.

Selection (mouse(), as ghostty): a left drag selects when the program has mouse reporting off;
while it is on, Shift+left drag does and the program is sent none of it (a plain press while
scrolled back is still swallowed, see scroll_on_input). The drag works on what is shown, so
scrolled-back history is selectable. A cell joins the selection once the pointer passes its middle;
a drag past the edge stops at the edge (no autoscroll); no double/triple-click word or line
selection. Selected cells are drawn with foreground and background swapped. selected_text() reads
it (None when there is none), on_select is called with it when the drag ends, clear_selection()
removes it. A drag released outside the Grid (the release never reaches mouse()) ends where the
layer last saw it, as a release there would have, once the pointer comes back with the button up
or at the next left press (#590; mouse capture is the full fix). It belongs to the cells, not the text: output elsewhere, scroll() and resize() keep
it (it moves into history with its rows and reflows with them; it is gone once its rows are
pruned from the scrollback, though with scrollback=0 the emulator leaves it on whatever scrolls
into their place), and output that rewrites selected cells leaves them selected with the new text.
Cleared by: a press of any mouse button (the wheel excepted), input typed to the program (a key
press or repeat that sends bytes, text(), paste()), clear_selection(), a full reset (RIS) and a
screen switch (alternate screen on or off; a drag in progress then selects nothing). The engine
does not write the system clipboard: copy the text in on_select.

Mouse wheel: nothing is bound to it; the program decides what it means, and mouse_tracking,
alt_screen and alternate_scroll tell a handler which. In a wheel handler (up is True for SCROLL_UP):
    if term.mouse_tracking: term.mouse(pos, mcrfpy.MouseButton.SCROLL_UP if up else mcrfpy.MouseButton.SCROLL_DOWN)
    elif term.alt_screen and term.alternate_scroll: term.key(mcrfpy.Key.UP if up else mcrfpy.Key.DOWN)
    else: term.scroll(3 if up else -3)   # a no-op on the alternate screen

Example:
    term = mcrfpy.TerminalLayer(grid_size=(80, 24))
    grid = mcrfpy.Grid(grid_size=(80, 24), texture=term.texture, layers=[term])
    term.print('HP 12/20', pos=(0, 23), fg='green')
    term.write(b'\x1b[1mbold\x1b[0m')

See also: TerminalLayer guide (docs/terminal.md)
{% endraw %}

## Properties

| Property | Description |
| --- | --- |
| `alt_screen` {% include api_badge.html kind="added" version="0.3.7-dev" %} | {% raw %}Whether the program is on the alternate screen (modes 47/1047/1049) (bool, read-only). The alternate screen has no history: scroll() does nothing there.{% endraw %} |
| `alternate_scroll` {% include api_badge.html kind="added" version="0.3.7-dev" %} | {% raw %}Whether alternate scroll, mode 1007, is on (bool, read-only). It is True by default (ghostty's default) until the program turns it off: on the alternate screen the wheel should then send Up/Down keys.{% endraw %} |
| `background` {% include api_badge.html kind="added" version="0.3.7-dev" %} | {% raw %}The terminal's default background (Color \| None). None (default): cells with the default background draw nothing, so what is under the layer shows; a background query (OSC 11) is then answered with the emulator's nominal black. A Color is drawn for them and is what OSC 11 reports. Explicit SGR backgrounds always draw. OSC 10 and 12 report the default foreground.{% endraw %} |
| `blink_interval` {% include api_badge.html kind="added" version="0.3.7-dev" %} | {% raw %}Seconds per blink phase on the engine clock (float \| None). None draws blinking cells and a blinking cursor steady. Default 0.5. Costs nothing while nothing blinks.{% endraw %} |
| `chunk_repaints` {% include api_badge.html kind="added" version="0.3.7-dev" %} | {% raw %}Chunk textures this layer has repainted since it was made (int, read-only); for checking that output repaints only what changed.{% endraw %} |
| `cursor` {% include api_badge.html kind="added" version="0.3.7-dev" %} {% include api_badge.html kind="changed" version="0.3.7-dev" %} | {% raw %}The cursor's cell (x, y), or None while the cursor is scrolled out of view (tuple \| None, read-only). Still a position while the program hides the cursor (cursor_visible False).{% endraw %} |
| `cursor_style` {% include api_badge.html kind="added" version="0.3.7-dev" %} | {% raw %}The cursor shape the program asked for: 'block', 'bar', 'underline' or 'block_hollow' (str, read-only).{% endraw %} |
| `cursor_visible` {% include api_badge.html kind="added" version="0.3.7-dev" %} | {% raw %}Whether the program shows the cursor, set with DECTCEM (bool, read-only).{% endraw %} |
| `grid` {% include api_badge.html kind="added" version="0.3.7-dev" %} | {% raw %}Parent Grid or None (Grid \| None). Setting manages layer association and handles lazy allocation.{% endraw %} |
| `grid_size` {% include api_badge.html kind="added" version="0.3.7-dev" %} | {% raw %}Layer dimensions as (width, height) tuple (tuple, read-only).{% endraw %} |
| `mouse_tracking` {% include api_badge.html kind="added" version="0.3.7-dev" %} | {% raw %}Whether the program asked for mouse events with mode 1000, 1002 or 1003 (bool, read-only). If so, forward the wheel with mouse(). X10 (mode 9) is deliberately excluded, because ghostty does not report the wheel in X10.{% endraw %} |
| `name` {% include api_badge.html kind="added" version="0.3.7-dev" %} | {% raw %}Layer name (str, read-only). Used for Grid.layer(name) lookup.{% endraw %} |
| `on_output` {% include api_badge.html kind="added" version="0.3.7-dev" %} {% include api_badge.html kind="changed" version="0.3.7-dev" %} | {% raw %}Where the terminal's bytes for the program go (Callable \| None): called with one bytes argument for the replies to queries during write, and for the input encoded by key, text, mouse, paste and focus. With None, replies to write() are dropped (a write-only display is fine) and key, text, mouse, paste and focus raise RuntimeError.{% endraw %} |
| `on_select` {% include api_badge.html kind="added" version="0.3.7-dev" %} {% include api_badge.html kind="changed" version="0.3.7-dev" %} | {% raw %}What to call when a mouse selection completes (Callable \| None): called with the selected text, a str (as selected_text() returns it), on the left-button release that ends a drag which selected something (or, when that release never reached mouse(), #590, on the motion or press that ends the drag in its place). Default None. A click without a drag selects nothing and calls nothing. It runs inside the mouse() call that delivered the release, and an exception from it propagates out of that call (the selection stays). To copy to the system clipboard, hand the text to your own clipboard code; the engine does not write it. Selecting goes through mouse(), which raises while on_output is None.{% endraw %} |
| `palette` {% include api_badge.html kind="added" version="0.3.7-dev" %} | {% raw %}The 256-colour palette in use, OSC 4 changes included (list, of 256 Color). Setting a sequence of 256 colours replaces the default palette; None restores the built-in one.{% endraw %} |
| `scroll_offset` {% include api_badge.html kind="added" version="0.3.7-dev" %} {% include api_badge.html kind="changed" version="0.3.7-dev" %} | {% raw %}Rows the viewport is scrolled back into history (int); 0 is the live screen. An attached layer is never resized (its size is its Grid's); resize() on a detached layer keeps the line at the top of a scrolled-back view and adjusts this to match.{% endraw %} |
| `scroll_on_input` {% include api_badge.html kind="added" version="0.3.7-dev" %} | {% raw %}Whether input returns a scrolled-back viewport to the live screen (bool). Default True. Only input that sends bytes to the program snaps (sets scroll_offset to 0): a key press or repeat that encodes bytes (a modifier alone sends none), text(), and an accepted paste(). A mouse button press while the program has mouse reporting on and the view is scrolled back is swallowed: nothing is sent and the view does not snap (its release and motion are swallowed with it). Releases, motion, focus(), wheel steps and the layer's own writes (print(), move(), clear(), set(), fill(), ...) do not snap, nor do scroll() and the scroll_offset setter. With scroll_on_input False nothing snaps and nothing is swallowed.{% endraw %} |
| `scrollback` {% include api_badge.html kind="added" version="0.3.7-dev" %} {% include api_badge.html kind="changed" version="0.3.7-dev" %} | {% raw %}Lines of history asked for at construction (int, read-only). Approximate: history is trimmed a memory page at a time, and a page is about 570 rows at 80 columns (more when narrower). The layer holds at most scrollback rows or one page, whichever is larger, and up to one page fewer just after a trim: the default 1000 holds between about 430 and 1000 rows at 80 columns. Ask for more than you need; 0 keeps none. Very large values are bounded only by memory.{% endraw %} |
| `scrollback_rows` {% include api_badge.html kind="added" version="0.3.7-dev" %} | {% raw %}Rows of history currently held (int, read-only).{% endraw %} |
| `show_cursor` {% include api_badge.html kind="added" version="0.3.7-dev" %} | {% raw %}Whether the layer draws the cursor at all (bool). Default True.{% endraw %} |
| `texture` {% include api_badge.html kind="added" version="0.3.7-dev" %} | {% raw %}The font atlas the cells are drawn from (Texture). Must be built by Texture.from_font; a new one re-maps every cell. None assigns the shared default atlas (mcrfpy.default_font at 16 px).{% endraw %} |
| `title` {% include api_badge.html kind="added" version="0.3.7-dev" %} | {% raw %}The window title the program set with OSC 0/2 (str, read-only). The emulator keeps at most 1024 bytes of it; an OSC sequence of about 4 KB or more, or a title that is not valid UTF-8, is ignored and the previous title stays.{% endraw %} |
| `visible` {% include api_badge.html kind="added" version="0.3.7-dev" %} | {% raw %}Whether the layer is rendered (bool).{% endraw %} |
| `z_index` {% include api_badge.html kind="added" version="0.3.7-dev" %} | {% raw %}Layer z-order (int). Negative values render below entities.{% endraw %} |

## Methods

### `apply_ranges(source: HeightMap, ranges: list) -> TerminalLayer` {% include api_badge.html kind="added" version="0.3.7-dev" %}

{% raw %}apply_ranges(source: HeightMap, ranges: list) -> TerminalLayer

As TileLayer.apply_ranges, with every changed cell printed through the terminal.

Args:
    source: Source heightmap (must match layer dimensions)
    ranges: List of ((min, max), tile_index) tuples

Returns:
    self for method chaining

Raises:
    ValueError: A tile has no codepoint, has zero width, or is a wide glyph; nothing is printed
{% endraw %}

### `apply_threshold(source: HeightMap, range: tuple, tile: int) -> TerminalLayer` {% include api_badge.html kind="added" version="0.3.7-dev" %}

{% raw %}apply_threshold(source: HeightMap, range: tuple, tile: int) -> TerminalLayer

As TileLayer.apply_threshold, with every changed cell printed through the terminal.

Args:
    source: Source heightmap (must match layer dimensions)
    range: Value range as (min, max) inclusive
    tile: A glyph tile of the layer's texture

Returns:
    self for method chaining

Raises:
    ValueError: The tile has no codepoint, has zero width, or is a wide glyph (cells are set one by one); nothing is printed
{% endraw %}

### `at(pos) -> int` {% include api_badge.html kind="added" version="0.3.7-dev" %}

{% raw %}at(pos) -> int

The tile index a cell shows (the glyph's tile in its face; the right half of a wide glyph is index + 1; -1 for a cell with no text).

Args:
    pos: Cell as (x, y) tuple, list, or Vector; or pass x and y separately

Returns:
    Tile index, or -1

Raises:
    IndexError: If coordinates are out of bounds
{% endraw %}

### `clear() -> None` {% include api_badge.html kind="added" version="0.3.7-dev" %}

{% raw %}clear() -> None

Reset attributes, erase the screen to the default background and move the cursor home, as terminal control sequences.

{% endraw %}

### `clear_line(y: int = None) -> None` {% include api_badge.html kind="added" version="0.3.7-dev" %}

{% raw %}clear_line(y: int = None) -> None

Erase a whole line to the default background, as terminal control sequences; the cursor and attributes are left as they were.

Args:
    y: The line to erase; None for the cursor's line

Raises:
    IndexError: y is outside the layer
{% endraw %}

### `clear_selection() -> None` {% include api_badge.html kind="added" version="0.3.7-dev" %}

{% raw %}clear_selection() -> None

Remove the mouse selection and its highlight (for example after copying it). Nothing happens when there is none.

{% endraw %}

### `edit() -> context manager` {% include api_badge.html kind="added" version="0.3.7-dev" %} {% include api_badge.html kind="changed" version="0.3.7-dev" %}

{% raw %}edit() -> context manager

Context manager yielding a READ-ONLY (height, width) int32 view of the tile indices on screen. The terminal owns the cells: write through write(), print() or set().


Note:
    Writing through the view fails: TypeError from a memoryview (cannot modify read-only memory), BufferError from a consumer that asks for a writable buffer (e.g. numpy with write access).
{% endraw %}

### `fill(index: int | str) -> None` {% include api_badge.html kind="added" version="0.3.7-dev" %} {% include api_badge.html kind="changed" version="0.3.7-dev" %}

{% raw %}fill(index: int | str) -> None

Write one character in every cell, through the terminal, as fill_rect over the whole layer.

Args:
    index: A one-character str, or a glyph tile of the layer's texture (as for set())

Raises:
    ValueError: As for set()
{% endraw %}

### `fill_rect(pos: tuple, size: tuple, index: int | str) -> None` {% include api_badge.html kind="added" version="0.3.7-dev" %} {% include api_badge.html kind="changed" version="0.3.7-dev" %}

{% raw %}fill_rect(pos: tuple, size: tuple, index: int | str) -> None

Write one character over a rectangle (clipped to the layer), through the terminal: one cursor move and a repeated character (REP) per row, with cursor, attributes and autowrap saved and restored. A wide character fills the rectangle in pairs of cells; an odd last column is left blank.

Args:
    pos: Top-left corner: (x, y) tuple, list or Vector
    size: Dimensions: (width, height) tuple, list or Vector
    index: A one-character str, or a glyph tile of the layer's texture (as for set())

Raises:
    ValueError: As for set()
{% endraw %}

### `focus(gained: bool) -> None` {% include api_badge.html kind="added" version="0.3.7-dev" %} {% include api_badge.html kind="changed" version="0.3.7-dev" %}

{% raw %}focus(gained: bool) -> None

Report focus gained or lost to the program through on_output, if it turned focus reporting on (mode 1004); otherwise nothing is sent.

Args:
    gained: True when the terminal gained focus

Raises:
    RuntimeError: on_output is None (checked first, whatever the event)
{% endraw %}

### `key(key: Key, state: InputState = InputState.PRESSED, mods=None) -> None` {% include api_badge.html kind="added" version="0.3.7-dev" %} {% include api_badge.html kind="changed" version="0.3.7-dev" %}

{% raw %}key(key: Key, state: InputState = InputState.PRESSED, mods=None) -> None

Encode a key event for the modes the program has set (application cursor keys, the Kitty keyboard protocol, ...) and send it through on_output. Keys that type a character (letters, digits, punctuation, space) are sent only as Ctrl/Alt/Super combinations, or for every event when the program asked the Kitty protocol to report all keys; otherwise their text comes through text(), from on_text. scene.on_key = term.key with scene.on_text = term.text is the complete wiring: the text of a keystroke key() sent is not sent again, and Ctrl+Alt typing another character (AltGr) is sent as that text.

Args:
    key: A Key, as on_key receives it. Key.UNKNOWN (a dead key, a key the backend cannot name) sends nothing
    state: PRESSED, REPEATED or RELEASED (a release sends nothing unless the program asked for release events)
    mods: None for the modifiers of the key event being handled (mcrfpy.keyboard), a str like 'ctrl+shift', or an iterable of 'shift', 'ctrl', 'alt', 'super'

Raises:
    RuntimeError: on_output is None (checked first, whatever the event)

Raises:
    ValueError: A modifier name is unknown

Note:
    The encoded bytes go to on_output. Called from on_key with mods=None, a character key with Alt held (or with the Kitty protocol reporting all keys) is sent once its text arrives, so it can carry that text (Alt+Shift+1 is ESC !): at the keystroke's text, its next key event, or the end of the frame's input.

See also: TerminalLayer guide (docs/terminal.md)
{% endraw %}

### `mouse(pos, button: MouseButton = None, state: InputState = None, mods=None) -> None` {% include api_badge.html kind="added" version="0.3.7-dev" %} {% include api_badge.html kind="changed" version="0.3.7-dev" %}

{% raw %}mouse(pos, button: MouseButton = None, state: InputState = None, mods=None) -> None

Report a mouse event to the program, if it turned mouse reporting on, in the format it chose (X10, UTF-8 1005, SGR 1006, URxvt 1015, SGR-pixels 1016). Sent through on_output; nothing is sent while reporting is off, and a button press is swallowed (not sent, no snap) while the view is scrolled back and scroll_on_input is True. A position outside the layer reports the nearest edge cell. A left-button drag selects text instead (never sent, never swallowed, no snap) when reporting is off, or with Shift held when it is on; see 'Selection' in the class docstring.

Args:
    pos: Cell position (x, y); fractions address pixels within the cell; clamped to the layer
    button: The button, a SCROLL_* wheel direction, or None. With state None: the button held during the motion (a drag), or None for plain motion, which reports the button the layer last saw pressed and not yet released, if any
    state: PRESSED or RELEASED for a press or release, which needs a button; None for motion (a wheel step is a press)
    mods: As for key()

Raises:
    RuntimeError: on_output is None (checked after the arguments, whatever the event)

Raises:
    ValueError: pos is not finite (NaN or infinite), state is REPEATED, or state is PRESSED or RELEASED with button None

Note:
    Motion is reported only in the modes that report it: 1002 while a button is held, 1003 always; 1000 and X10 (9) report presses and releases only. A release outside the layer is never seen if the caller does not deliver it. A selection drag whose release was lost (#590: released outside the Grid) ends at the drag's last position when plain motion arrives after the engine saw a left release, or at the next left press; any other button stays held for later motion.

See also: TerminalLayer guide (docs/terminal.md)
{% endraw %}

### `move(pos) -> None` {% include api_badge.html kind="added" version="0.3.7-dev" %}

{% raw %}move(pos) -> None

Move the cursor to a cell, as a terminal control sequence (CUP) written to the terminal.

Args:
    pos: Cell (x, y) as a tuple or Vector, or move(x, y)

Raises:
    IndexError: The cell is outside the layer
{% endraw %}

### `paste(text: str, allow_unsafe: bool = False) -> None` {% include api_badge.html kind="added" version="0.3.7-dev" %} {% include api_badge.html kind="changed" version="0.3.7-dev" %}

{% raw %}paste(text: str, allow_unsafe: bool = False) -> None

Paste text into the program through on_output: bracketed if the program turned bracketed paste on, with line breaks sent as Enter otherwise.

Args:
    text: The text to paste
    allow_unsafe: Send text that could run commands (see Raises)

Raises:
    RuntimeError: on_output is None (checked first, whatever the event)

Raises:
    ValueError: The text could run commands (a line break while bracketed paste is off, or a bracketed-paste end sequence) and allow_unsafe is False; nothing is sent
{% endraw %}

### `print(text: str, pos=None, fg=None, bg=None, bold=False, italic=False, underline=False, blink=False, inverse=False, strike=False, faint=False) -> None` {% include api_badge.html kind="added" version="0.3.7-dev" %}

{% raw %}print(text: str, pos=None, fg=None, bg=None, bold=False, italic=False, underline=False, blink=False, inverse=False, strike=False, faint=False) -> None

Draw text from game code, as terminal control sequences written to the terminal: at the cursor (which moves past it; the terminal wraps and scrolls as usual), or at pos with the cursor saved and restored around it. Attributes apply to this text only.

Args:
    text: Printable text, newlines and tabs. Zero-width codepoints (combining marks, ZWJ, ...) combine with the character before them and take no column; one with nothing before it raises. At the cursor a newline continues at column 0 of the next line
    pos: Cell (x, y) to print at, leaving the cursor where it was; None prints at the cursor. Placed text never wraps or scrolls: each line is clipped at the right edge, a newline continues at pos's column on the next row, lines below the bottom row are dropped, a combining mark after a glyph in the last column is dropped, and a tab is spaces to the next multiple of 8 columns counted from pos's column (at the cursor a tab is HT, so the program's tab stops apply)
    fg: Foreground: a Color, (r, g, b) tuple or colour name (truecolor), or a palette index 0-255; None for the default
    bg: Background, as fg
    bold: Bold (the atlas's bold face, else drawn twice)
    italic: Italic (the atlas's italic face, else sheared)
    underline: Underlined
    blink: Blinking (see blink_interval)
    inverse: Foreground and background swapped
    strike: Struck through
    faint: Foreground at half brightness

Raises:
    ValueError: text holds a control character other than newline and tab (send raw sequences with write()), a colour has alpha below 255, or a palette index is outside 0-255

Raises:
    IndexError: pos is outside the layer
{% endraw %}

### `resize(cols: int, rows: int) -> None` {% include api_badge.html kind="added" version="0.3.7-dev" %} {% include api_badge.html kind="changed" version="0.3.7-dev" %}

{% raw %}resize(cols: int, rows: int) -> None

Resize a detached layer. The terminal reflows: the screen and the scrollback are kept (lines rewrap to the new width). A scrolled-back viewport keeps the line at its top, and scroll_offset changes to match. A layer with no size yet gets one, as with grid_size=.

Args:
    cols: Columns, 1 to 8192
    rows: Rows, 1 to 8192

Raises:
    RuntimeError: The layer is attached to a Grid: detach it, resize, then attach it to a Grid of the new size

Raises:
    ValueError: cols or rows is not positive, or above 8192

Note:
    A program that enabled the in-band size report (mode 2048) is sent the new size through on_output before this returns; an exception from on_output propagates.

See also: TerminalLayer guide (docs/terminal.md)
{% endraw %}

### `screen_text() -> str` {% include api_badge.html kind="added" version="0.3.7-dev" %}

{% raw %}screen_text() -> str

The text on screen (the viewport, so scrolled-back history when scroll_offset > 0): one line per row joined by newlines, trailing blanks removed, a wide character once.


Returns:
    str
{% endraw %}

### `scroll(rows: int) -> None` {% include api_badge.html kind="added" version="0.3.7-dev" %} {% include api_badge.html kind="changed" version="0.3.7-dev" %}

{% raw %}scroll(rows: int) -> None

Scroll the viewport through the scrollback: positive rows go back into history, negative toward the live screen. Clamped at both ends.

Args:
    rows: Rows to scroll

Note:
    While scrolled back, new output leaves the viewport where it is; scroll_offset = 0 returns to the live screen.

Note:
    On the alternate screen (alt_screen) there is no history and this does nothing; it does not raise.
{% endraw %}

### `selected_text() -> str | None` {% include api_badge.html kind="added" version="0.3.7-dev" %}

{% raw %}selected_text() -> str | None

The text of the mouse selection, as ghostty copies it: a soft-wrapped line comes out as one line, rows end in newlines, trailing blanks of each row and blank rows at the end are removed, a wide character comes out once. Read from the cells now: if the program has rewritten selected cells, this is what they hold.


Returns:
    The text; '' for a selection of blank cells; None when nothing is selected

Note:
    What selects, and what clears a selection: see 'Selection' in the TerminalLayer class docstring.
{% endraw %}

### `set(pos, index: int | str) -> None` {% include api_badge.html kind="added" version="0.3.7-dev" %} {% include api_badge.html kind="changed" version="0.3.7-dev" %}

{% raw %}set(pos, index: int | str) -> None

Write one character at a cell, through the terminal (cursor and attributes are left as they were), so it stays until the program overwrites it. A one-character str writes that character exactly as print(ch, pos=pos) does: screen_text() returns it, and it draws the box tile while the atlas lacks it. A tile index writes its glyph's character, in its face (a bold or italic tile prints in that style).

Args:
    pos: Cell as (x, y) tuple, list, or Vector
    index: A one-character str, or a glyph tile of the layer's texture

Raises:
    TypeError: index is neither an int nor a str

Raises:
    ValueError: A str is not one character (use print() for text); the index has no character (-1, the box tile 0, the white tile 1, a right half, past the atlas); the character has zero width (a combining mark cannot occupy a cell) or is a control; or it is wide and pos is the last column

Raises:
    IndexError: If coordinates are out of bounds
{% endraw %}

### `text(text: str) -> None` {% include api_badge.html kind="added" version="0.3.7-dev" %} {% include api_badge.html kind="changed" version="0.3.7-dev" %}

{% raw %}text(text: str) -> None

Send typed text (what on_text receives) to the program through on_output, encoded for its keyboard mode. Called from on_text, the text of a keystroke key() has already sent is dropped; text from any other source is always sent.

Args:
    text: Printable text

Raises:
    RuntimeError: on_output is None (checked first, whatever the event)

Raises:
    ValueError: text contains a control character (send keys with key())
{% endraw %}

### `write(data: bytes | str) -> None` {% include api_badge.html kind="added" version="0.3.7-dev" %} {% include api_badge.html kind="changed" version="0.3.7-dev" %}

{% raw %}write(data: bytes | str) -> None

Feed program output to the terminal: bytes (or any bytes-like object), or a str sent as UTF-8. Replies to queries in it (cursor position, device attributes, size queries CSI 14t/16t/18t/19t and mode 2048, ...) go to on_output before this returns. Size queries report the grid size in cells and the texture's sprite size as the cell size in pixels; a layer with no texture does not answer them.

Args:
    data: Bytes from the program

Raises:
    RuntimeError: The layer has no size yet (no grid_size= and not attached to a Grid)

Note:
    An exception raised by on_output propagates out of write(). Delivery is at most once: the bytes handed to a callback that raises are not delivered again. on_output may call write() itself: its replies are delivered after the callback returns, in order.

See also: TerminalLayer guide (docs/terminal.md)
{% endraw %}
