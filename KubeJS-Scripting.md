# KubeJS Scripting

Nourished has full KubeJS support. You can read and modify player nutrition, register custom nutrients and profiles, and react to nutrition events — all from `.js` scripts.

> KubeJS must be installed for any of this to work. Nourished's KubeJS integration loads automatically when both mods are present.

---

## 📁 Script Locations

| Script type | Folder |
|---|---|
| Reading/modifying player data, events | `kubejs/server_scripts/` |
| Registering nutrients, profiles, food classifications | `kubejs/startup_scripts/` |

---

## 📊 Reading Player Nutrition

Use the `NourishedAPI` binding in a server script.

```js
// server_scripts/nutrition_check.js

NourishedEvents.nutrientChanged(event => {
    const level = NourishedAPI.getNutrientLevel(event.player, "proteins")
    console.log(`${event.player.name}'s proteins: ${level}`)
})
```

### `NourishedAPI.getNutrientLevel(player, nutrientKey)`

Returns the player's current level for a nutrient as a float between `0.0` and `1.0`. Returns `-1.0` if the nutrient key doesn't exist.

```js
const proteins = NourishedAPI.getNutrientLevel(player, "proteins")
const grains   = NourishedAPI.getNutrientLevel(player, "grains")
const dairy    = NourishedAPI.getNutrientLevel(player, "dairy")
```

---

## ✏️ Modifying Player Nutrition

### `NourishedAPI.setNutrientLevel(player, nutrientKey, value)`

Directly sets a nutrient to an exact value. Clamped to `0.0`–`1.0`. **Does not fire a modifier event.**

```js
// Set proteins to 50%
NourishedAPI.setNutrientLevel(player, "proteins", 0.5)

// Zero out a nutrient (e.g. on death)
NourishedEvents.nutrientCritical(event => {
    if (event.nutrientKey === "grains") {
        NourishedAPI.setNutrientLevel(event.player, "grains", 0.0)
    }
})
```

---

## 📡 Server Events

All events run server-side. Subscribe in `server_scripts/`.

### `NourishedEvents.nutrientChanged`

Fires whenever any nutrient changes value.

```js
NourishedEvents.nutrientChanged(event => {
    // event.player     — the ServerPlayer
    // event.nutrientKey — which nutrient changed
    // event.oldValue   — previous value (0.0–1.0)
    // event.newValue   — new value (0.0–1.0)

    if (event.nutrientKey === "proteins" && event.newValue >= 0.9) {
        event.player.tell("Your protein intake is excellent!")
    }
})
```

### `NourishedEvents.nutrientCritical`

Fires once when a nutrient crosses below its critical threshold.

```js
NourishedEvents.nutrientCritical(event => {
    // event.player      — the ServerPlayer
    // event.nutrientKey — which nutrient went critical

    event.player.tell(`Warning: your ${event.nutrientKey} is critically low!`)
})
```

### `NourishedEvents.foodEaten`

Fires after a player eats a food item and gains nutrition.

```js
NourishedEvents.foodEaten(event => {
    // event.player      — the ServerPlayer
    // event.foodId      — item ID string (e.g. "minecraft:carrot")
    // event.nutrientKey — nutrient gained
    // event.amount      — how much was gained

    console.log(`${event.player.name} ate ${event.foodId} (+${event.amount} ${event.nutrientKey})`)
})
```

### `NourishedEvents.nutrientModifier` ⚡ Cancellable

Fires **before** a nutrient gain is applied. Modify the amount or cancel it entirely.

```js
NourishedEvents.nutrientModifier(event => {
    // event.player      — the ServerPlayer
    // event.foodId      — item ID string
    // event.nutrientKey — nutrient being applied
    // event.amount      — gain amount (read/write)
    // event.cancelled   — set to true to block the gain

    // Double all vegetable gains
    if (event.nutrientKey === "vegetables") {
        event.amount *= 2
    }

    // Block protein gains from a specific food
    if (event.foodId === "mymod:mystery_meat") {
        event.cancelled = true
    }
})
```

---

## 🚀 Startup Registration

Registration happens in `startup_scripts/`. These events run once at launch.

### Register a nutrient

```js
// startup_scripts/nutrients.js

onEvent("nourished.startup.register_nutrients", event => {
    event.registerNutrient({
        id: "spices",
        displayName: "Spices",
        color: 0xFFE8A020,
        decayRate: 0.0005,
        low: 0.25,
        excess: 0.9
    })
})
```

### Register a food classification

```js
onEvent("nourished.startup.register_nutrients", event => {
    event.registerFoodClassification("mymod:spicy_pepper", "spices", 0.08)
    event.registerFoodClassification("mymod:chili_flakes", "spices", 0.05)
})
```

### Register a diet profile

```js
onEvent("nourished.startup.register_profiles", event => {
    event.registerDietProfile({
        id: "hardcore",
        displayName: "Hardcore",
        decayRates: {
            proteins: 0.002,
            grains: 0.002,
            vegetables: 0.002
        },
        thresholds: {
            proteins: 0.4
        }
    })
})
```

### Register a food synergy *(not yet active)*

```js
onEvent("nourished.startup.register_profiles", event => {
    // Eating bread then cheese within 30 seconds gives a dairy bonus
    event.registerFoodSynergy("minecraft:bread", "minecraft:cheese", 30, "dairy", 0.1)
})
```

> Food synergies and milestones are registered but not yet active. They'll work in a future version.

---

## 💡 Tips

**Use `nutrientModifier` for dynamic rules.** It's the most powerful hook — anything you can check about a player (effects, equipment, location) can influence how much nutrition they gain.

**`setNutrientLevel` is direct.** It bypasses the modifier event and syncs immediately. Good for admin tools or death penalties. For gameplay mechanics, prefer modifying via `nutrientModifier`.

**Registration is startup-only.** You can't register new nutrients or profiles from server scripts — only from `startup_scripts/` using the startup events.

---

## 📚 Related Pages
- [API Reference](API-Reference)
- [Datapack Support](Datapack-Support)
- [Effects Reference](Effects-Reference)
- [Home](Home)
