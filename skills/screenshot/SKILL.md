---
name: screenshot
description: Use when the user explicitly asks for a desktop or system screenshot (full screen, specific app or window, or a pixel region), or when tool-specific capture capabilities are unavailable and an OS-level capture is needed.
---

# Screenshot Capture

Follow these save-location rules every time:

1) If the user specifies a path, save there.
2) If the user asks for a screenshot without a path, save to the OS default screenshot location.
3) If OpenClaw needs a screenshot for its own inspection, save to the temp directory.

## Tool priority

- Prefer tool-specific screenshot capabilities when available (for example: Playwright for browsers, browser tool for web pages).
- Use this skill when explicitly asked, for whole-system desktop captures, or when a tool-specific capture cannot get what you need.
- Otherwise, treat this skill as the default for desktop apps without a better-integrated capture tool.

## macOS and Linux (Python helper)

Run the helper:

```bash
python3 "$OPENCLAW_SKILL_DIR/take_screenshot.py"
```

Common patterns:

- Default location (user asked for "a screenshot"):

```bash
python3 "$OPENCLAW_SKILL_DIR/take_screenshot.py"
```

- Temp location (OpenClaw visual check):

```bash
python3 "$OPENCLAW_SKILL_DIR/take_screenshot.py" --mode temp
```

- Explicit location (user provided a path or filename):

```bash
python3 "$OPENCLAW_SKILL_DIR/take_screenshot.py" --path output/screen.png
```

- App/window capture by app name (macOS only; substring match is OK; captures all matching windows):

```bash
python3 "$OPENCLAW_SKILL_DIR/take_screenshot.py" --app "Chrome"
```

- Specific window title within an app (macOS only):

```bash
python3 "$OPENCLAW_SKILL_DIR/take_screenshot.py" --app "Chrome" --window-name "Settings"
```

- List matching window ids before capturing (macOS only):

```bash
python3 "$OPENCLAW_SKILL_DIR/take_screenshot.py" --list-windows --app "Chrome"
```

- Pixel region (x,y,w,h):

```bash
python3 "$OPENCLAW_SKILL_DIR/take_screenshot.py" --mode temp --region 100,200,800,600
```

- Focused/active window (captures only the frontmost window; use `--app` to capture all windows):

```bash
python3 "$OPENCLAW_SKILL_DIR/take_screenshot.py" --mode temp --active-window
```

- Specific window id (use --list-windows on macOS to discover ids):

```bash
python3 "$OPENCLAW_SKILL_DIR/take_screenshot.py" --window-id 12345
```

The script prints one path per capture. When multiple windows or displays match, it prints multiple paths (one per line) and adds suffixes like `-w<windowId>` or `-d<display>`. View each path sequentially with the image viewer tool, and only manipulate images if needed or requested.

### Workflow examples

- "Take a look at <App> and tell me what you see": capture to temp, then view each printed path in order.

```bash
python3 "$OPENCLAW_SKILL_DIR/take_screenshot.py" --app "<App>" --mode temp
```

### Multi-display behavior

- On macOS, full-screen captures save one file per display when multiple monitors are connected.
- On Linux and Windows, full-screen captures use the virtual desktop (all monitors in one image); use `--region` to isolate a single display when needed.

### Linux prerequisites and selection logic

The helper automatically selects the first available tool:

1) `scrot`
2) `gnome-screenshot`
3) ImageMagick `import`

If none are available, ask the user to install one of them and retry.

Coordinate regions require `scrot` or ImageMagick `import`.

`--app`, `--window-name`, and `--list-windows` are macOS-only. On Linux, use `--active-window` or provide `--window-id` when available.

## Direct OS commands (fallbacks)

Use these when you cannot run the helpers.

### macOS

- Full screen to a specific path:

```bash
screencapture -x output/screen.png
```

- Pixel region:

```bash
screencapture -x -R100,200,800,600 output/region.png
```

- Specific window id:

```bash
screencapture -x -l12345 output/window.png
```

- Interactive selection or window pick:

```bash
screencapture -x -i output/interactive.png
```

### Linux

- Full screen:

```bash
scrot output/screen.png
```

```bash
gnome-screenshot -f output/screen.png
```

```bash
import -window root output/screen.png
```

- Pixel region:

```bash
scrot -a 100,200,800,600 output/region.png
```

```bash
import -window root -crop 800x600+100+200 output/region.png
```

- Active window:

```bash
scrot -u output/window.png
```

```bash
gnome-screenshot -w -f output/window.png
```

## Error handling

- On macOS, Screen Recording permission is required for app/window capture.
- If Linux region/window capture fails, check tool availability with `command -v scrot`, `command -v gnome-screenshot`, and `command -v import`.
- If saving to the OS default location fails with permission errors, retry with a user-specified path.
- Always report the saved file path in the response.
