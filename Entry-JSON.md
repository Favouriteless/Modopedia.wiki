An Entry is a collection of Pages you should use to give information about a specific topic. For example, the "Iron Ore" entry might contain pages about where to find Iron Ore and what it can be used for.

## Resource Pack Location

All entries for a content set should be located at `BASE_LOCATION/entries/<entry_id>.json` where `entry_id` will be the ID the entry is referred to within this book. If you don't know what `BASE_LOCATION` is, refer to [[Creating a Book]]

## Entry JSON Properties

The following properties are available in your `book.json`, those marked as mandatory are **required** for your book to be able to be loaded.

### title (String, mandatory)
Displays as the entry's name.

### pages (Object Array, mandatory)
An array containing all page objects within this entry. The format of these is included below.

### icon (ItemStack, optional)
The ItemStack to use as the icon for this entry. If one isn't specified, the entry will default to a grass block.

## Page JSON Properties

All fields not specified here will be read as a "Variable", which can be used to pass into components. See [[Templates]] for more information.

### components (Object Array, mandatory)
An array of all `Page Components` on the page, every component has a `type` but all other properties in this will be different for each type of component. These can be found on their respective docs page.

## Example Entry JSON

```
{
  "title": "Test Entry",
  "pages": [
    {
      "components": [
        {
          "type": "modopedia:text",
          "x": 0,
          "y": 0,
          "text": "This is a very cool $(c:gold)gold$() entry."
        }
      ]
    }
  ]
}
```
