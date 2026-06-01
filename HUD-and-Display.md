# HUD & Display

![Mini-Hud](https://github.com/kgbcupcake/nourished/blob/main/Assets/nourished-MiniHud.gif)

The Nourished HUD shows your six nutrient bars on screen while you play. It's fully customizable — you can move it, resize it, hide bars you don't need, and configure exactly when it appears.

---

## 🖱️ Edit Mode

Press **H** in-game to enter HUD edit mode.

While in edit mode you can:

- Drag the HUD anywhere on screen
- Anchor it to any corner
- Resize the display
- Preview how bars will look before confirming

Press **H** again or click **Save** to exit edit mode.

---

## ⚙️ Display Settings

All settings are available under **Options → Mod Options → Nourished → HUD & Display**.

---

### Hide Above Threshold

Hides a nutrient bar when it reaches or exceeds the set value.

| Value | Behavior |
|---|---|
| `1.0` | Disabled — bars always visible |
| `0.75` | Bars hide once the nutrient reaches 75% |
| `0.5` | Bars hide once the nutrient reaches 50% |

**Recommended:** Set to `0.75` so bars only appear when a nutrient needs attention.

---

### Also Show Above Threshold

Re-enables hidden bars if they're above a second threshold. Only active when **Hide Above Threshold** is set below `1.0`.

| Value | Behavior |
|---|---|
| `1.0` | Disabled — hidden bars stay hidden |
| `0.9` | Re-shows bars if the nutrient is above 90% |

> 💡 Use this to keep an eye on nutrients that are *almost* full while still hiding the healthy middle range.

---

### Reveal HUD on Nutrient Gain

When enabled, a nutrient bar temporarily appears whenever that nutrient increases from eating — even if it would normally be hidden by the threshold settings.

The bar fades out after ~2 seconds.

**Default:** On

---

### Show Zero Nutrients

Controls whether bars for nutrients at exactly 0% are shown.

- **On** — empty bars are always visible (useful for seeing what you haven't eaten)
- **Off** — bars only appear once you've eaten something in that group

**Default:** Off

---

### Vertical Layout

Displays bars in a vertical column instead of a horizontal row.

**Default:** Off

---

### HUD Background Opacity

Sets the transparency of the background behind the nutrient bars.

| Value | Behavior |
|---|---|
| `0.0` | Fully transparent — no background |
| `0.5` | Semi-transparent background |
| `1.0` | Fully opaque background |

**Default:** `0.0`

---

### Edit HUD Hotkey

The key used to enter HUD edit mode. Default is **H**. Can be rebound in the keybindings menu.

---

### Nutrient Bar Colors — Deluxe Editor

Opens a full color editor for customizing each nutrient bar individually. Accessible from the bottom of the HUD & Display config section.

---

## 💡 Recommended Setup

For a clean, uncluttered experience:

| Setting | Value |
|---|---|
| Hide Above Threshold | `0.75` |
| Also Show Above Threshold | `1.0` (disabled) |
| Reveal HUD on Nutrient Gain | On |
| Show Zero Nutrients | Off |
| Background Opacity | `0.0` |

This hides healthy bars, reveals them briefly when you eat, and keeps the screen clean the rest of the time.

---

## 📚 Related Pages

- [Getting Started](Getting-Started)
- [Configuration](Configuration)
- [Home](Home)
