# This acts as a catch-all for ingredient ideas for easy access to add to the database as desired!

### Categories & Subcategories
* grains
    * rice
    * bread
    * flour
* vegetables
    * greens
    * root vegetables
* fruits
    * citrus
    * berries
* proteins
    * meat
    * beans
* nuts
* liquids
    * broths
    * milks
    * oils
* spices/seasonings
    * sugars
    * herbs

### Flavors
* sour
* sweet
* spicy
* bitter
* savory
* neutral

## Ingredients List
**Note: we need to decide on a quality scale**
* White Bread: bread, neutral
* Rye Bread: bread, neutral
* White Rice: rice, neutral
* Brown Rice: rice, neutral
* Kale: greens, bitter
* Spinach: greens, bitter
* Chicken: meats, savory
* Beef: meats, savory
* Tofu: proteins, neutral
* Black Beans: beans, savory
* Azuki Beans: beans, sweet
* White Potato: root veg, savory
* Sweet Potato: root veg, sweet
* Broccoli: vegetables, savory
* Garlic: spices/seasonings, savory
* Coriander: spices/seasonings, savory
* Cilantro: herbs, neutral
* Basil: herbs, neutral
* Dill: herbs, savory
* White Sugar: sugars, sweet
* Brown Sugar: sugars, sweet
* Coconut Sugar: sugars, sweet
* Spring Water: liquids, neutral
* Bottled Water: liquids, neutral
* Soybean Oil: oils, neutral
* Olive Oil: oils, savory
* Coconut Oil: oils, sweet
* Vegetable Broth: broths, savory
* Chicken Broth: broths, savory
* Bone Broth: broths, savory
* Dairy Milk: milks, neutral
* Almond Milk: milks, neutral
* Soy Milk: milks, neutral
* Sweetened Condensed Milk: milks, sweet
* Coconut Milk: milks, sweet
* Hot Sauce: liquids, spicy
* Strawberry: berries, sweet
* Lemon: citrus, sour
* Pear: fruits, sweet
* Persimmon: fruits, neutral
* Beer: liquids, bitter
* White Wine: liquids, sweet

### Rarity

Tentative plan for handing out random items with rarity:

Choose a random number between 1 and max of the ID column in Quality table of the database. Then choose a random ingredient whose quality is less than or equal to the random number.