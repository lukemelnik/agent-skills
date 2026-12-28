---
name: app-icon-assets
description: "Create or replace a macOS AppIcon.appiconset from a PNG, JPEG or webp: background removal, sizing, Contents.json. Also fixes an oversized or stale Dock icon."
---

# App Icon Assets

Copy the source image into the repo so the icon can be regenerated, then run:

```bash
python3 ~/agent-skills/skills/app-icon-assets/scripts/generate_app_icon.py \
  --source Assets/IconSource/icon.jpeg \
  --output Sources/App/Assets.xcassets/AppIcon.appiconset \
  --prefix app-icon \
  --artwork-scale 0.88
```

- It needs Pillow and NumPy.
- If the icon looks bigger than its Dock neighbours, use an `--artwork-scale` of 0.84 to 0.90.
- Look at the 1024px PNG before rebuilding.

If the Dock still shows the old icon after a rebuild, check the compiled `.icns`, then refresh the caches:

```bash
APP=".build/xcode/Build/Products/Debug/AppName.app"
pkill -x AppName || true
touch "$APP"
/System/Library/Frameworks/CoreServices.framework/Versions/Current/Frameworks/LaunchServices.framework/Versions/Current/Support/lsregister -f -R -trusted "$APP"
qlmanage -r cache >/dev/null 2>&1 || true
killall Dock || true
open -n "$APP"
```
