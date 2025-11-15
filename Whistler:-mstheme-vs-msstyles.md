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