# The wide scene

One wide 4:3 image with three phones in a fan. The slicing script cuts it into three panels, so the phones need clear gaps between them. Redoing one panel means regenerating the whole scene. For more than three screenshots, make a second scene.

## Background: mood, never icons

Describe the feel of abstract shapes. Image models take a literal reference literally: "sheet music" draws a staff with notes, "audio waveforms" draws graphs, "financial chart lines" draws axes and numbers. Use descriptions like "slow horizontal rhythmic curves with a soft glow, like long-exposure light trails" or "diffuse atmospheric streaks of color, no recognizable shapes". The phones carry the meaning.

## Prompt

```text
Create a single wide cinematic marketing banner for a [APP_TYPE] app. This is ONE continuous scene — not divided into sections or panels.

BACKGROUND: A single unified gradient flowing smoothly from [BRAND_COLOR] on the left to [BRAND_COLOR_DARK] on the right. The gradient must be completely smooth and continuous with NO color breaks, NO borders, NO visible divisions anywhere.

Over the gradient, add ONLY abstract atmospheric shapes: [BACKGROUND_MOOD]. These shapes must be:
- Large and sweeping, spanning the full image width
- Soft, blurred, and out of focus
- Pure abstract form — NO recognizable iconography of any kind
- NOT musical notation, NOT staff lines, NOT clefs, NOT notes, NOT instruments
- NOT charts, NOT graphs, NOT data visualizations, NOT axis labels
- NOT icons, NOT logos, NOT symbols, NOT text of any kind
- NOT identifiable objects of any kind from any domain

If you are unsure whether a shape is abstract enough, leave it out. Empty gradient is better than literal iconography.

PHONE ARRANGEMENT (CRITICAL — precise positioning):
Three phones arranged in a symmetrical fan formation, like cards fanned out in a hand:

- CENTER PHONE: Positioned dead center of the image. Facing straight toward the viewer, tilted back very slightly (about 5° backward tilt for subtle 3D perspective). This is the hero phone — it should be the most prominent and slightly in front of the other two. Shows the [CENTER_SCREENSHOT_DESCRIPTION].
- LEFT PHONE: Positioned to the left, angled about 20° inward (rotated clockwise so the top leans toward center). Tilted back slightly more than the center phone. Partially behind the center phone. Shows the [LEFT_SCREENSHOT_DESCRIPTION].
- RIGHT PHONE: Positioned to the right, angled about 20° inward (rotated counter-clockwise so the top leans toward center). Mirrors the left phone exactly. Partially behind the center phone. Shows the [RIGHT_SCREENSHOT_DESCRIPTION].

The phones should have noticeable spacing between them — enough that when the panoramic is sliced into thirds, you can clearly see the gap between the center phone and each side phone. No phones should overlap or touch each other. All three phones should be iPhone 15 Pro mockups with titanium frames, dynamic island visible, casting soft shadows.

Do not add ANY UI chrome, watermarks, labels, captions, taglines, signatures, or text of any kind anywhere in the image. The image must contain ONLY: smooth gradient + abstract mood shapes + 3 phones. Nothing else.
```

Attach the raw captures as references and say which goes on which phone.
