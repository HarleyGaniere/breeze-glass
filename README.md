# Breeze Glass

A glassier Breeze for KDE Plasma 6: the panel, start menu, other popups and window titlebars become more see-through, for a modern take on the Windows 7 Aero look. Everything else stays stock Breeze, including the window buttons, and it follows your light/dark color scheme.

`breeze-glass-panel` builds the theme from your installed Breeze, so it always matches your Plasma version. It installs:

* **Breeze Glass** (Plasma style), with Breeze's 85% panel and popup opacity lowered to the values you choose
* **Breeze Glass Light** and **Breeze Glass Dark** (color schemes), identical to Breeze Light and Breeze Dark except that the window titlebar colors are see-through
* **Breeze Glass Light** and **Breeze Glass Dark** (global themes), identical to Breeze and Breeze Dark but using the Breeze Glass style and color schemes

## Install

```bash
sudo install -m 755 breeze-glass-panel /usr/local/bin/breeze-glass-panel
```

## Usage

```bash
breeze-glass-panel [panel-opacity] [menu-opacity] [titlebar-opacity] [active-titlebar-opacity]   # each 0.0-1.0, defaults 0.45, 0.6 and 0.8; the last defaults to the titlebar opacity
breeze-glass-panel 0.2 0.5 0.7
breeze-glass-panel 0.45 0.6 0.8 1.0   # solid titlebar on the focused window
```

Then choose **Breeze Glass Light** or **Breeze Glass Dark** in System Settings → Colors & Themes → Global Theme (or with `plasma-apply-lookandfeel -a org.kde.breezeglass.desktop` / `org.kde.breezeglassdark.desktop`). Picking plain Breeze or Breeze Dark there switches the Plasma style back to Breeze. If you use automatic light/dark switching, choose the Breeze Glass themes there too.

Re-run it after Plasma upgrades to pick up changes to Breeze's artwork.

If you're already using Breeze Light or Breeze Dark colors, it switches you to the matching Breeze Glass color scheme right away. 

Plasma always replaces a color scheme's inactive titlebar color with the solid window background when it applies the scheme ([KDE bug 516396](https://bugs.kde.org/show_bug.cgi?id=516396)), which would make only the active window's titlebar see-through. So `breeze-glass-panel` also installs a small systemd user unit, `breeze-glass-inactive.path`, that watches `~/.config/kdeglobals` and puts the transparency back on inactive titlebars whenever a Breeze Glass color scheme is applied, including automatic day/night switching. `breeze-glass-panel --fix-inactive` does the same by hand. The titlebar opacity works with the standard Breeze window decoration, which paints its titlebar in the color scheme's titlebar color, transparency included.

## Tips

* Turn on a blur effect (KWin's Blur, Better Blur DX or Glass) so the panel looks frosted rather than just transparent. KWin's own Blur doesn't blur behind Breeze's titlebars; Better Blur DX and Glass can, with their option to blur window decorations.
* Titlebar text needs something behind it to stay readable, so 0.6–0.85 works best for titlebars.
* On some setups a see-through titlebar on a maximized window flickers between glass and solid. If you see that, give the focused window a solid titlebar with the fourth argument, e.g. `breeze-glass-panel 0.45 0.6 0.8 1.0`.
* On Plasma 6.8 with the Breeze window decoration, inactive titlebars have been seen to stay solid even though the color scheme has the transparency, so the focused window may be the only one with a glass titlebar. The scheme and the `breeze-glass-inactive` unit write the right values, so the cause isn't known yet.
* Raising the blur strength keeps menu text readable at low opacity.
* To go back: choose Breeze / Breeze Dark as the global theme and delete `~/.local/share/plasma/desktoptheme/breeze-glass`, `~/.local/share/plasma/look-and-feel/org.kde.breezeglass*.desktop` and `~/.local/share/color-schemes/BreezeGlass*.colors`, and run `systemctl --user disable --now breeze-glass-inactive.path`.

## License

Copyright (C) 2026 HarleyGaniere

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version. See [`LICENSE`](LICENSE) for the full text.

The Breeze Glass theme files it generates are built from your installed copy of KDE's Breeze, which remains under its own license (LGPL).
