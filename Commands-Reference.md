# ⚙️ Commands Reference



All Nourished commands are available under the `/nourished` root command.



> Most commands require **OP Level 2** permissions.



---



# 👤 Player Commands



## 📊 Nutrition Report



```text

/nourished report [player]

```



Displays a complete nutrition report.



Shows:



* Current nutrient values

* Nutrient status (Critical / Low / OK / Excess)

* Active diet profile

* Total calories



Viewing another player's report requires OP.



---



## 🧪 Nutrient Details



```text

/nourished nutrient <key> [player]

```



Displays detailed information for a specific nutrient.



Shows:



* Current value

* Decay rate

* Thresholds

* Status classification



Viewing another player's nutrient information requires OP.



---



# 🛠️ Administrative Commands



## Set Nutrient Value



```text

/nourished set <key> <value> [player]

```



Sets a nutrient value directly.



Example:



```text

/nourished set fruits 1.0

```



---



## Reset Nutrients



```text

/nourished reset [player]

```



Resets all nutrients back to their starting values.



---



## Diet Profiles



### List Profiles



```text

/nourished profile list

```



Lists all registered diet profiles.



### Set Profile



```text

/nourished profile set <profile> [player]

```



Sets the active diet profile.



### Get Profile



```text

/nourished profile get [player]

```



Returns the active diet profile.



---



## Reload Nourished



```text

/nourished reload

```



Reloads:



* Nutrient definitions

* Food classifications

* Effects

* Datapack configuration

* Compatibility data



---



## Invalidate Runtime Cache



```text

/nourished invalidatecache

```



Clears the runtime food resolution cache.



Useful after modifying datapack tags.



---



# 📦 Datapack & Validation Tools



## Repair Generated Datapack



```text

/nourished repair_generated_datapack

```



Repairs Nourished-generated datapack files when classifications or nutrient tags become corrupted.



---



## Run Diagnostics



```text

/nourished diagnostics

```



Runs a full datapack validation pass and generates diagnostic output.



Useful for:



* Missing nutrient definitions

* Invalid datapack entries

* Broken references

* Validation failures



---



## Scan Analysis



```text

/nourished scan_analysis

```



Runs the multi-nutrient analysis engine across all loaded foods.



Generates reports including:



* Nutrient overlap analysis

* Secondary nutrient recommendations

* Multi-nutrient statistics

* Classification metrics



---



## Unassigned Foods



```text

/nourished get_unassigned_foods

```



Outputs foods that could not be confidently classified.



Output location:



```text

config/nourished/unassigned_foods.txt

```



---



## Generate Datapack Schema



```text

/nourished schema <type>

```



Prints a schema template for Nourished datapack formats.



Supported types:



```text

nutrients

food_classifications

effects

synergies

food_synergies

milestones

diet_profiles

compat

```



---



# 🔍 Debug Commands



These commands are intended for developers, pack makers, and compatibility testing.



## 🍎 Held Item Inspector



```text

/nourished debug held [player]

```



Runs the complete classification pipeline against the currently held food item.



Generates the **NOURISHED INSPECTOR** report.



Shows:



* Classification inheritance path

* Nutrient tag matches

* Runtime resolver results

* External classifier results

* Confidence calculations

* Classification trace

* Final nutrient decision

* Diagnostic metadata



This is the primary command used to determine **why a food was classified the way it was**.



---



## ❓ Debug Help



```text

/nourished debug help

```



Displays debug command information and usage help.



Useful when exploring Nourished's diagnostic and classification tooling.



---



## 📈 Cache Statistics



```text

/nourished debug cache

```



Displays runtime cache statistics.



Shows:



* Cache hits

* Cache misses

* Hit ratio

* Cache size

* Average resolution time

* Slowest resolved item

* Recipe timeout statistics



---



## 🧬 Raw DietData NBT



```text

/nourished nbt [player]

```



Dumps raw DietData NBT information.



Developer tool for debugging saved nutrition state.



---



# 🔐 Permissions



| Command                      | Permission |

| ---------------------------- | ---------- |

| `/nourished report` (self)   | Any Player |

| `/nourished nutrient` (self) | Any Player |

| All other commands           | OP Level 2 |



---



# 📚 Related Pages



* [Getting Started](Getting-Started)

* [Configuration](Configuration)

* [Food Groups](Food-Groups)

* [Datapack Support](Datapack-Support)

* [Community Tags](Community-Tags)

* [Compatibility Guide](Compatibility-Guide)