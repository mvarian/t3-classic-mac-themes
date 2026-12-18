# Classic Mac themes for T3 Code

Two light themes for T3 Code on desktop and web. Each download is a self-contained JSON file.

| Theme | Look and feel | Download |
| --- | --- | --- |
| [Mac OS 7.6.1](themes/mac-os-7-6-1.json) | Striped title bars, pixel lettering, black window frames, blue selections and stippled scroll tracks | [mac-os-7-6-1.json](https://raw.githubusercontent.com/mvarian/t3-classic-mac-themes/main/themes/mac-os-7-6-1.json) |
| [Mac OS 8](themes/mac-os-8.json) | Platinum gray panels, raised controls, inset fields and lavender selections | [mac-os-8.json](https://raw.githubusercontent.com/mvarian/t3-classic-mac-themes/main/themes/mac-os-8.json) |

## Installation

1. Download either or both JSON files and save them in the T3 Code themes folder. On macOS the default location is `~/.t3/userdata/themes/`.
2. In T3 Code, open **Settings → Appearance**, choose **Light** and select **Mac OS 7.6.1** or **Mac OS 8**.
3. If a theme is missing, check that the filename ends in `.json` and restart T3 Code.

To install both from a local checkout on macOS, run these commands at the repository root. The copy command asks before replacing an existing file.

```sh
mkdir -p "$HOME/.t3/userdata/themes"
cp -i themes/mac-os-7-6-1.json themes/mac-os-8.json "$HOME/.t3/userdata/themes/"
```

Switch between the themes in Appearance, or select **t3-code** to restore the default.

## Typography

Mac OS 7.6.1 includes [Sysfont C by Alina Sava](https://fontsarena.com/sysfont-by-alina-sava/), a pixel font inspired by Chicago. The unmodified WOFF2 font is embedded in the theme with its [SIL Open Font License](licenses/Sysfont-OFL.txt). No system font installation is needed.

Both themes use local fonts such as Geneva and Monaco when available and fall back to common system fonts.

## Compatibility

Some styles depend on the structure of T3 Code's interface. When reporting a visual issue, include your T3 Code version and a screenshot with private information removed.
