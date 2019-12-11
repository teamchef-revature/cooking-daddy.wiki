## Cooking Meals
1. The player goes to the cook page and can choose which equipment they would like to cook with (from a dropdown or radio buttons) as well as other cooking details.
* Details: Temperature, Time, etc.
* These details would be based on the equipment chosen.
2. How they would choose ingredients:
* A dropdown menu like the genres in the bookstore app, where multiple are chosen and put in a list. Potential problem of this dropdown getting painfully long and being really awkward and cumbersome for the player, which could be solved by limiting the "size" of a player's fridge (how many ingredients they have).
* A sort of dropdown that can be filtered (like the mechanism for searching for tags on social media) by category, flavor, or quality. Still could potentially run the risk of getting long without limiting players' number of ingredients.
* A "basket" where the player can add/remove a few ingredients while viewing their fridge then come back to the cook page and have the chosen items be there, ready to be cooked with. Could be a little more difficult to implement depending on how we persist that data.
3. The player reviews the ingredients, equipment, and cooking details chosen, then can click a "Cook" button.
4. The event would likely pop up a message asking them to confirm (I always like to do this because it sucks to mess up and have applications not check you on it), then follow through with the cooking.
5. The cooking would check through the master cookbook in the database for matches to its ingredients and equipment. The cooking details can be used to set quality of the final cooked meal, if we choose to implement them.
6. The player is then presented with their meal and its quality. The recipe must be revealed in their cookbook along with the quality/"high score" they received.
7. The player can choose whether they want to serve the meal immediately or put it in the fridge.
8. Serving the meal takes into account the quality of the meal, and gets a random number within a certain range on either side of the quality number (for example, if the quality is 5, they could get a random number between 3-7 for the score) to account for "customer preferences". This number is shown to the user as if it is a rating from the NPC "customer" to whom the meal was served.
9. The rating on the served meal is averaged with the player's chef rating, updating their chef rating in the database.
10. If the meal is put in the fridge, it needs to be saved in the database as such.