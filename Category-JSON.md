A Category is a collection of entries used to organise them. For example, a book about all of Minecraft could have a category called "Ores" containing entries about every ore in the game.

### Resource Pack Location

All categories for a content set should be located at `BASE_LOCATION/categories/<category_id>.json` where `category_id` will be the ID the category is referred to within this book. If you don't know what `BASE_LOCATION` is, refer to [[Creating a Book]]. You may place categories into a subfolder, in which case their ID will include the subfolders, e.g `my_subfolder/my_category`.

### JSON Schema

The following properties are available in your `category.json`.

ID                    | Type      | Required | Default  | Description                          
--------------------- | --------- | -------- | -------- | --------------------------
title                 | String    | *Yes*    | -        | Title of the category.
landing_text          | FString   | *No*     | -        | The landing text displayed on the category's page.
icon                  | ItemStack | *No*     | Grass    | The ItemStack to use as the icon for this category.
entries               | String[]  | *No*     | -        | An array of all Entries this category contains, referred to by their ID.
children              | String[]  | *No*     | -        | An array of all subcategories this category contains, referred to by their ID.
display_on_front_page | boolean   | *No*     | true     | If false, this category will not display on the landing screen of books.


## Example Category JSON

```json
{
  "title": "Test Category",
  "icon": { "id": "minecraft:diamond", "count": 1 },
  "landing_text": "This is a $(u)test$(/u) description for a category.",
  "entries": [
    "test_entry"
  ],
  "children": [
    "other_category"
  ]
}
```
