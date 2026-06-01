# API Reference

Nourished exposes a public Java API for mod authors who want to read player nutrition state, register custom nutrients or effects, or hook into the nutrition system programmatically.

> This page is for **mod developers**. If you just want to add food classifications or effects without writing code, see [Datapack Support](Datapack-Support).

---

## 🔗 Depending on Nourished

Add Nourished as a dependency in your `build.gradle`:

```groovy
dependencies {
    compileOnly "dev.maire:nourished:<version>"
}
```

And declare the dependency in your `mods.toml`:

```toml
[[dependencies.yourmod]]
    modId = "nourished"
    type = "required"
    versionRange = "[0.2,)"
    ordering = "AFTER"
    side = "BOTH"
```

All public API is under the `dev.maire.nourished.api` package. **Never reference anything outside that package** — internal classes are not part of the API contract and may change without notice.

---

## 📊 Reading Player State

All player queries go through `NourishedAPI`. These are safe to call on both client and server.

### Get a single nutrient level

```java
float proteins = NourishedAPI.getNutrientLevel(player, "proteins");
// Returns 0.0–1.0, or -1.0 if the nutrient key doesn't exist
```

### Get all nutrients at once

```java
NourishedPlayerData data = NourishedAPI.getDietData(player);
float proteins = data.nutrients().get("proteins");
float calories  = data.calories();
FoodMemoryView memory = data.foodMemory();
```

`NourishedPlayerData` is an immutable snapshot — safe to store and pass around.

### Get calorie count

```java
float calories = NourishedAPI.getCalories(player);
```

### Check recent food history

```java
FoodMemoryView memory = NourishedAPI.getFoodMemory(player);
boolean ateCarrots = memory.hasEatenRecently(ResourceLocation.parse("minecraft:carrot"));
List<ResourceLocation> recent = memory.getRecentFoods();
```

---

## ✏️ Modifying Nutrition

```java
// Add 10% to a player's protein bar
NourishedAPI.modifyNutrition(player, "proteins", 0.10f);

// Remove 5% from a player's grain bar
NourishedAPI.modifyNutrition(player, "grains", -0.05f);
```

`modifyNutrition` fires a `NutrientModifierEvent` before applying — other mods can intercept and modify or cancel the change.

> Must be called **server-side** for changes to sync to the client correctly.

---

## 📋 Registration

All registration must happen **during mod initialization** — before the server starts. Calling registration methods after init throws `IllegalStateException`.

### Register a custom nutrient

```java
NutrientDefinition spices = NutrientDefinition.builder("spices")
    .displayName("Spices")
    .color(0xFFE8A020)
    .defaultDecayRate(0.0005f)
    .lowThreshold(0.25f)
    .excessThreshold(0.9f)
    .build();

NourishedAPI.registerNutrient(spices);
```

### Register a food classification

```java
NourishedAPI.registerFoodClassification(
    ResourceLocation.parse("mymod:spicy_pepper"),
    "spices",
    0.08f
);
```

### Register a custom effect

```java
EffectDefinition effect = EffectDefinition.builder()
    .nutrientKey("spices")
    .threshold(0.2f)
    .thresholdType(EffectDefinition.ThresholdType.LOW)
    .effectId(ResourceLocation.parse("minecraft:weakness"))
    .amplifier(0)
    .duration(300)
    .build();

NourishedAPI.registerCustomEffect(effect);
```

`ThresholdType` options:
- `LOW` / `CRITICAL` — penalty fires when nutrient is **below** threshold
- `BONUS` / `EXCESS` — buff fires when nutrient is **above** threshold

### Register a compat entry

```java
CompatDefinition compat = CompatDefinition.builder("mymod")
    .category(CompatDefinition.CompatCategory.FOOD_MOD)
    .addFoodTagMapping(ResourceLocation.parse("mymod:spicy_stew"), "spices")
    .addFoodTagMapping(ResourceLocation.parse("mymod:herb_salad"), "vegetables")
    .build();

NourishedAPI.registerCompatEntry(compat);
```

### Register a diet profile

```java
DietProfileDefinition profile = DietProfileDefinition.builder("hardcore")
    .displayName("Hardcore")
    .description("Nutrients decay faster.")
    .customDecayRate("proteins", 0.002f)
    .customDecayRate("grains", 0.002f)
    .build();

NourishedAPI.registerDietProfile(profile);
```

---

## 📡 Events

Subscribe to Nourished events on the **NeoForge event bus**.

### NutrientChangedEvent

Fires after a nutrient value changes. Not cancellable.

```java
@SubscribeEvent
public void onNutrientChanged(NourishedEvents.NutrientChangedEvent event) {
    Player player = event.getPlayer();
    String key = event.getNutrientKey();
    float oldVal = event.getOldValue();
    float newVal = event.getNewValue();
}
```

### NutrientCriticalEvent

Fires once when a nutrient **crosses below** the critical threshold. Not cancellable.

```java
@SubscribeEvent
public void onCritical(NourishedEvents.NutrientCriticalEvent event) {
    // e.g. play a warning sound, send a chat message
}
```

### NutrientExcessEvent

Fires once when a nutrient **crosses above** the excess threshold. Not cancellable.

### FoodEatenEvent

Fires after a player eats a food item and gains nutrition.

```java
@SubscribeEvent
public void onFoodEaten(NourishedEvents.FoodEatenEvent event) {
    ResourceLocation food = event.getFoodId();
    String nutrient = event.getNutrientKey();
    float gained = event.getAmount();
}
```

### NutrientModifierEvent ⚡ Cancellable

Fires **before** a nutrient gain is applied. Modify the amount or cancel entirely.

```java
@SubscribeEvent
public void onNutrientGain(NutrientModifierEvent event) {
    // Halve all protein gains while a debuff is active
    if (event.getNutrientKey().equals("proteins") && playerHasDebuff(event.getPlayer())) {
        event.setAmount(event.getAmount() * 0.5f);
    }

    // Block all gains from a specific food
    if (event.getFoodId().equals(ResourceLocation.parse("mymod:poison_apple"))) {
        event.setCanceled(true);
    }
}
```

---

## 🔧 Hooks & Modifiers

### NutrientAbsorptionModifier `@Experimental`

Dynamically adjusts how much of a nutrient a player absorbs based on their state.

```java
public class IllnessAbsorptionModifier implements NutrientAbsorptionModifier {
    @Override
    public String getModifierId() { return "mymod:illness_penalty"; }

    @Override
    public float getAbsorptionMultiplier(Player player, String nutrientKey, float baseAmount) {
        // Reduce absorption by 50% if player has nausea
        if (player.hasEffect(MobEffects.NAUSEA)) return 0.5f;
        return 1.0f;
    }
}

NourishedAPI.registerAbsorptionModifier(new IllnessAbsorptionModifier());
```

Return values: `1.0` = no change, `0.5` = half absorption, `0.0` = blocked entirely.

### NourishedSeasonHook `@Experimental`

Integrates with Serene Seasons (or any season mod) to vary decay and absorption by season.

```java
public class MySeasonHook implements NourishedSeasonHook {
    @Override
    public float getSeasonalDecayModifier(String nutrientKey, Season season) {
        // Fruits decay faster in winter
        if (nutrientKey.equals("fruits") && season == Season.WINTER) return 1.5f;
        return 1.0f;
    }

    @Override
    public float getSeasonalAbsorptionModifier(String nutrientKey, Season season) {
        // Vegetables absorb better in summer
        if (nutrientKey.equals("vegetables") && season == Season.SUMMER) return 1.25f;
        return 1.0f;
    }
}

NourishedAPI.registerSeasonHook(new MySeasonHook());
```

---

## 🏷️ API Stability

| Annotation | Meaning |
|---|---|
| `@ApiStatus.Stable` | Safe to use — breaking changes require a major version bump |
| `@ApiStatus.Experimental` | May change without warning — use at your own risk |
| `@ApiStatus.Internal` | Not for external use — no stability guarantee |

Everything in `NourishedAPI` is `@Stable` unless otherwise annotated. `NourishedSeasonHook` and `NutrientAbsorptionModifier` are currently `@Experimental`.

---

## ⚠️ What's Not Wired Yet

These registration methods exist but the systems behind them aren't active yet. They're documented here for completeness — they'll be functional in a future version:

- `registerNutrientSynergy` — two-nutrient interaction effects
- `registerFoodSynergy` — meal combo bonuses
- `registerMilestone` — cumulative nutrition goals

---

## 📚 Related Pages
- [Datapack Support](Datapack-Support)
- [Effects Reference](Effects-Reference)
- [KubeJS Scripting](KubeJS-Scripting) *(coming soon)*
- [Home](Home)
