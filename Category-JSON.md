A Category is a collection of entries used to organise them, For example, a book about all of Minecraft could have a category called "Ores" containing entries about every ore in the game.

## Resource Pack Location

All categories for a content set should be located at `BASE_LOCATION/categories/<category_id>.json` where `category_id` will be the ID the category is referred to within this book. If you don't know what `BASE_LOCATION` is, refer to [[Creating a Book]]

## JSON Properties

The following properties are available in your `book.json`, those marked as mandatory are **required** for your book to be able to be loaded.

### title (String, mandatory)
Displays as the category name and at the top of the category's page (this may not be true for all book types).

### subtitle (String, optional)
Displays underneath the title on a category's page.

### landing_text (Formattable String, optional)
The landing text displayed on the category's page. Supports [[Text Formatting]].

### icon (ItemStack, optional)
The ItemStack to use as the icon for this category. If one isn't specified, the category will render without an icon.

### texture (ResourceLocation, optional)
Entries within this category will use this texture as their default rather than the one specified in the `book.json`.

### entries (String Array, optional(but not really))
An array of all Entries this category contains, referred to by their ID. This can be empty but then there's no point in having a category is there.

### children (String Array, optional)
An array of all subcategories this category contains, referred to by their ID.

## Example Category JSON

```
{
  "title": "Test Category",
  "subtitle": "Test Subtitle",
  "landing_text": "This is a $(u)test$(/u) description for a category.",
  "entries": [
    "test_entry"
  ]
}
```
