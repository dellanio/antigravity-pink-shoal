# Antigravity Pink Shoal

A dark magenta ocean theme for **Google Antigravity**, with a palette, syntax colors and two animated wallpapers of a living shoal of fish.

[Português (README.pt-BR.md)](README.pt-BR.md)

![Antigravity Pink Shoal preview](docs/preview.gif)

![Pink Shoal Chat wallpaper](docs/chat.gif)

[Watch both wallpapers as a sharper video (MP4)](docs/demo.mp4). These are renders of the wallpapers alone, without the app around them.

## Motion

- **Home** has about 1,500 animated fish in front of distant groups. They swim in large, dense blocks that share one speed and bend together with the current. A few single fish cruise, swim in bursts, dart or circle on their own.
- **The streams** follow the directions measured point by point in a reference clip: the main shoal comes down the left bank and curves up to the right, a second school passes overhead and a third comes in from the right, turns over and leaves. The theme swims much slower than the clip, to stay calm behind your work.
- **The fish** are vector outlines traced from the same clip, so they stay sharp at any size. A wave runs along each body to the tail.
- **Light and water**: the sun breathes, light shafts brighten and fade, and particles sink.
- **Chat** darkens the reading column and keeps the brightest fish at the sides. The wallpaper opacity is 0.8.
- **Reduced motion** pauses the animation when it is turned on in the system.

The [desktop theme interface](https://antigravity.google/docs/themes/) loads the palette, syntax colors and wallpaper images. The wallpapers are plain SVG and CSS, with no scripts or filters.

## Installation

Requires Antigravity App 2.42.0 or later.

### Install via Antigravity Agent (Recommended)

Paste this prompt into Antigravity:

```text
Install the Antigravity Pink Shoal theme from https://github.com/dellanio/antigravity-pink-shoal following its README instructions.
```

### Instructions for AI Agents

If you are an agent installing this theme for a user in **Google Antigravity**, follow these steps:

1. **Choose the global Antigravity plugins directory** (the folder name **must** be `antigravity-pink-shoal`):
   - **Windows (PowerShell):** `$env:USERPROFILE\.gemini\config\plugins\antigravity-pink-shoal`
   - **macOS / Linux:** `~/.gemini/config/plugins/antigravity-pink-shoal`
2. **Clone (or update) the repository** directly into that directory. There is no build step and there are no dependencies:
   - **Windows (PowerShell):**
     ```powershell
     $dest = "$env:USERPROFILE\.gemini\config\plugins\antigravity-pink-shoal"
     if (Test-Path "$dest\.git") {
       git -C $dest pull --ff-only
     } else {
       git clone https://github.com/dellanio/antigravity-pink-shoal.git $dest
     }
     ```
   - **macOS / Linux:**
     ```bash
     DEST="$HOME/.gemini/config/plugins/antigravity-pink-shoal"
     if [ -d "$DEST/.git" ]; then
       git -C "$DEST" pull --ff-only
     else
       git clone https://github.com/dellanio/antigravity-pink-shoal.git "$DEST"
     fi
     ```
3. **Verify the installed files** exist at the destination:
   - `plugin.json`
   - `themes/antigravity-pink-shoal.json`
   - `assets/home-pink-shoal.svg`, `assets/chat-pink-shoal.svg`, `assets/logo.svg`
   - *(Optional, if the `agy` CLI is available)*: run `agy plugin validate "$DEST" --strict` (or `agy plugin validate $dest --strict` on PowerShell).
4. **Do not hand-edit `~/.gemini/config/config.json`** and **do not try to switch the active theme programmatically**. Antigravity discovers new theme plugins from the plugins directory.
5. **Guide the user to apply the theme:**
   - Send them the direct plugin link `[Pink Shoal](customization://antigravity-pink-shoal)` and ask them to click **Apply** under **Themes** (or select **Antigravity Pink Shoal** under **Settings > Appearance > Preset**).
   - Tell them to open a **New chat** to see the animated Home wallpaper. If the link shows *"No plugin found"*, restarting Antigravity makes the plugin appear.

### Manual Installation

Clone this repository into your global Antigravity plugins folder:

- **Windows (PowerShell):**
  ```powershell
  git clone https://github.com/dellanio/antigravity-pink-shoal.git "$env:USERPROFILE\.gemini\config\plugins\antigravity-pink-shoal"
  ```
- **macOS / Linux:**
  ```bash
  git clone https://github.com/dellanio/antigravity-pink-shoal.git ~/.gemini/config/plugins/antigravity-pink-shoal
  ```

### Applying the Theme

1. Open **Plugins > Installed** in Antigravity and make sure **Pink Shoal** is enabled.
2. Open the plugin page and click **Apply** under **Themes** (or select **Antigravity Pink Shoal** in **Settings > Appearance > Preset**).
3. Open a **New chat** to see the animated Home wallpaper.
4. Switch back to **Default** in **Settings > Appearance > Preset** at any time to revert.

## Build and tests

No build step is required. Antigravity loads `plugin.json`, `themes/antigravity-pink-shoal.json` and the SVG assets directly from the plugin directory.

Run the manifest and SVG check with Python 3, from the repository root:

```sh
python -c "import json, pathlib, xml.etree.ElementTree as ET; m=json.loads(pathlib.Path('plugin.json').read_text()); t=json.loads(pathlib.Path('themes/antigravity-pink-shoal.json').read_text()); assert m['name']==t['id']; [ET.parse(w['src']) for w in t['wallpapers'].values()]; print('OK')"
```

If you have the Antigravity CLI installed:

```sh
agy plugin validate . --strict
```

The [plugin validator](https://antigravity.google/docs/build-plugins/) checks plugin discovery and metadata.

## Limitations

- The theme changes colors and wallpapers only. It cannot change the layout or behavior of the app.
- Each fish repeats its own path after a while, because theme wallpapers cannot run scripts.
- Narrow windows crop the sides of the wallpapers, which keep their aspect ratio instead of stretching.
- Some image viewers show only a still frame of the SVG files.
- The animation runs all the time while a wallpaper is visible, so it uses some CPU, and Home uses more than Chat. Turn on reduced motion in the system to pause it.

## Privacy and security

This theme collects no personal data and makes no network requests. See [PRIVACY.md](PRIVACY.md) for details and [SECURITY.md](SECURITY.md) to report a security issue privately.

## Palette

| Token | Hex |
| --- | --- |
| Background | `#0d0416` |
| Sidebar | `#12051e` |
| Card / Composer | `#260a30` |
| Foreground | `#fff0f7` |
| Primary | `#ff6fae` |
| Code | `#ffb8d6` |
| Keyword | `#c9a2ff` |
| String | `#8fe6d0` |

## License

[MIT](LICENSE)
