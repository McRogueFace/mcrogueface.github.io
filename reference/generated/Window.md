---
title: Window
layout: default
mcrf:
  objects:
    - Window
  diataxis: reference
  source: generated
  verified: 0.6.0
  verified_commit: ""
---

# Window

{% raw %}Window singleton for accessing and modifying the game window properties{% endraw %}

## Properties

| Property | Description |
| --- | --- |
| `console_key` | {% raw %}Key that toggles the developer console (Key, or None for no hotkey). Default Key.GRAVE. Takes effect immediately; while it is a dev hotkey neither its key events nor the text it types reach on_key/on_text. Windowed desktop builds only: headless and web builds have no console, and the key always reaches the game there. mcrfpy.set_dev_console(False) disables the console and releases the key.{% endraw %} |
| `explorer_key` | {% raw %}Key that toggles the scene explorer (Key, or None for no hotkey). Default Key.F4. Same rules as console_key; the tools cannot share a key.{% endraw %} |
| `focused` | {% raw %}Whether the window has keyboard focus (bool, read-only), as the focus events last reported it. Windowed, it starts from the window system's answer when the window is created (it can start False, then on_focus fires once the window is given focus); headless starts True, and automation.loseFocus()/gainFocus() change it.{% endraw %} |
| `framerate_limit` | {% raw %}Frame rate limit in FPS (int, 0 for unlimited). Caps maximum frame rate.{% endraw %} |
| `fullscreen` | {% raw %}Window fullscreen state (bool). Setting this recreates the window.{% endraw %} |
| `game_resolution` | {% raw %}Fixed game resolution as (width, height) tuple. Enables resolution-independent rendering with scaling.{% endraw %} |
| `on_focus` | {% raw %}Called with no arguments when the window gains keyboard focus (Callable \| None). Default None. Fires once per change: a focus event while already focused calls nothing. An exception from it follows the callback error rules (config.exit_on_exception). Headless, automation.gainFocus() delivers the event.{% endraw %} |
| `on_unfocus` | {% raw %}Called with no arguments when the window loses keyboard focus (Callable \| None), for example to pause the game. Default None. Fires once per change, after hover state is cleared and held keys are forgotten. Headless, automation.loseFocus() delivers the event.{% endraw %} |
| `profiler_key` | {% raw %}Key that toggles the profiler overlay (Key, or None for no hotkey). Default Key.F3. Same rules as console_key; the tools cannot share a key. Works wherever there is a window, desktop and web; headless has no overlay, so the key always reaches the game there.{% endraw %} |
| `resolution` | {% raw %}Window resolution as (width, height) tuple. Setting this recreates the window.{% endraw %} |
| `scaling_mode` | {% raw %}Viewport scaling mode (str): 'center' (no scaling), 'stretch' (fill window), or 'fit' (maintain aspect ratio).{% endraw %} |
| `title` | {% raw %}Window title string (str). Displayed in the window title bar.{% endraw %} |
| `visible` | {% raw %}Window visibility state (bool). Hidden windows still process events.{% endraw %} |
| `vsync` | {% raw %}Vertical sync enabled state (bool). Prevents screen tearing but may limit framerate.{% endraw %} |

## Methods

### `center() -> None`

{% raw %}center() -> None

Center the window on the screen.


Returns:
    None

Note:
    Only works in windowed mode. Has no effect when fullscreen or in headless mode.
{% endraw %}

### `get() -> Window`

*classmethod*

{% raw %}get() -> Window

Get the Window singleton instance.


Returns:
    Window: The global window object

Note:
    This is a class method. Call as Window.get(). There is only one window instance per application.
{% endraw %}

### `screenshot(filename: str = None) -> bytes | None`

{% raw %}screenshot(filename: str = None) -> bytes | None

Render the current state and capture it at the window's resolution.

Args:
    filename: Optional path to save screenshot. If omitted, returns raw RGBA bytes.

Returns:
    bytes | None: Raw RGBA pixel data if no filename given, otherwise None after saving

Note:
    Taken at the actual window resolution (headless: the game resolution). Draw, then capture: every call renders the scene as it is at that moment into an offscreen target and saves that, synchronously, wherever it is called -- inside a Timer or other callback or outside one, headless or windowed alike. A capture inside a callback includes that callback's changes so far; two calls with a change in between give two different images. It advances no simulation time and does not touch the window; the profiler overlay and ImGui console are not in it. Each call costs one render. Raises RuntimeError if called while a frame is being rendered (e.g. from a warnings hook): there is no complete frame yet.
{% endraw %}
