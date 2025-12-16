It's worth noting that msstyles are a combination of the Visual Style and the colour scheme that Windows Classic gets.

Therefore, this page guides you through the specifics of the Windows Classic colour palette.

**This does not guide you through the msstyles-exclusive colour palette extensions, only the Classic palette you can configure via Advanced in Display Properties -> Appearance in Windows XP.**

# The fallback colour palette: Windows Standard

Despite the true fallback colour palette in Windows traditionally being Windows (9x) Classic, Windows XP msstyles instead opt to fill in values for missing colour entries using Windows Classic from Windows 2000.

<img width="392" height="417" alt="Screenshot_20251114_175149" src="https://github.com/user-attachments/assets/2389f3c1-8cbd-4f28-99e1-f9ed8e9d58df" />

Keep in mind below that if an msstyles is missing any values mentioned, it will use the respective colour from this Classic scheme.

If you want an easy way to see the exact RGB values of the Windows Classic palette, just apply it, then in Registry Editor go to `HKEY_CURRENT_USER\Control Panel\Colors`.

# Finding the colour palette

You can find the colour palette at `[SysMetrics]` in the colour scheme/font `_INI` TEXTFILE in the msstyles.

# The colour palette

Entry in SysMetrics -> Name in Windows XP

- light3d -> (not shown) The light shade between btnhighlight and 3D Objects
- dkshadow3d -> (not shown) The border around all 3D Objects
- window -> Window
- windowtext -> Window (text colour)
- menubar -> (not shown) the background colour of menubars
- menu -> Menu
- menutext -> Menu (text colour)
- background -> Desktop
- btnface -> 3D Objects
- btntext -> 3D Objects (text colour)
- highlight -> Selected Items
- highlighttext -> Selected Items (text colour)
- activecaption -> Active Title Bar
- captiontext -> Active Title Bar (text colour)
- inactivecaption -> Inactive Title Bar
- inactivecaptiontext -> Inactive Title Bar (text colour)
- gradientactivecaption -> Active Title Bar (colour 2)
- gradientinactivecaption -> Inactive Title Bar (colour 2)
- menuhilight -> (not shown) Background colour of a selected menu item in a flat menu bar (not to be confused with border colour)
- btnshadow -> (not shown) the dark shade of 3D Objects, and the disabled text colour
- graytext -> (not shown) (unused?) Disabled Item
- btnhighlight -> (not shown) the lighter shade of 3D Objects
- infobk -> ToolTip
- infotext -> ToolTip (text colour)
- activeborder [?](https://github.com/The-Evil-Ass-Fountain-Openers/pymstheme/issues/2) -> Active Window Border
- inactiveborder [?](https://github.com/The-Evil-Ass-Fountain-Openers/pymstheme/issues/2) -> Inactive Window Border