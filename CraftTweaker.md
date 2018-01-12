### Craft Tweaker Support
Right now you can edit crusher table recipes and sluice box recipes.

## Crushing table
```
# Remove all recipes with a creeper skull as input
mods.magneticraft.CrushingTable.removeRecipe(<minecraft:skull:4>);

# Remove all recipes with iron ore as input
mods.magneticraft.CrushingTable.removeRecipe(<minecraft:iron_ore>);

# Add a recipe with iron ore as input and 9 iron ingots as output, the las parameter is a oredict flag, if is true, the recipe will use any item with the same oreDict name as iron ore, if it's false it will only accept iron ore
mods.magneticraft.CrushingTable.addRecipe(<minecraft:iron_ore>, <minecraft:iron_ingot> * 9, true);
```
## SluiceBox
```
# Remove all recipes with sand ore as input
mods.magneticraft.SluiceBox.removeRecipe(<minecraft:sand>);

# Add a recipe with iron ore as input and 9 thermal expansion iron plates as output, the las parameter is a oredict flag (see crushing table)
mods.magneticraft.SluiceBox.addRecipe(<minecraft:iron_ore>, <thermalfoundation:material:32> * 9, true);

# The same as the last recipe, but with gold, and this has an extra output, with a probability of 1 (100%) of dropping this extra
mods.magneticraft.SluiceBox.addRecipe(<minecraft:gold_ore>, <thermalfoundation:material:33> * 9, 1, <minecraft:iron_ore>, true);
```