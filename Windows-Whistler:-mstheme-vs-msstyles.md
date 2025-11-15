This page will detail interesting findings I've found when messing with the mstheme format for the lols so far:

# What is the difference?

mstheme is the original filename for msstyles, back when Luna was... Beta 1 Luna, and even before Luna existed.

Besides this, it has various interesting differences inside of its file format:

# Maximise and minimise

If you do not already know, in Windows Classic minimise and maximise are glued together, leaving no gap. To this, the same was originally true in Visual Styles, during Watercolor-era Whistler, until the introduction of Luna ceased the ability to conjoin those titlebuttons in visual styles whatsoever.

### Before

<img width="694" height="370" alt="image" src="https://github.com/user-attachments/assets/6568d898-e350-4ff1-ba39-fb1000144e08" />

### After (Watercolor port for RTM by ebhefgy)

<img width="341" height="179" alt="Screenshot_20251114_235922" src="https://github.com/user-attachments/assets/33874097-9ffb-4f54-8bdf-2d885a5f0b0e" />

This ability may have been related to the unused offset values, but I have not yet checked Whistler to find out.


# 2419 Luna VS msstyles

## Titlebar buttons and glyphs

In 2419, the titlebuttons have their glyphs embedded directly into the button textures (probably because Advanced was disabled when using a visual style).


# Scrapped options

## Caption Buttons: Offset and OffsetType

**OffsetType** was a string value that accepted `TopLeft`, `TopRight`, and potentially `BottomLeft`, `BottomRight`, etc. as options although only the first 2 were tested.

It can be assumed that this feature was scrapped due to issues that would be encountered having it exist in tandem with freely resizable titlebar buttons being made intentional in later builds - Advanced (Classic Editing) was originally going to be blocked when using visual styles) - although this is just a hunch.

**Offset** was an X, Y value that should've be used alongside OffsetType. When in use, the button's position would be calculated as the X and Y of the point picked by OffsetType - the absolute top left of the titlebar/FrameCaption if TopLeft, or the absolute top right if TopRight, for example - plus the X and Y values of Offset respectively.

_For example, the Help button with `TopLeft` and `10, 5` would appear 10 pixels left of and 5 pixels down of the top-left of the titlebar, but `TopRight` and `-10, 5` would reduce the X value making it appear 10 pixels left of and 5 pixels down of the top-right of the titlebar._

> [!NOTE]
> At least in Build 2419, Restore's values are ignored in favour of Maximise's.

With this power, you could make monstrosities like this in Build 2419, as an example:

<img width="1280" height="768" alt="image" src="https://github.com/user-attachments/assets/8a1bf8e2-4d24-41cd-9e02-ca5e0f51af26" />