# Food Groups

Nourished tracks six food groups. Eat a variety across all of them and you'll be rewarded — neglect any one group for too long and you'll start to feel it.

---

## ⚡ Quick Reference

| Group | Penalty | Vanilla Examples |
|---|---|---|
| 🍎 Fruits | Unluck I | Apple, melon, sweet berries |
| 🥦 Vegetables | Slowness I | Carrot, potato, beet |
| 🥩 Proteins | Mining Fatigue I | Cooked beef, salmon, egg |
| 🌾 Grains | Weakness I | Bread, cookie, pumpkin pie |
| 🍬 Sugars | None | Cake, honey bottle, sugar |
| 🥛 Dairy | None | Milk, rabbit stew\* |

> \*Rabbit stew inherits from its dairy/vegetable ingredients via recipe analysis.

---

## The Six Groups

### 🍎 Fruits

Generally sweet foods grown on trees, bushes, or vines.

**Vanilla:** Apple, golden apple, enchanted golden apple, melon slice, glistering melon, sweet berries, chorus fruit

**Farmer's Delight:** Tomato, cabbage salad, mixed salad

**Pam's HarvestCraft 2:** Most fresh fruits, fruit juices, fruit salads, fruit pies

**Croptopia:** Mango, pineapple, kiwi, plum, cherry, grapes and wines

**Create: Food:** Fruit tarts, fruit jams

**Neglect penalty:** Unluck I

---

### 🥦 Vegetables

Foods that grow in the ground, on stalks, or as leafy greens.

**Vanilla:** Carrot, golden carrot, potato, baked potato, beetroot, beetroot soup, suspicious stew

**Farmer's Delight:** Tomato, onion, cabbage, leek — and most soups/stews that use them as main ingredients

**Pam's HarvestCraft 2:** Most fresh vegetables, vegetable soups, salads

**Croptopia:** Artichoke, corn, cucumber, lettuce, spinach, yam, zucchini

**Farm & Charm:** Salads, vegetable-based dishes

**Neglect penalty:** Slowness I

---

### 🥩 Proteins

Meat, fish, eggs, and plant-based proteins like tofu and legumes.

**Vanilla:** Cooked chicken, cooked beef, cooked porkchop, cooked mutton, cooked rabbit, cooked salmon, cooked cod, egg

**Farmer's Delight:** Roast chicken, beef patty, smoked ham, rice with chicken

**Pam's HarvestCraft 2:** Grilled meats, seafood dishes, protein-heavy meals

**Croptopia:** Tofu, tempeh, bean dishes, lentil meals

**Create: Food:** Grilled and roasted meat dishes

**Neglect penalty:** Mining Fatigue I

---

### 🌾 Grains

Breads, baked goods, starches, and cereal-based foods.

**Vanilla:** Bread, cookie, cake, pumpkin pie

**Farmer's Delight:** Rice, rice with anything, pasta dishes, noodles

**Pam's HarvestCraft 2:** Sandwiches, wraps, crackers, most baked goods

**Croptopia:** Oatmeal, granola, grain bowls, tortillas

**Create: Food:** Donuts, pastries, toast

**Neglect penalty:** Weakness I

---

### 🍬 Sugars

Sweet, dessert-like, or sugar-heavy foods.

**Vanilla:** Cake, cookie, honey bottle, sugar, pumpkin pie (shared with grains)

**Farmer's Delight:** Sweet dessert dishes

**Pam's HarvestCraft 2:** Candy, confections, most desserts

**Create: Food:** Chocolate, caramel, toffee, ice cream

**No neglect penalty** — Sugars are tracked and affect your balance score but don't apply a debuff when depleted. Configurable.

---

### 🥛 Dairy

Milk and milk-derived foods.

**Vanilla:** Milk bucket

**Farmer's Delight:** Butter, cheese, cream-based sauces and soups

**Pam's HarvestCraft 2:** Cheese varieties, dairy-based dishes

**Croptopia:** Cheese, creamy dishes, butter-based recipes

**No neglect penalty** — same as Sugars. Tracked and contributes to your balance score but no debuff by default. Configurable.

---

## 🤔 Edge Cases

Some foods don't fit neatly into one category. Here's how Nourished handles common ones:

| Food | Classified As | Why |
|---|---|---|
| Tomato | Vegetables | Culinary vegetable, regardless of botany |
| Mushroom | Vegetables | Closest food-group equivalent |
| Avocado | Fruits | Botanical fruit, keyword match |
| Corn / Maize | Grains | Cereal crop classification |
| Honey | Sugars | Sugar keyword |
| Tofu | Proteins | Protein keyword |
| Tempeh | Proteins | Protein keyword |
| Nuts (almond, walnut, cashew) | Proteins | High-protein plant food |
| Beans / Lentils | Proteins | Legume classification |
| Pumpkin Pie | Grains + Fruits | Recipe inheritance from both |
| Cheesecake | Dairy + Grains | Recipe inheritance from both |
| Stews and soups | Varies | Inherits from main ingredients |

> Multi-ingredient foods like stews and soups are often classified across multiple groups through recipe inheritance — eating a hearty stew can contribute to several bars at once.

---

## ❤️ Staying Balanced

When **all six groups are above 75%**, you passively receive:

- **Health Boost I**
- **Regeneration I**

Both effects stay active as long as your diet stays balanced and fade when any group drops below the threshold.

---

## ⚖️ Balance Score

The Diet Screen shows a **balance score** — how evenly spread your nutrition is across all six groups.

| Score | What it means |
|---|---|
| 90–100 | Excellent — near-perfect dietary variety |
| 70–89 | Good — well-rounded diet |
| 50–69 | Moderate — some groups being neglected |
| Below 50 | Poor — diet heavily skewed toward a few groups |

Staying above 70 is solid for most playthroughs. You don't need perfection.

---

## 🔄 Variety Matters

Eating the same food repeatedly gives **diminishing returns** over time. Rotating what you eat always pays off.

Food memory fades naturally, so anything you've avoided will recover its full value on its own. You're never permanently stuck in a bad pattern — just change what you eat.

---

## 🤝 Mod Compatibility

Any mod that adds food with standard `FoodProperties` is classified automatically — no config required. The more tags a food has (especially `c:foods/*` tags), the more accurately Nourished places it.

See the [Compatibility Guide](Compatibility-Guide) for a full list of supported mods and [Community Tags](Community-Tags) for how tagging affects classification accuracy.

---

## 📚 Related Pages
- [Effects Reference](Effects-Reference)
- [Community Tags](Community-Tags)
- [Compatibility Guide](Compatibility-Guide)
- [Getting Started](Getting-Started)
- [Home](Home)