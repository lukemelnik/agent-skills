# App Store screenshots

One method: real captures, one generated wide scene of three phones, then `scripts/slice_panoramic.py` cuts the scene into panels and draws the headlines itself. The text is exact and the fonts are the app's own. Everything for a set lives in `screenshots/<version>/` in the app's repository.

1. **Headlines.** From the app and its listing, draft 3 pairs of one big word and a short line under it ("SPLITS" / "BEFORE THE SONG BLOWS UP"). The first carries the main reason to download. The user approves the exact text.
2. **Capture** each screen that proves a headline into `raw/`, with realistic data and no empty, loading or debug states. Set a clean status bar first:

   ```bash
   xcrun simctl status_bar "$UDID" override --time "9:41" --batteryState charged \
     --batteryLevel 100 --cellularBars 4 --wifiBars 3 --operatorName ""
   xcrun simctl io "$UDID" screenshot screenshots/<version>/raw/01.png
   ```

3. **Wide scene.** Generate one image of three phones showing the raw captures, with the prompt in [layouts/centered-spread.md](layouts/centered-spread.md), and save it as `enhanced/panoramic.png`. This is the only generated step, and it needs an image tool that takes the captures as references. Without one, stop and ask the user for the image. Compare every phone's screen with its capture and reject a scene where the app was redrawn or changed.
4. **Config.** Write `config.md` beside it. Font paths are relative to where you run the script; a font it can't find is silently replaced by a system font, so look at the result.

   ```md
   style: centered-spread
   font_big: path/to/Bold.ttf
   font_small: path/to/Regular.ttf

   ## 01
   panel: 1
   raw: raw/01.png
   big: SPLITS
   small: BEFORE THE SONG BLOWS UP
   ```

5. **Slice.** `python3 <this skill>/scripts/slice_panoramic.py --version-dir screenshots/<version>` writes `final/01.png` and so on at 1290x2796 (`--display 6.9` for 1320x2868). It needs Pillow; `--help` lists the rest, and the sizing keys are in the script's `Config`.
6. **Check** every panel for clipped text and a cut-off phone, then show the user.
7. **Upload**, if asked, from `final/`: see [../asc/screenshots.md](../asc/screenshots.md).
