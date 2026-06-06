# 🖥️ Server Administration



Nourished fully supports dedicated NeoForge servers and multiplayer environments.



This page covers installation, synchronization, permissions, diagnostics, datapack management, and recommended administration practices.



---



# 📦 Installing Nourished



Nourished must be installed on:



* Dedicated servers

* Connecting clients



Using mismatched versions may result in synchronization warnings or disabled features.



Before opening a server to players, verify:



* Minecraft version matches

* NeoForge version matches

* Nourished version matches



---



# 🌐 Multiplayer Synchronization



Nourished uses a **server-authoritative architecture**.



The server is always considered the source of truth.



The server controls:



* Nutrient values

* Diet profiles

* Nutrient configuration

* Datapack classifications

* Nutrition rules

* Compatibility settings



Clients receive synchronized data from the server automatically.



This ensures:



* Consistent nutrition values

* Reliable multiplayer behavior

* Identical food classifications across all players

* Stable datapack support



---



# 🔄 Reloading Nourished



Nourished supports runtime reloading.



```text

/nourished reload

```



Reloads:



* Nutrient definitions

* Food classifications

* Effects

* Diet profiles

* Compatibility configuration

* Datapack content



Use this command after making datapack changes.



---



# 📁 Datapack Management



Nourished was designed around datapack extensibility.



Common datapack uses include:



* Overriding food classifications

* Adding nutrient tags

* Creating compatibility patches

* Adding effects

* Creating diet profiles



After modifying datapacks:



```text

/nourished reload

```



If only classifications changed:



```text

/nourished invalidatecache

```



may be sufficient.



---



# 🧰 Administration Commands



Most administrative commands require:



> OP Permission Level 2



Common commands:



```text

/nourished report

/nourished set

/nourished reset

/nourished profile set

/nourished reload

/nourished diagnostics

```



For a complete list:



➡ See the [Commands Reference](Commands-Reference)



---



# 🔍 Diagnostics



Nourished includes extensive diagnostic tooling.



These tools are invaluable when investigating:



* Missing food classifications

* Datapack issues

* Compatibility problems

* Unexpected nutrient values

* Multiplayer synchronization issues



---



## Held Item Inspector



```text

/nourished debug held

```



Runs the full classification pipeline on the currently held item.



Shows:



* Classification inheritance

* Nutrient tag matches

* Runtime resolver output

* Confidence calculations

* Final classification decisions



This is the primary debugging tool used by developers and pack makers.



---



## Validation Diagnostics



```text

/nourished diagnostics

```



Runs validation against loaded Nourished content.



Detects:



* Missing references

* Invalid datapack entries

* Broken classifications

* Configuration problems



---



## Cache Diagnostics



```text

/nourished debug cache

```



Displays:



* Cache hit ratio

* Cache size

* Resolution timing

* Slowest classifications



Useful for performance investigations.



---



# 🧪 Classification Verification



When testing large modpacks, classification verification is highly recommended.



Typical workflow:



1. Hold food item

2. Run:



```text

/nourished debug held

```



3. Review:



* Nutrient assignments

* Classification source

* Confidence values

* Trace output



This allows administrators to quickly identify foods that require custom datapack support.



---



# 📊 Scanner & Analysis Tools



Nourished includes analysis tooling intended for pack makers.



---



## Multi-Nutrient Analysis



```text

/nourished scan_analysis

```



Generates:



* Nutrient overlap reports

* Secondary nutrient recommendations

* Classification metrics

* Multi-nutrient statistics



These reports are particularly useful for large modpacks containing hundreds or thousands of food items.



---



## Unassigned Foods



```text

/nourished get_unassigned_foods

```



Outputs foods that could not be confidently classified.



Generated file:



```text

config/nourished/unassigned_foods.txt

```



Useful when building compatibility packs.



---



# ⚠️ Common Troubleshooting



## Food Shows No Nutrients



Use:



```text

/nourished debug held

```



Check:



* Nutrient tags

* Datapack classifications

* Runtime classification results



---



## Datapack Changes Not Appearing



Run:



```text

/nourished reload

```



If classifications still appear unchanged:



```text

/nourished invalidatecache

```



---



## Players Reporting Different Results



Verify:



* Same Nourished version

* Same Minecraft version

* Same NeoForge version



Then reload Nourished and reconnect affected players.



---



# ✅ Recommended Administration Workflow



For stable multiplayer servers:



1. Install matching versions on server and client.

2. Verify datapacks load successfully.

3. Run diagnostics after major updates.

4. Use classification traces when investigating issues.

5. Keep compatibility datapacks under version control.

6. Reload Nourished after datapack modifications.

7. Review scanner reports when adding large content mods.



---



# 📚 Related Pages



* [Commands Reference](Commands-Reference)

* [Configuration](Configuration)

* [Datapack Support](Datapack-Support)

* [Community Tags](Community-Tags)

* [Compatibility Guide](Compatibility-Guide)



---



*Nourished was designed to scale from small vanilla-style servers to large modpacks containing thousands of food items and extensive datapack customization.*