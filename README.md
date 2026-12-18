# Classic Mac themes for T3 Code

Three light themes for T3 Code on desktop and web. Each download is a self-contained JSON file.

| Theme | Look and feel | Download |
| --- | --- | --- |
| [System 6.0.8](themes/system-6-0-8.json) | Compact Mac styling with checkerboard borders, white-on-black selections and crisp six-line title bars | [system-6-0-8.json](https://raw.githubusercontent.com/mvarian/t3-classic-mac-themes/main/themes/system-6-0-8.json) |
| [Mac OS 7.6.1](themes/mac-os-7-6-1.json) | Striped title bars, pixel lettering, black window frames, blue selections and stippled scroll tracks | [mac-os-7-6-1.json](https://raw.githubusercontent.com/mvarian/t3-classic-mac-themes/main/themes/mac-os-7-6-1.json) |
| [Mac OS 8](themes/mac-os-8.json) | Platinum gray panels, raised controls, inset fields and lavender selections | [mac-os-8.json](https://raw.githubusercontent.com/mvarian/t3-classic-mac-themes/main/themes/mac-os-8.json) |

## Installation

1. Download the JSON files for your preferred themes and save them in the T3 Code themes folder. On macOS the default location is `~/.t3/userdata/themes/`.
2. In T3 Code, open **Settings → Appearance**, choose **Light** and select **System 6.0.8**, **Mac OS 7.6.1** or **Mac OS 8**.
3. If a theme is missing, check that the filename ends in `.json` and restart T3 Code.

To install all three from a local checkout on macOS, run these commands at the repository root. The copy command asks before replacing an existing file.

```sh
mkdir -p "$HOME/.t3/userdata/themes"
cp -i themes/system-6-0-8.json themes/mac-os-7-6-1.json themes/mac-os-8.json "$HOME/.t3/userdata/themes/"
```

Switch between the themes in Appearance, or select **t3-code** to restore the default.

System 6.0.8 takes its cues from the monochrome Macintosh SE. It keeps T3’s syntax highlighting, diffs and alerts in color so you can still distinguish their meaning.

## Typography

System 6.0.8 and Mac OS 7.6.1 include [Sysfont C by Alina Sava](https://fontsarena.com/sysfont-by-alina-sava/), a pixel font inspired by Chicago. The unmodified WOFF2 font is embedded in each of those themes with its [SIL Open Font License](licenses/Sysfont-OFL.txt). No system font installation is needed.

All three themes use local fonts such as Geneva and Monaco when available and fall back to common system fonts.

## Compatibility

Some styles depend on the structure of T3 Code's interface. When reporting a visual issue, include your T3 Code version and a screenshot with private information removed.
