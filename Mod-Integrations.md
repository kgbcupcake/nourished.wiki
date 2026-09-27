# Mod Integrations

Nourished works with food from many mods. It uses Minecraft food data, item tags, compatibility data, and classification inference to determine which nutrients a food provides.

Compatibility data does not necessarily mean a mod has a custom gameplay integration. Some entries help identify a mod or its items; others describe interactions that affect how Nourished behaves alongside that mod.

---

## 🍽️ Food Mod Support

Food items that expose standard Minecraft food properties can be handled by Nourished's food and nutrition systems. Classification may also use tags, mod compatibility data, and recipe or item-name inference.

Nourished includes compatibility data for many mods, including:

- Farmer's Delight and related add-ons
- Croptopia and its add-ons
- Pam's HarvestCraft 2
- Create: Food
- Let's Do food mods
- Naturalist
- Farm and Charm
- More Delight and other Delight expansions

The exact classification of an item can vary with its tags, recipes, installed mods, and datapacks. To add or correct a classification, see [Datapack Support](Datapack-Support) and [Community Tags](Community-Tags).

---

## ⚙️ Compatibility Settings

Nourished's compatibility settings let you control supported compatibility behaviors for detected mods. Depending on the entry, settings may include code compatibility and tag compatibility.

Open the Nourished configuration screen and look under **Compatibility**. Available options depend on the mods detected in your installation.

---

## 🌡️ Survival and Food-Related Mods

Some compatibility entries describe interactions with survival-overhaul mods, including Legendary Survival Overhaul, Cold Sweat, and Tough As Nails. These entries can tell Nourished how to behave when another mod has its own survival or effect systems; they should not be interpreted as a promise of custom nutrition bonuses.

Spice of Life: Onion has compatibility data used by Nourished's heavy-food behavior. When **Block Heavy Sources** is enabled and Spice of Life: Onion is installed, Nourished can use a food's nutrition value to determine whether it counts as a heavy source. Without that integration, items can use the `nourished:heavy_source` tag.

Peak Stamina also has a compatibility entry, but this does not by itself establish a specific stamina bonus or penalty from Nourished.

---

## 🧰 Recipe Viewers and Scripting

Nourished provides nutrient information through its item tooltip integration. Recipe-viewer display support depends on the installed viewer and MariesLib integration.

Nourished also supports KubeJS for scripting events and startup registration. See [Nourished API Reference](https://github.com/kgbcupcake/nourished/blob/main/API.md) for the API overview and examples.

---

## 🧩 Adding Support for a Food Mod

Mod authors and datapack creators can provide more accurate food classifications without modifying Nourished:

1. Add nutrient item tags or use community food tags.
2. Provide datapack source classifications for specific items or tags.
3. For Java integrations, use Nourished's public API.

See [Community Tags](Community-Tags), [Datapack Support](Datapack-Support), and the [Nourished API Reference](https://github.com/kgbcupcake/nourished/blob/main/API.md).

---

## 📚 Related Pages

- [Getting Started](Getting-Started)
- [Food Groups](Food-Groups)
- [Community Tags](Community-Tags)
- [Datapack Support](Datapack-Support)