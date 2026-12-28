# App Store screenshots

Real captures placed in a web page you write, photographed by the headless browser. No image generator: one redraws the app and garbles its text. The page, the captures and the build script live in `screenshots/` in the app's repository. Keep one current set; Git has the old ones.

1. **Headlines.** Draft one short headline per panel from the app and its listing, the main reason to download first. The user approves the exact text.
2. **Sample data.** Fill the simulator from a script the repository keeps, so every retake shows the same realistic data. No empty, loading or debug states.
3. **Capture** each screen that proves a headline into `raw/`. The capture already includes the Dynamic Island.

   ```bash
   xcrun simctl status_bar "$SIM" override --time 9:41 --batteryState charged \
     --batteryLevel 100 --cellularBars 4 --wifiBars 3 --operatorName ""
   xcrun simctl io "$SIM" screenshot screenshots/raw/practice.png
   ```

4. **Page.** Write `template.html`: a 1290x2796 body with one section per panel, shown by `?shot=N`. Use the app's own colours and its real font files. Draw the phone in CSS around the untouched capture: a dark rounded border and a shadow, nothing more. A panel may show something other than a phone, such as a big headline over a list, or art rendered by the app's own views. Base the layouts on store pages you can link to.
5. **Render** with a `build.sh` beside the page:

   ```bash
   ab() { agent-browser --session shots --allow-file-access "$@"; }
   ab set viewport 1290 2796 1
   for n in 1 2 3 4 5; do
     ab open "file://$here/template.html?shot=$n"
     ab wait --load load
     ab eval "document.fonts.ready.then(() => 1)"
     ab screenshot "$here/final/0$n.png"
   done
   ab close
   ```

6. **Check** every panel at full size for clipped text and a missing font, then show the user.
7. **Upload**, if asked, from `final/`: see [../asc/screenshots.md](../asc/screenshots.md).

The website uses the same captures, resized, in the same CSS phone. A crop that sits straight on a background of the app's colour must be saved lossless, or a faint square shows.
