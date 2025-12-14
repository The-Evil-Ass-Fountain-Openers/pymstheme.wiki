# Border size

The border size of msstyles in Windows XP is always 1, regardless - it is likely that the border size is hardcoded to 1 by uxtheme, although I cannot confirm this, only speculate such.

That being said, you may now be confused by the fact window borders are larger than 1px - there's 2 reasons for this:

1. Windows Classic adds 2px to borders, meaning the minimum border size is 3px.
2. When rendered, another pixel is added making it 4px? (further research required)

> [!NOTE]
> If the window is not resizable, the resulting border size is always 4px even if you manually change the border size in Appearance Properties.

# Titlebar height

tbd

# Windows Classic and msstyles titlebars

tbd

# captionmargins

tbd

# Text centering

Text centering is managed by `ContentAlignment` in `[Window.Caption]`. Currently, known valid values are:

- `Left`: Fallback value, aligns titlebar text to the left
- `Center`: Aligns titlebar text to the center of the titlebar (used by Plex in early Longhorn builds)