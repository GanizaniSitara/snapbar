# SnapBar

Windows 11-style snap bar for Windows 10. Drag a window toward the top edge of a monitor and a
strip of layouts drops down; hover a zone to preview it full size, release to place the window
there. Esc, resizes and drops anywhere else are left to Windows. Nothing appears until a drag
comes near the top edge, so ordinary window drags stay smooth.

One small exe with a tray icon (right-click to exit). No services, hooks DLLs or runtime installs:
it uses the .NET Framework 4.8 that ships with Windows 10.

Build:

```
%WINDIR%\Microsoft.NET\Framework64\v4.0.30319\csc.exe -nologo -optimize -target:winexe -out:bin\snapbar.exe snapbar.cs
```

By default the bar shows 2x2 quarters on landscape monitors and three full-width rows (`3x1`) on
portrait monitors. To choose others, put a `snapbar.ini` next to `snapbar.exe` and restart SnapBar.
Each key can be repeated, with layouts shown in that order:

```
# snapbar.ini
# Common fallback for both orientations:
layout = 2x2
layout = halves
# Orientation overrides:
# landscape-layout = 2x2
# portrait-layout = 3x1
# Specific-monitor overrides (copy identifiers from the log or tray menu):
# monitor-1920x1080@0,0 = 2x2
# monitor-1080x1920@1920,0 = 3x1
```

A monitor identifier is its bounds in the form `WIDTHxHEIGHT@LEFT,TOP`, such as
`1920x1080@0,0`. This avoids Windows' misleading DISPLAY numbers and stays the same across restarts
while the monitor topology is unchanged. The startup log and tray menu list each connected monitor's
identifier; the log also lists its selected layouts. Precedence is specific monitor, then
`portrait-layout` / `landscape-layout`, then `layout`, then the built-in defaults. Unknown or
unplugged monitor identifiers are ignored, so the remaining fallbacks apply without an error.

Available layouts: `2x2`, `3x1` (three rows, one column), `halves`, `rows` (top/bottom), `thirds`
(three columns), `2/3+1/3`, `1/3+2/3`. Unknown names are skipped (and reported in the log).
Windows are placed flush, compensating for the invisible DWM borders. Windows running elevated can't
be moved from a non-elevated SnapBar.

Run `snapbar.exe --log` to log to `%LOCALAPPDATA%\snapbar\snapbar.log`.
