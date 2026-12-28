# App Store screenshots

Make them from a web page you write: real, untouched captures inside a phone drawn in CSS, under headlines in the app's own fonts and colours, photographed by `agent-browser` at 1290x2796. Never use an image generator: it redraws the app and garbles its text.

- The user approves the exact text of the headlines.
- Fill the simulator with sample data from a script the repository keeps, and set the status bar to 9:41, so a retake looks the same. The capture already shows the Dynamic Island; don't draw one.
- Keep the page, the captures and a build script in `screenshots/` in the app's repository. One current set; Git has the old ones.
- A local page needs `agent-browser --allow-file-access`. Wait for `document.fonts.ready` before each picture, or the headline comes out in a system font.
- The website uses the same captures. A crop that sits straight on a background of the app's colour must be saved lossless, or a faint square shows.

Upload, if asked: [../asc/screenshots.md](../asc/screenshots.md).
