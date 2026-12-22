# Code Rain 1999

**The 1999 digital rain as a live wallpaper for [frame-rust](https://github.com/aliumutidiz/frame-rust) (Windows 10/11).**

![Code Rain 1999](images/preview.jpg)

Rebuilt cell by cell and frame by frame: 53 mirrored glyphs that never fall – they write. New glyphs light up beneath the old ones, gaps refill, erasers wipe the trail clean, and twin strings run in neighbouring columns, just like in the film's opening.

[**▶ Download Code-Rain-1999-frame-rust.zip**](https://github.com/E11i0t09/Code-Rain-1999-frame-rust/releases/latest/download/Code-Rain-1999-frame-rust.zip)

## Install

1. Download `Code-Rain-1999-frame-rust.zip` from [Releases](../../releases/latest). Do not unzip it.
2. In frame-rust open **Import**, choose the zip (or drag it into the window) and apply it to your screen(s).
3. Adjust everything in the settings panel next to the wallpaper. Every change restarts it for a moment.

For 60 fps, raise the fps limit in the frame-rust settings as well – its default is 30.

Built for frame-rust 2.4.0. No Steam, no Wallpaper Engine needed. The source is in [`Code-Rain-1999`](Code-Rain-1999).

## Settings

Palette (authentic / movie / custom colour) · background · animation speed · columns · trail brightness and falloff · erasers · glyph lifetime · highlighted leaders · glyph change interval · twin strings · random glyphs in gaps · cursor stammer · bloom · brightness · noise · frame-rate limit.

## What is different from the Lively edition

Same wallpaper, other host. [`frame-adapter.js`](Code-Rain-1999/frame-adapter.js) translates between frame-rust's Wallpaper Engine web API and the original code: settings, colours, pausing. The settings list lives in [`project.json`](Code-Rain-1999/project.json).

Looking for Lively Wallpaper? → **[Code-Rain-1999](https://github.com/E11i0t09/Code-Rain-1999)**

## Credits & legal

- Character inventory: Carl Newton, frame-by-frame analysis of the 1999 opening – [carlnewton.github.io/digital-rain-analysis](https://carlnewton.github.io/digital-rain-analysis)
- Cell model, timing and "Authentic" palette: [matrix.watch](https://matrix.watch), Authentic style description
- Glyphs rendered from Noto Sans JP Bold (SIL OFL 1.1) and DejaVu Sans Mono Bold (Bitstream Vera license)
- Concept, film observations, colour measurements and defaults: E11iot
- Host app: [frame-rust](https://github.com/aliumutidiz/frame-rust) by aliumutidiz (MIT or Apache-2.0), a separate project. This wallpaper is not affiliated with or endorsed by it, and contains none of its code.

Non-commercial **fan tribute**. Not affiliated with or endorsed by Warner Bros. or any other rights holder; names are used only to describe the inspiration. No film footage, logos or original assets are included – the effect is drawn live in code.

© 2026 E11iot – [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/): use and share unchanged, with attribution, non-commercially.
