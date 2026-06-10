# Configuration

Nourished is designed to work out of the box with minimal setup. Most players will never need to edit configuration files manually.

💡 **Tip:** Almost every setting can be changed in-game through Cloth Config.

---

## 🎮 Opening the Configuration Menu

**Options → Mod Options → Nourished**

---

## 🖥️ HUD & Display

The nutrition HUD is fully customizable. See [HUD & Display](HUD-and-Display) for all options.

Press **H** in-game to enter HUD edit mode.

---

## 🥗 Nutrition System

Nourished tracks five nutritional groups:

| Nutrient | Description |
|---|---|
| 🌾 Grains | Bread, rice, pasta, baked goods |
| 🥦 Vegetables | Crops, greens, vegetables |
| 🥩 Proteins | Meat, fish, eggs, protein-rich foods |
| 🍎 Fruits | Fruit and fruit-based foods |
| 🥛 Dairy | Milk, cheese, yogurt, butter |

Maintaining a balanced diet provides passive bonuses while neglecting categories may result in penalties.

---

## ⚙️ Module Toggles

Every Nourished feature can be toggled independently:

- Nutrition decay
- Effects (buffs and penalties)
- HUD display
- Toasts and notifications
- Calorie tracking
- Diet Screen
- Raw food penalties
- Eating at full hunger (`blockHeavyMeals`, `blockLightFood`)

Modpack authors can lock modules server-side via datapack. See [Datapack Support](Datapack-Support).

---

## ⚙️ Scanner & Cache Data

Nourished uses MarieLib's scanner to classify foods. Generated data is stored in:

```
config/nourished/
```

### Rebuilding Classification Data

If classifications appear outdated after updating:

1. Delete `config/nourished/scanner_spec.json`
2. Launch Minecraft and load into your world
3. Run `/nourished invalidatecache`
4. Rejoin the world

⚠️ Recommended after updating between 0.2.x beta versions.

For scanner diagnostics, see the [MarieLib wiki](https://github.com/kgbcupcake/MarieLib/wiki/Diagnostics-and-Tracing).

---

## 📦 Datapack Overrides

Override nutrient classifications immediately through datapacks — no mod update required. See [Datapack Support](Datapack-Support).

---

## 🔧 Troubleshooting

**Food shows incorrect nutrients**

1. Rebuild scanner data (see above)
2. Check for conflicting datapack overrides
3. Run `/nourished debug held` — see [MarieLib Diagnostics](https://github.com/kgbcupcake/MarieLib/wiki/Diagnostics-and-Tracing)
4. Report the item on GitHub

**HUD isn't visible**

- Verify HUD is enabled in config
- Check hide-threshold settings
- Press H and reposition the HUD

---

## 📚 Related Pages

- [HUD & Display](HUD-and-Display)
- [Effects Reference](Effects-Reference)
- [Datapack Support](Datapack-Support)
