# Mod Integrations

Nourished includes dedicated integrations with select mods. Food from other mods is classified automatically through MarieLib — see the [MarieLib Compatibility Guide](https://github.com/kgbcupcake/MarieLib/wiki/Compatibility-Guide) for how auto-classification works.

---

## 🔧 Deep Integrations

These mods have dedicated code-level integrations — installing them alongside Nourished unlocks additional mechanics.

---

### ⚡ Peak Stamina

**Mod ID:** `peakstamina`

Your overall nutrition level directly affects Peak Stamina attributes. The integration uses your average nutrition across all five groups.

| Average Nutrition | Effect |
|---|---|
| **Above 75%** | Stamina regen +25%, Max stamina +10%, Penalty decay rate +30% |
| **25–75%** | No modifier |
| **Below 25%** | Stamina regen −25%, Max stamina −15%, Stamina usage +25% |

Toggles under **Mod Options → Nourished → Peak Stamina**:

- Enable stamina usage modifier
- Enable penalty decay modifier
- Enable exhaustion duration modifier

---

### 🌡️ Legendary Survival Overhaul (LSO)

**Mod ID:** `legendarysurvivaloverhaul`

Nourished connects your nutrition to LSO's temperature and health systems.

| Average Nutrition | Effect |
|---|---|
| **Above 75%** | Thermal resistance +5, Broken heart resilience +25% |
| **25–75%** | No modifier |
| **Below 25%** | Thermal resistance −3 |

Eating nutritious food also adds a small thirst saturation bonus through LSO's thirst system.

Toggles under **Mod Options → Nourished → LSO**:

- Enable thermal resistance modifier
- Enable broken heart resilience modifier
- Enable thirst saturation on eat

---

### 🧅 Spice of Life: Onion

**Mod ID:** `solonion`

Nourished reads Spice of Life: Onion's food diversity score and applies a health modifier.

| Diversity | Effect |
|---|---|
| **Above 75%** | Max health +15% |
| **25–75%** | No modifier |
| **Below 25%** | Max health −15% |

Toggles under **Mod Options → Nourished → Spice of Life**:

- Enable diversity health bonus
- Enable diversity penalty
- Enable heavy meal blocking

---

### 📖 Recipe Viewers — JEI / REI / EMI

Nourished injects nutrient bar tooltips into JEI, REI, and EMI. Hover over any food item to see which nutrient group it belongs to.

Activates automatically when any of these mods are installed (provided by MarieLib).

---

## 🤝 Automatic Food Mod Support

| Mod | Status |
|---|---|
| Farmer's Delight | ✅ Full |
| Pam's HarvestCraft 2 | ✅ Full |
| Create: Food | ✅ Full |
| Croptopia | ✅ Full |
| Farm & Charm | ✅ Full |
| Any mod with FoodProperties | ✅ Auto-classified |

For classification issues, see [MarieLib Diagnostics](https://github.com/kgbcupcake/MarieLib/wiki/Diagnostics-and-Tracing).

---

## 📚 Related Pages

- [Getting Started](Getting-Started)
- [Food Groups](Food-Groups)
- [Community Tags](Community-Tags)
- [MarieLib Compatibility Guide](https://github.com/kgbcupcake/MarieLib/wiki/Compatibility-Guide)
