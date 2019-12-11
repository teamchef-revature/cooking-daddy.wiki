## Looking at the Cookbook (Player)
1. The player can view the recipes in their cookbook. These include a handful of "base" recipes that every player starts with, as well as any other recipes that the player has unlocked through playing.
2. The player is shown the meal, its ID(?), its name, and their high score if they have cooked it (which will always be true for non-"base" recipes). They can click on the meal to see the recipe itself.

## Editing the Cookbook (Admin)
1. The admin can see the entire master cookbook.
2. They can click an "add recipe" button and be given a form with which to add a recipe.
3. When adding a recipe, the form would have a text input for the meal name, plus an inner form for adding any number of ingredients to a list. Within the inner form:
* dropdown for ingredient category
* dropdown for ingredient flavor
* dropdown for ingredient quality
* potentially these dropdowns could be given an "any" option in the case that an ingredient only needs to match one or two of these specifications to make the recipe successfully.
4. The ability for the admin to update or delete recipes from the master cookbook seems risky.
* Updating is just inconsistent - say a player unlocked a recipe for making a meal a certain way, then the recipe changes, but it's still in their cookbook with the new recipe? that doesn't sound right.
* Deleting doesn't have that problem, so it could be implemented, but it seems like it would be smarter to achieve the same thing by "deactivating" a recipe so that the "achievement" of unlocking a recipe and the history of it affecting a player's chef rating isn't totally removed.