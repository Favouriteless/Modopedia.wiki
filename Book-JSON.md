The `book.json` file is what tells Modopedia the basic properties of your book such as the title, subtitle, type, and that it exists. Books without a `book.json` can't be loaded by Modopedia.

## Datapack Location

The `book.json` for your book should be in a datapack located at `data/<namespace>/modopedia_books/<book_id>.json` where `namespace` is the ID of your mod or namespace of your modpack, and `book_id` is the ID of your book. Both of these need to follow Minecraft's [ResourceLocation rules](https://minecraft.wiki/w/Resource_location).


## JSON Properties

The following properties are available in your `book.json`, those marked as mandatory are **required** for your book to be able to be loaded.

### title (String, mandatory)
Displays as the book item's name and at the top of the landing page (this may not be true for all book types). Supports translation keys.

### subtitle (String, optional)
Displays as a tooltip line on the book item and underneath the title at the top of the landing page (this may not be true for all book types). Supports translation keys.

### type (ResourceLocation, optional)
The type of the book this book is, defaults to `modopedia:classic`. Modopedia provides three built in types:

* `modopedia:classic` A patchouli-style book where the front page shows the categories, and each category shows a list of entries.
* `modopedia:pamphlet` A book where all of the entries are displayed on the front page. All categories in this type of book will be ignored.
* `modopedia:page` A book with a single entry which displays immediately after opening.

### landing_text (Formattable String, optional)
The landing text displayed on the front page of classic and pamphlet books. Supports [[Text Formatting]] and translation keys.

### texture (ResourceLocation, optional)
The default GUI texture for this book, defaults to `modopedia:textures/gui/book/default.png`.

### model (ResourceLocation, optional)
The item model for this book, defaults to `modopedia:item/book_default`.

### default_language (String, optional)
The default language for this book, defaults to `en_us`. Check the [Minecraft Wiki](https://minecraft.wiki/w/Language) to see all available language codes.

### font (ResourceLocation, optional)
The default font for all formatted text in this book. Defaults to `modopedia:default`. Other options provided by minecraft are:

* `minecraft:default` (Used in regular minecraft books)
* `minecraft:uniform` (Not recommended over `modopedia:default`, we just made spaces thinner!)
* `minecraft:alt` (Enchanting table language)
* `minecraft:illageralt`

### text_colour (String, optional)
The default colour for formatted text in this book as a hex string `"RRGGBB"` without the #. Defaults to `000000` (black).

### header_colour (String, optional)
The default colour for headers in this book as a hex string `"RRGGBB"` without the #. Defaults to `000000` (black).

### line_width (Integer, optional)
The default line width for formatted text in this book. Defaults to 100.

### category_list_type (ResourceLocation, optional)
The display type for category lists in this book. BookTypes added by other developers may not decide to use this, but all relevant modopedia types do.

* `modopedia:list` List of categories with their icon and title both shown.
* `modopedia:grid` Icons are shown in a grid, titles are viewed by hovering an icon.

## Example Book JSON

```
{
  "title": "Test Book",
  "subtitle": "Test Subtitle",
  "landing_text": "$(b)Landing Text"
}
```