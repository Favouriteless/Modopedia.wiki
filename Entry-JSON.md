An Entry is a collection of Pages you should use to give information about a specific topic. For example, the "Iron Ore" entry might contain pages about where to find Iron Ore and what it can be used for.

### Resource Pack Location

All entries for a content set should be located at `BASE_LOCATION/entries/<entry_id>.json` where `entry_id` will be the ID the entry is referred to within this book. If you don't know what `BASE_LOCATION` is, refer to [[Creating a Book]]. You may place entries into a subfolder, in which case their ID will include the subfolders, e.g `my_subfolder/my_entry`.

### Entry JSON Schema

The following properties are available in your `entry.json`.

ID             | Type               | Required | Default     | Description                          
-------------- | ------------------ | -------- | ----------- | --------------------------
title          | String             | &check;  | -           | Title of the entry.
icon           | ItemStack          | &cross;  | Grass Block | ItemStack to use as the icon for this entry.
assigned_items | ResourceLocation[] | &cross;  | -           | Item IDs associated with this entry. This will be used for the "Study" feature.
advancement    | ResourceLocation   | &cross;  | -           | ID of the advancement needed to unlock this category.
pages          | Object[]           | &check;  | -           | Page objects within this entry. See below for more details.

## Page JSON Schema

Pages are where your actual content gets placed. Each page is made of `PageComponent`s which display content for the user. Modopedia has a variety of [[Page Components]] but mod developers may wish to add their own.

Every field in a Page which isn't the components array will be read as a `Variable`. This may be useful for passing data into the components, but it mainly exists for [[Templates]], so you can read about what passthrough is there.

### The Components Array
The only required field for a Page object is `components`. This will be an array containing various `PageComponent` objects, each of which will have a type and a number of fields determined by the component being used. These can be found here [[Page Components]].

## Example Entry JSON

```
{
  "title": "Fishing",
  "icon": { "id": "minecraft:fishing_rod", "count": 1 }
  "assigned_items": [ "minecraft:fishing_rod" ]
  "pages": [
    {
      "components": [
        {
          "type": "modopedia:text",
          "x": 0,
          "y": 0,
          "text": "This is a very cool page about fishing."
        }
      ]
    }
  ]
}
```
