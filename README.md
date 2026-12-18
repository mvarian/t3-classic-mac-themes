# Classic Mac themes for T3 Code

[Mac OS 8](themes/mac-os-8.json) brings the Platinum look to T3 Code. It pairs a white conversation area with ridged title bars, beveled controls, inset text fields and lavender selections.

## Install Mac OS 8

1. Download [mac-os-8.json](https://raw.githubusercontent.com/mvarian/t3-classic-mac-themes/main/themes/mac-os-8.json) and save it in the T3 Code themes folder. On macOS the default location is `~/.t3/userdata/themes/`.
2. Open **Settings → Appearance** in T3 Code, select **Mac OS 8** and choose **Light**.
3. If the theme is missing from the list, restart T3 Code and check that the filename ends in `.json`.

From a local checkout on macOS, you can install the file with these commands. The copy command asks before replacing an existing theme.

```sh
mkdir -p "$HOME/.t3/userdata/themes"
cp -i themes/mac-os-8.json "$HOME/.t3/userdata/themes/"
```

To switch back, choose **t3-code** or another theme in Appearance.

## Compatibility

The theme is a single JSON file with embedded CSS. It uses locally available fonts, with fallbacks for systems without Geneva, Lucida Grande or Monaco. No fonts or images need to be downloaded separately.

Some styles depend on the structure of T3 Code's interface. When reporting a visual issue, include your T3 Code version and a screenshot with private information removed.
