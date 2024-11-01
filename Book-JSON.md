The `book.json` file is what tells Modopedia the basic properties of your book such as the title, subtitle, type, and that it exists. Books without a `book.json` can't be loaded by Modopedia.

## Datapack Location

The `book.json` for your book should be in a datapack located at `data/<namespace>/modopedia_books/<book_id>.json` where `namespace` is the ID of your mod or namespace of your modpack, and `book_id` is the ID of your book. Both of these need to follow Minecraft's [ResourceLocation rules](https://minecraft.wiki/w/Resource_location).


## JSON Properties

The following properties are available in your `book.json`, those marked as mandatory are **required** for your book to be able to be loaded.

### title (String, mandatory)
Displays as the book item's name and at the top of the landing page (this may not be true for all book types).

### subtitle (String, optional)
Displays as a tooltip line on the book item and underneath the title at the top of the landing page (this may not be true for all book types).

### type (ResourceLocation, optional)
The type of the book this book is, defaults to `modopedia:classic`. Modopedia provides three built in types:

* `modopedia:classic` A patchouli-style book where the front page shows the categories, and each category shows a list of entries.
* `modopedia:pamphlet` A book where all of the entries are displayed on the front page, rather than inside categories. All categories in this type of book will be ignored.
* `modopedia:page` A page is a book with a single entry and no categories. The entry will be displayed immediately when opening the book, one page at a time.

### landing_text (Formattable String, optional)
The landing text displayed on the front page of classic and pamphlet books. Supports [[Text Formatting]].

### texture (ResourceLocation, optional)
The default GUI texture for this book, defaults to `modopedia:textures/gui/book/default.png`.

### model (ResourceLocation, optional)
The item model for this book, defaults to `modopedia:item/book_default`.

### default_language (String, optional)
The default language for this book, defaults to `en_us`. Check the [Minecraft Wiki](https://minecraft.wiki/w/Language) to see all available language codes.

## Example Book JSON

```
{
  "title": "Test Book",
  "subtitle": "Test Subtitle",
  "landing_text": "$(b)Landing Text"
}
```