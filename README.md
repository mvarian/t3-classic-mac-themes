# Classic Apple and NeXT themes for T3 Code

A collection of Apple and NeXT themes for T3 Code on desktop and web. Each download is a self-contained JSON file.

| Theme | Look and feel | Download |
| --- | --- | --- |
| [Apple //e](themes/apple-iie.json) | Dark green 80-column display with inverse selections, pixel lettering and an Applesoft prompt | [apple-iie.json](https://raw.githubusercontent.com/mvarian/t3-classic-mac-themes/main/themes/apple-iie.json) |
| [Apple //e (Amber)](themes/apple-iie-amber.json) | Amber phosphor on a near-black screen with warm scanlines, inverse selections and an Applesoft prompt | [apple-iie-amber.json](https://raw.githubusercontent.com/mvarian/t3-classic-mac-themes/main/themes/apple-iie-amber.json) |
| [Apple IIGS (Color)](themes/apple-iigs.json) | GS/OS Finder with a periwinkle desktop, yellow folders, four-line title bars and Shaston 640 lettering | [apple-iigs.json](https://raw.githubusercontent.com/mvarian/t3-classic-mac-themes/main/themes/apple-iigs.json) |
| [Lisa Office System](themes/lisa-office-system.json) | Inverted title tabs, vertical pinstripes, wide pixel lettering and stacked stationery | [lisa-office-system.json](https://raw.githubusercontent.com/mvarian/t3-classic-mac-themes/main/themes/lisa-office-system.json) |
| [Macintosh System 1](themes/macintosh-system-1.json) | Compact 1984 Finder styling, six-line title bars, a dithered desktop and Control Panel frames | [macintosh-system-1.json](https://raw.githubusercontent.com/mvarian/t3-classic-mac-themes/main/themes/macintosh-system-1.json) |
| [Apple II DeskTop](themes/apple-ii-desktop.json) | Monochrome 8-bit windows, outlined folder icons and narrow double-resolution lettering | [apple-ii-desktop.json](https://raw.githubusercontent.com/mvarian/t3-classic-mac-themes/main/themes/apple-ii-desktop.json) |
| [System 6.0.8](themes/system-6-0-8.json) | Compact Mac styling with checkerboard borders, white-on-black selections and crisp six-line title bars | [system-6-0-8.json](https://raw.githubusercontent.com/mvarian/t3-classic-mac-themes/main/themes/system-6-0-8.json) |
| [Newton MessagePad](themes/newton-messagepad.json) | Sage LCD, ruled note paper, note dividers and rounded ink controls | [newton-messagepad.json](https://raw.githubusercontent.com/mvarian/t3-classic-mac-themes/main/themes/newton-messagepad.json) |
| [NeXTSTEP 3.3](themes/nextstep.json) | Slate-purple Workspace desktop, black title bars, beveled gray menus and dimpled scrollbars | [nextstep.json](https://raw.githubusercontent.com/mvarian/t3-classic-mac-themes/main/themes/nextstep.json) |
| [Mac OS 7.6.1](themes/mac-os-7-6-1.json) | Striped title bars, pixel lettering, black window frames, blue selections and stippled scroll tracks | [mac-os-7-6-1.json](https://raw.githubusercontent.com/mvarian/t3-classic-mac-themes/main/themes/mac-os-7-6-1.json) |
| [Mac OS 8](themes/mac-os-8.json) | Platinum gray panels, raised controls, inset fields and lavender selections | [mac-os-8.json](https://raw.githubusercontent.com/mvarian/t3-classic-mac-themes/main/themes/mac-os-8.json) |
| [Mac OS 9](themes/mac-os-9.json) | Platinum bevels, an indigo desktop, lavender selections and ridged scroll thumbs | [mac-os-9.json](https://raw.githubusercontent.com/mvarian/t3-classic-mac-themes/main/themes/mac-os-9.json) |
| [Mac OS X Aqua](themes/mac-os-x-aqua.json) | Early Aqua pinstripes, glassy blue controls, translucent menus and a flowing blue desktop | [mac-os-x-aqua.json](https://raw.githubusercontent.com/mvarian/t3-classic-mac-themes/main/themes/mac-os-x-aqua.json) |

## Installation

1. Download the JSON files for your preferred themes and save them in the T3 Code themes folder. On macOS the default location is `~/.t3/userdata/themes/`.
2. In T3 Code, open **Settings → Appearance** and set the mode to **Auto**, then select the theme by name. Auto lets each theme use the appearance it declares: **Dark** for **Apple //e** and **Apple //e (Amber)**, **Light** for every other theme. A fixed Light or Dark mode overrides that and the theme will not look right.
3. If a theme is missing, check that the filename ends in `.json` and restart T3 Code.

To install all themes from a local checkout on macOS, run these commands at the repository root. The copy command asks before replacing an existing file.

```sh
mkdir -p "$HOME/.t3/userdata/themes"
cp -i themes/*.json "$HOME/.t3/userdata/themes/"
```

Switch between the themes in Appearance, or select **t3-code** to restore the default.

The two Apple //e themes recreate green and amber phosphor monitors. The 80-column look adapts to your window width. The `]` prompt is decorative and never becomes part of your message. Code, diffs and alerts retain their colors.

System 6.0.8 takes its cues from the monochrome Macintosh SE. It keeps T3’s syntax highlighting, diffs and alerts in color so you can still distinguish their meaning.

## Typography

Lisa Office System uses Desk 83, a wide pixel font drawn for this collection using the same original glyph designs as Orchard 80.

Both Apple //e themes and Apple II DeskTop include Orchard 80, an original pixel font drawn for the collection and embedded as WOFF2. It appears in titles, headings and menus. The two text-mode themes use local monospace fonts for chat and code. DeskTop pairs proportional chat text with monospaced code.

Apple IIGS (Color) embeds the original Shaston 640 TrueType font by [Kreative Software](https://www.kreativekorp.com/software/fonts/apple2/) for titles and menus. The [Kreative Software Relay Fonts Free Use License](licenses/Shaston-FreeLicense.txt) is included in the theme. If you redistribute the font, keep it unmodified, include the license and credit, and distribute it free of charge.

Macintosh System 1, System 6.0.8 and Mac OS 7.6.1 include [Sysfont C by Alina Sava](https://fontsarena.com/sysfont-by-alina-sava/), a pixel font inspired by Chicago. The unmodified WOFF2 font is embedded in each of those themes with its [SIL Open Font License](licenses/Sysfont-OFL.txt). No system font installation is needed.

Newton MessagePad uses Noteworthy for handwritten headings when available, with Marker Felt and cursive fallbacks.

All themes fall back to common system fonts when a preferred local font is unavailable.

## Compatibility

Some styles depend on the structure of T3 Code's interface. When reporting a visual issue, include your T3 Code version and a screenshot with private information removed.
