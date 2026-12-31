# OrkaPaint

A drawing program for Windows - a bit more than plain Paint: layers, selections, colour adjustments and effects, in a light or dark window. No ads, nothing to sign up for, and it does not go online unless you let it.

![OrkaPaint](screenshots/light.png)

**[Download the latest version](https://github.com/cyz-yt/OrkaPaint/releases/latest)** · [Website](https://cyzs-retroweb.rf.gd/orkapaint.php)

Current version: **1.2 "Carmine"**

## What it does

**Drawing**
- Pencil, brush, eraser, bucket fill, colour picker, line, rectangle, ellipse and text you type straight onto the picture.
- Nine kinds of brushes, like in Paint from Windows: round, calligraphy brush and pen, airbrush, oil, crayon, marker, pencil and watercolour.
- 18 ready shapes (arrows, stars, speech bubbles, heart...) with outline and fill, which you can still move and stretch before they go onto the picture.
- Linear and radial gradients, and mirror drawing with 2, 4, 6 or 8 parts.
- Pen pressure on tablets and touch screens with a pen.
- Select an area, move it, cut, copy, crop to it, or fill and clear it. Like in Paint, moving a piece of the background leaves the second colour behind; on other layers it leaves transparency.
- Lasso and magic wand: select any shape, or a whole colour with a tolerance. Ctrl adds, the right button takes away, and copying, moving, painting and effects keep to the exact shape.
- Size and opacity for every tool, and a colour wheel with your own swatches.

**Layers**
- Add, duplicate, hide, reorder, merge down and flatten. Each layer has its own opacity and blend mode (multiply, screen, overlay...).
- Paste as a new layer. Save as `.ora` (OpenRaster) to keep the layers - GIMP and Krita open it too.

**Picture**
- Resize, canvas size, crop, rotate and flip.
- Adjustments: brightness and contrast, hue and saturation, black and white, invert colours.
- Over 40 effects with a live preview, in groups like in Paint.NET: artistic, photo, blur, distort, noise, render and more. Plus sepia and posterize.

**Around it**
- Several pictures at once, in tabs.
- Printing (Ctrl+P): the picture on one page.
- History: click any step to go back to it.
- Floating panels (Tools, Colours, History, Layers) you can move, hide and bring back with F5-F8.
- Light or dark (the same as Windows at first), plus a classic look with square corners like Windows 10.
- Windows in 8 languages: English, Polish, German, Spanish, French, Italian, Portuguese and Ukrainian - Windows language by default. Yours is missing? Settings > Language editor.
- "Edit in OrkaPaint" in the Explorer menu for pictures (an option in Settings).
- Documentation (F1) with every tool explained.
- Portable version: a zip without a setup, with the settings kept next to the program (see below).

Opens PNG, JPG, BMP, GIF, TIFF, ICO and `.ora`. Saves PNG, JPG, BMP and `.ora`.

## Screenshots

| | |
|---|---|
| ![Lasso](screenshots/lasso.png) | ![Magic wand](screenshots/wand.png) |
| The lasso - new in 1.2 | The magic wand - new in 1.2 |
| ![Dark theme](screenshots/dark.png) | ![Brushes](screenshots/brushes.png) |
| The dark theme | Nine kinds of brushes |
| ![Effects](screenshots/effects-menu.png) | ![Settings](screenshots/settings.png) |
| Over 40 effects in groups | Settings |
| ![Classic look](screenshots/classic.png) | ![Text](screenshots/text.png) |
| The classic look, square like Windows 10 | Typing text straight onto the picture |

## Installing

1. Download `OrkaPaint-1.2-setup.exe` from [Releases](https://github.com/cyz-yt/OrkaPaint/releases/latest).
2. Run it. Windows may show "Windows protected your PC", because the installer is not code-signed. Click **More info**, then **Run anyway**.
3. **Express** installs everything. **Custom** lets you leave out window languages.

**Requirements:** Windows 7 SP1 or newer and .NET Framework 4.7.2 or newer. Windows 10 and 11 already have it.

**Quiet install** (for scripts):

```
OrkaPaint-1.2-setup.exe /SILENT /CURRENTUSER /openwith=yes /contextmenu=no /updates=yes /theme=system
```

`/openwith=no` leaves file associations alone, `/contextmenu=yes` adds "Edit in OrkaPaint" to the Explorer menu, `/updates=no` turns off the update check, `/theme=light` or `/theme=dark` picks the theme, and `/ALLUSERS` installs for everyone.

Without these switches, an update keeps what is set now.

### Portable version (no setup)

1. Download `OrkaPaint-1.2-portable.zip` from [Releases](https://github.com/cyz-yt/OrkaPaint/releases/latest).
2. Unpack it anywhere - a folder on your disk or a pendrive (right click > **Extract All**).
3. Run `OrkaPaint.exe`. Windows may warn about it the same way as about the installer: **More info**, then **Run anyway**.

Settings and the log are kept in the `Data` folder next to `OrkaPaint.exe`, so the whole program goes wherever the folder goes. Nothing goes to AppData.

- **Updating:** when OrkaPaint finds a new version, **Download the Zip** opens the Releases page. Unpack the new zip over the old folder and replace the files - `Data` stays, and so do your settings.
- **Moving from the installed version:** copy everything from `%APPDATA%\OrkaPaint` into `Data`.
- **Settings in AppData after all:** delete `portable.txt`, and OrkaPaint works like the installed version.

## Keyboard

| Key | What it does |
|---|---|
| M, S, W | Select a rectangle, lasso, magic wand |
| V | Move |
| P, B, E | Pencil, brush, eraser |
| G, I | Bucket fill, colour picker |
| T | Text |
| L, R, O | Line, rectangle, ellipse |
| Ctrl+N, Ctrl+O, Ctrl+S, Ctrl+W | New, open, save, close picture |
| Ctrl+Alt+S | Save all pictures |
| Ctrl+P | Print |
| Ctrl+Z, Ctrl+Y | Undo, redo |
| Ctrl+X, Ctrl+C, Ctrl+V | Cut, copy, paste as a new layer |
| Ctrl+A, Ctrl+D, Ctrl+Shift+I | Select all, deselect, invert the selection |
| Ctrl+R | Resize |
| Ctrl+J, Ctrl+E | Duplicate layer, merge down |
| Ctrl+I | Invert colours |
| F5, F6, F7, F8 | Tools, History, Layers and Colours panels |
| F1 | Documentation, with all keyboard shortcuts |

## What goes online

- **Update check:** each time OrkaPaint starts, it reads a small version file from the website in the background. A new version is downloaded only from this GitHub page, only after you say yes, and only runs when its SHA-256 matches. *Settings*
- **Problem reports:** sent only when you click **Send Report**. You see every line first, and there are no pictures, file names, folders or your Windows user name in it. *Settings*

Something wrong? Show Log in the ? menu opens the log, and the [diagnostics page](https://cyzs-retroweb.rf.gd/orkapaint-diagnostyka.php) reads it in your browser.

## Changes in 1.2 "Carmine"

- Lasso (S) and magic wand (W), and Invert Selection (Ctrl+Shift+I). Everything you do keeps to the exact shape.
- Printing (Ctrl+P): the picture on one page.
- Settings, About, updates, messages and reports are now the same windows as in OrkaNote. New in the menus: Save All, Status Bar and Theme.
- Fixed: with two monitors the ? menu opened on the other one.
- The tutorial from the first start is gone - Documentation is under F1.

## Changes in 1.1 "Bistre"

- Nine kinds of brushes, 18 shapes, gradients and mirror drawing.
- Over 40 effects in groups - artistic, photo, blur, distort, noise, render and more.
- Blend modes for layers, kept in `.ora` files. Pen pressure.
- A quick icon bar, a new look with smooth animations (you can turn them off), and Settings in six tidy pages.
- Smooth zoom with two fingers on a touchpad.
- Documentation (F1) and a log window in the ? menu, and Close All Pictures.
- "Open in OrkaPaint" in Explorer is now "Edit in OrkaPaint".
- Updates started from OrkaPaint install quietly in the background, and OrkaPaint starts again by itself.

## Changes in 1.0.2 "Azurite"

Bug fixes. I am very sorry for putting out such faulty updates - 1.0.1 should not have gone out with these bugs.

- Zooming far into a big picture no longer closes OrkaPaint. The largest zoom depends on the picture size.
- Language Editor: a new Delete button.
- Settings > Updates and Reports: the two buttons stand in one line.
- Setup keeps your options on an update.

## Changes in 1.0.1 "Azurite"

- Settings with tabs at the top, like in OrkaPlayer.
- A classic Windows 10 look: square corners and Windows 10 colours.
- Light or dark, the same as Windows at first.
- A language editor in Settings. The Polish is written from scratch.
- The Explorer menu and file type names in the program's language, and a new "Up to Date" window.

## Privacy

OrkaPaint has no account, no ads and no tracking. What it sends online, why, and how to switch each thing off is in [PRIVACY.md](PRIVACY.md).

## Built with

- VB.NET and Windows Forms on .NET Framework 4.7.2
- No libraries from outside .NET - layers, effects and the `.ora` files are done in OrkaPaint itself.

## More from the same author

- [OrkaPlayer](https://github.com/cyz-yt/OrkaPlayer): a media player with lyrics that sing along, karaoke, radio, TV and podcasts.
- [OrkaNote](https://github.com/cyz-yt/OrkaNote): a Notepad for Windows with tabs that come back, colours for code, Run (F9) for scripts and a dark theme.
- [OrkaLinux](https://github.com/cyz-yt/OrkaLinux): a Linux distribution built on Debian 13 with KDE Plasma 6.
- [cyz's ISO Creator](https://github.com/cyz-yt/cyzs-ISO-Creator): makes an ISO file from a folder - for getting documents into a virtual machine without VMware Tools.
- [cyz's LAN Drop](https://github.com/cyz-yt/cyzs-LAN-Drop): sends files, folders and text to another computer on the same network with a 4-digit code, or to a phone with a QR code. Nothing goes through the internet.
