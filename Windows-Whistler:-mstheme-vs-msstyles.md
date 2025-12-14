This page will detail interesting findings I've found when messing with the mstheme format for the lols so far:

# What is the difference?

mstheme is the original filename for msstyles, back when Luna was... Beta 1 Luna, and even before Luna existed.

Besides this, it has various interesting differences inside of its file format:


## Titlebar buttons and glyphs

In 2419, the titlebuttons have their glyphs embedded directly into the button textures.

Ultimately, later on - presumably when Advanced was made available even when using visual styles - they split the glyphs into their own BITMAPs, allowing glyph size variations to be made and the caption buttons to respect the size in Windows Classic (prior to this, the size of the visual style's titlebar buttons would never change).


# Scrapped options

## Caption Buttons: Offset and OffsetType

**OffsetType** was a string value that accepted `TopLeft`, `TopRight`, and potentially `BottomLeft`, `BottomRight`, etc. as options although only the first 2 were tested.

It can be assumed that this feature was scrapped due to issues that would be encountered having it exist in tandem with freely resizable titlebar buttons being made intentional in later builds - Advanced (Classic Editing) was originally going to be blocked when using visual styles - although this is just a hunch.

**Offset** was an X, Y value that should've been used alongside OffsetType. When in use, the button's position would be calculated as the X and Y of the point picked by OffsetType minus the absolute top left of the titlebar/FrameCaption if TopLeft, or the absolute top right if TopRight, for example - plus the X and Y values of Offset respectively.

_For example, the Help button with `TopLeft` and `10, 5` would appear 10 pixels left of and 5 pixels down of the top-left of the titlebar, but `TopRight` and `-10, 5` would reduce the X value making it appear 10 pixels left of and 5 pixels down of the top-right of the titlebar._

> [!NOTE]
> At least in Build 2419, Restore's values are ignored in favour of Maximise's.

With this power, you could make monstrosities like this in Build 2419, as an example:

<img width="1280" height="768" alt="image" src="https://github.com/user-attachments/assets/8a1bf8e2-4d24-41cd-9e02-ca5e0f51af26" />


> [!TIP]
> Watercolor is a notable user of this feature - in Watercolor, the offsets are used to visually glue maximise and minimise together, just like in Windows Classic.
> 
> <img width="347" height="185" alt="a" src="https://github.com/user-attachments/assets/b6022669-7a1e-4144-943e-181310c4d8a2" />
>
> Good luck unseeing Watercolor ports inaccurately position the minimise button!