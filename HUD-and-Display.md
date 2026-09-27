# HUD & Display

Nourished includes a **dynamic nutrient HUD**, a **dynamic Diet Screen**, and separate calorie-history and activity-log overlays. Client-side settings control their visibility and layout.

---

## 🖥️ Dynamic Nutrient HUD

The dynamic HUD is Nourished’s default nutrient display. It uses an editable panel layout that can be moved and resized, and adjusts to the nutrients currently being displayed. You can also customize its content scale, padding, orientation, visibility, and colors.

### Edit the HUD

Press **H** (default key) to enter HUD edit mode. Drag the panel to reposition it and use the resize handles to adjust its bounds. The edit screen also provides controls for content scale and padding. Press **H** again or **Esc** to exit.

You can change the keybind in Minecraft's Controls settings.

### HUD settings

Open **Options → Mod Options → Nourished → HUD & Display** to adjust client display options. Available settings include:

| Setting | What it does | Default |
|---|---|---|
| **Hide Above Threshold** | Hides non-zero bars at or above the selected nutrient level. Set to `1.0` to disable hiding. | `1.0` |
| **Also Show Above Threshold** | Makes bars visible again at or above this level, even if the hide threshold would hide them. Set to `1.0` to disable. | `1.0` |
| **Show Zero Nutrients** | Includes bars whose value is at or near zero. | Off |
| **Reveal on Nutrient Gain** | Temporarily reveals a nutrient bar when that nutrient increases, even if threshold settings would hide it. | On |
| **Vertical Layout** | Changes the arrangement of the nutrient bars. | Off |
| **HUD Background Opacity** | Adjusts the HUD panel background transparency. | About 80% |
| **Classic HUD Renderer** | Switches from the dynamic HUD to the earlier classic renderer. | Off |

For example, setting **Hide Above Threshold** to `0.75` hides a non-zero bar when it reaches 75% or higher. **Also Show Above Threshold** can make bars visible again at or above its selected level.

### Nutrient colors

Use Nourished’s nutrient color editor to customize bar colors.

---

## 📋 Dynamic Diet Screen

The dynamic Diet Screen is Nourished’s default nutrition overview. Its panels can display nutrient bars, balance information, calories, recent meals, food suggestions, and active effects. You can configure which panels appear and edit their layout.

Press **N** (default key) to open the Diet Screen, or use the Nourished inventory button if enabled.

Press **J** (default key) while the Diet Screen is open to enter edit mode. Drag the screen or its panels to reposition them, and use the resize handles to adjust their bounds. Press **J** again or **Esc** to exit. When enabled, you can also drag nutrient rows to change their order.

> **Legacy renderer:** The Classic Diet Screen is legacy code starting with Nourished **0.2.8-beta**. The dynamic Diet Screen is the default and recommended interface.

The Diet Screen keybind and client layout settings can be changed in Minecraft's Controls settings and Nourished's configuration screen.

---

## 📊 Calorie History and Activity Log

Nourished also provides separate HUD panels for calorie history and tracked activity.

| Overlay | Default edit key | Visibility setting |
|---|---|---|
| Calorie History HUD | **C** | Enable Calorie History HUD |
| Activity Log HUD | **K** | Enable Activity Log HUD |

Press the listed key to enter that panel's edit mode. You can change the keybinds in Minecraft's Controls settings.

---

## 📚 Related Pages

- [Getting Started](Getting-Started)
- [Configuration](Configuration)
- [Food Groups](Food-Groups)
- [Effects Reference](Effects-Reference)