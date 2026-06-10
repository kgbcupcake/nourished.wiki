# HUD & Display

The Nourished HUD shows your five nutrient bars on screen while you play. It's fully customizable — move it, resize it, hide bars you don't need, and configure exactly when it appears.

---

## 🖱️ Edit Mode

Press **H** in-game to enter HUD edit mode.

While in edit mode you can:

- Drag the HUD anywhere on screen
- Anchor it to any corner
- Resize the display
- Preview how bars will look before confirming

Press H again or click Save to exit edit mode.

---

## ⚙️ Display Settings

All settings are available under **Options → Mod Options → Nourished → HUD & Display**.

### Hide Above Threshold

Hides a nutrient bar when it reaches or exceeds the set value.

| Value | Behavior |
|---|---|
| `1.0` | Disabled — bars always visible |
| `0.75` | Bars hide once the nutrient reaches 75% |
| `0.5` | Bars hide once the nutrient reaches 50% |

**Recommended:** Set to `0.75` so bars only appear when a nutrient needs attention.

### Also Show Above Threshold

Re-enables hidden bars if they're above a second threshold. Only active when Hide Above Threshold is set below `1.0`.

### Reveal HUD on Nutrient Gain

When enabled, a nutrient bar temporarily appears whenever that nutrient increases from eating — even if hidden by threshold settings. The bar fades out after ~2 seconds.

**Default:** On

### Show Zero Nutrients

Controls whether bars for nutrients at exactly 0% are shown.

**Default:** Off

### Vertical Layout

Displays bars in a vertical column instead of a horizontal row.

**Default:** Off

### HUD Background Opacity

| Value | Behavior |
|---|---|
| `0.0` | Fully transparent |
| `0.5` | Semi-transparent |
| `1.0` | Fully opaque |

**Default:** `0.0`

### Nutrient Bar Colors

Opens a color editor for customizing each nutrient bar individually.

---

## 💡 Recommended Setup

| Setting | Value |
|---|---|
| Hide Above Threshold | `0.75` |
| Also Show Above Threshold | `1.0` (disabled) |
| Reveal HUD on Nutrient Gain | On |
| Show Zero Nutrients | Off |
| Background Opacity | `0.0` |

---

## 📚 Related Pages

- [Getting Started](Getting-Started)
- [Configuration](Configuration)
- [Food Groups](Food-Groups)
