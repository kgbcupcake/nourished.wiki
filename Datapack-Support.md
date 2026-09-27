Markdown






```
# Datapack Support

Nourished uses datapacks for food classifications, nutrient definitions, effects, and other nutrition data. Datapacks let modpack authors and server owners change this data without modifying the mod.

---

## 📁 Where Files Go

Nourished-specific datapack resources generally go under:

```text
data/<pack_namespace>/nourished/<resource_type>/<file>.json

```





For example:


Plain text






```
data/my_pack/nourished/source_classifications/starfruit.json

```





Item tags use a different path: the tag's namespace determines its directory. Nourished's built-in nutrient tags are in the `nourished` namespace:


Plain text






```
data/nourished/tags/item/nutrients/<nutrient>.json

```






## 🏷️ Add Foods with Nutrient Tags


To add items to a built-in nutrient tag, add a standard Minecraft item-tag file. For example, to classify two items as fruits, add or extend:


Plain text






```
data/nourished/tags/item/nutrients/fruits.json

```





JSON






```
{
  "replace": false,
  "values": [
    "mymod:starfruit",
    "mymod:dragonfruit"
  ]
}

```





Use a registered nutrient key for the tag name, such as `fruits`, `vegetables`, `proteins`, `grains`, or `dairy`. Tags can also reference other item tags with a `#` prefix.


See Community Tags for more tag guidance.



## 🥕 Explicit Source Classifications


Use a source classification when you want to directly map an item or tag to a nutrient instead of relying on scanner inference.


Path:


Plain text






```
data/<pack_namespace>/nourished/source_classifications/<name>.json

```





### Map an item


JSON






```
{
  "marie_schema_version": 1,
  "value_key": "fruits",
  "item": "mymod:starfruit",
  "amount": 1.0
}

```





### Map a tag


JSON






```
{
  "marie_schema_version": 1,
  "value_key": "proteins",
  "tag": "mymod:foods/cooked_meat",
  "amount": 1.0
}

```





Use an existing nutrient key or a nutrient registered by your datapack or another integration. Explicit source classifications are used ahead of scanner guesses for those items.



## 🧪 Define a Custom Nutrient


Path:


Plain text






```
data/<pack_namespace>/nourished/nutrients/<nutrient_id>.json

```





Example:


JSON






```
{
  "marie_schema_version": 1,
  "display_name": "Spices",
  "color": -3140895,
  "default_decay_rate": 0.0005,
  "critical_threshold": 0.1,
  "low_threshold": 0.25,
  "excess_threshold": 0.9
}

```





The file name supplies the nutrient id (`spices` in this example). Nutrient definitions can then be used by classifications, effects, and other nutrition data.



## ✨ Add or Change an Effect


Path:


Plain text






```
data/<pack_namespace>/nourished/effects/<name>.json

```





Example:


JSON






```
{
  "marie_schema_version": 1,
  "value_key": "proteins",
  "threshold": 0.25,
  "threshold_type": "LOW",
  "effect_id": "minecraft:weakness",
  "amplifier": 0,
  "duration": 140
}

```





Threshold types include `LOW`, `CRITICAL`, `EXCESS`, and `BONUS`. Effects use ticks for duration; 20 ticks equal one second.



## 🔌 Compatibility Data


Compatibility resources can describe a mod and provide item-to-nutrient mappings.


Path:


Plain text






```
data/<pack_namespace>/nourished/compat/<name>.json

```





Example:


JSON






```
{
  "marie_schema_version": 1,
  "mod_id": "mymod",
  "category": "SOURCE_MOD",
  "mappings": {
    "mymod:starfruit": "fruits",
    "mymod:protein_bar": "proteins"
  }
}

```





For more information about the compatibility system, see the [[MariesLib Compatibility Guide](https://github.com/kgbcupcake/MariesLib/wiki/Compatibility-Guide)](https://github.com/kgbcupcake/MariesLib/wiki/Compatibility-Guide).



## 🔒 Module Locks


Server owners can lock settings or make them server-only with a module-lock resource:


Plain text






```
data/<pack_namespace>/nourished/module_locks/<name>.json

```





Example:


JSON






```
{
  "marie_schema_version": 1,
  "locked": [
    "enableEffects",
    "enableDecay"
  ],
  "server_only": [
    "enableSynergies",
    "enableMilestones"
  ]
}

```






- `locked` prevents the listed settings from being changed through the client configuration screen.

- `server_only` marks the listed settings as server-authoritative.




## 🔄 Reload and Validate


After adding or changing datapack files, run:


Plain text






```
/reload

```





Use Nourished's diagnostics command to check datapack validation:


Plain text






```
/nourished diagnostics

```





For classification troubleshooting, inspect the item with:


Plain text






```
/nourished debug held

```






## 📚 Related Pages



- Community Tags

- Effects Reference

- Configuration

- Server Administration

- [[MariesLib Datapack Support](https://github.com/kgbcupcake/MariesLib/wiki/Datapack-Support)](https://github.com/kgbcupcake/MariesLib/wiki/Datapack-Support)