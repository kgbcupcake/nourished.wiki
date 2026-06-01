# Compatibility Guide

Nourished is built to work with any mod that adds food — automatically, without configuration. This page covers how that works, what deep integrations exist, and how to add compat for your own mod.

---

## 🤖 Automatic Compatibility

When Nourished loads, it scans every installed food mod and classifies its items using a multi-stage pipeline:

1. **Community tags** — checks for standard `c:foods/*` tags on items
2. **Keyword matching** — analyzes item names for food-related terms
3. **Recipe inheritance** — looks at what ingredients go into a recipe
4. **Namespace grouping** — clusters items from the same mod together
5. **Fallback** — unrecognizable items are left unclassified

This means most food mods work out of the box without any manual setup. The Compat tab in **Mod Options → Nourished → Compat** shows every detected mod and its classification status.

> The more tags a mod's items have (especially `c:foods/*` tags), the better Nourished classifies them. Mods without tags fall back to keyword and recipe analysis.

---

## 🔧 Deep Integrations

These mods have dedicated code-level integrations — installing them alongside Nourished unlocks additional mechanics.

---

### ⚡ Peak Stamina

**Mod ID:** `peakstamina`

Your overall nutrition level directly affects Peak Stamina attributes. The integration uses your average nutrition across all groups.

| Average Nutrition | Effect |
|---|---|
| **Above 75%** | Stamina regen +25%, Max stamina +10%, Penalty decay rate +30% |
| **25–75%** | No modifier |
| **Below 25%** | Stamina regen −25%, Max stamina −15%, Stamina usage +25% |

If the stamina usage and exhaustion duration modules are enabled in config, those are also affected.

Individual toggles under **Mod Options → Nourished → Peak Stamina**:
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

Eating nutritious food also adds a small **thirst saturation** bonus through LSO's thirst system.

Toggles under **Mod Options → Nourished → LSO**:
- Enable thermal resistance modifier
- Enable broken heart resilience modifier
- Enable thirst saturation on eat

---

### 🧅 Spice of Life: Onion

**Mod ID:** `solonion`

Nourished reads Spice of Life: Onion's **food diversity score** and applies a health modifier based on how varied your recent diet is.

| Diversity | Effect |
|---|---|
| **Above 75%** | Max health +15% |
| **25–75%** | No modifier |
| **Below 25%** | Max health −15% |

Toggles under **Mod Options → Nourished → Spice of Life**:
- Enable diversity health bonus
- Enable diversity penalty
- Enable heavy meal blocking (uses SOL: Onion's nutrition threshold)

---

### 📖 Recipe Viewers — JEI / REI / EMI

Nourished injects nutrient bar tooltips directly into JEI, REI, and EMI item views. Hover over any food item in a recipe viewer to see which nutrient group it belongs to and how much it fills the bar.

No configuration needed — it activates automatically when any of these mods are installed.

---

### 📜 KubeJS

Nourished includes a full KubeJS integration for scripting nutrition events and registering content from scripts. See the [KubeJS Scripting](KubeJS-Scripting) page for the full reference.

---

## 🗂️ The Compat Tab

Open **Mod Options → Nourished → Compat** to see Nourished's full view of installed mods — which ones are recognized, which category they're in, and whether any conflicts are detected.

From this tab you can also toggle built-in code compat and tag-based compat per mod, and open the datapack folder to add manual overrides.

---

## 🔌 Adding Compat for Your Mod

### Option 1 — Ship a compat file with your mod

Create `data/<your_modid>/nourished_compat.json` in your mod's resources. Nourished picks this up automatically when both mods are installed:

```json
{
  "entries": [
    {
      "modId": "yourmod",
      "displayName": "Your Mod",
      "category": "FOOD_MOD",
      "namespaces": ["yourmod"],
      "providesFoodTags": true
    }
  ]
}
```

| Field | Description |
|---|---|
| `modId` | Your mod's ID |
| `category` | `FOOD_MOD`, `FARMING_MOD`, or `SURVIVAL_OVERHAUL` |
| `namespaces` | Item namespaces Nourished should attribute to your mod |
| `providesFoodTags` | `true` if your items use `c:foods/*` tags |
| `handlesOwnNutrition` | `true` if your mod manages its own nutrition system |

### Option 2 — Datapack override

Modpack authors can drop `config/nourished/compat_overrides.json` to override any compat entry without touching mod files. Same format as above.

### Option 3 — Java API

Register compat programmatically during mod init:

```java
CompatDefinition compat = CompatDefinition.builder("yourmod")
    .category(CompatDefinition.CompatCategory.FOOD_MOD)
    .addFoodTagMapping(ResourceLocation.parse("yourmod:special_fruit"), "fruits")
    .build();

NourishedAPI.registerCompatEntry(compat);
```

See the [API Reference](API-Reference) for details.

---

## ⚠️ Survival Overhaul Mods

Mods categorized as `SURVIVAL_OVERHAUL` (like Legendary Survival Overhaul, TerraFirmaCraft, etc.) often manage their own hunger and health systems. Nourished detects these automatically and may disable certain effects or decay modules to avoid conflicts.

If you're running a survival overhaul and something isn't working as expected, check **Mod Options → Nourished → Compat** — the conflict status is shown per mod.

---

## 📚 Related Pages
- [Datapack Support](Datapack-Support)
- [API Reference](API-Reference)
- [KubeJS Scripting](KubeJS-Scripting)
- [Getting Started](Getting-Started)
- [Home](Home)
