The `book.json` file is what tells Modopedia the basic properties of your book such as the title, subtitle, type, and that it exists. Books without a `book.json` can't be loaded by Modopedia.

### Datapack Location

The `book.json` for your book should be in a datapack located at `data/<namespace>/modopedia_books/<book_id>.json` where `namespace` is the ID of your mod or namespace of your modpack, and `book_id` is the ID of your book. Both of these need to follow Minecraft's [ResourceLocation rules](https://minecraft.wiki/w/Resource_location).


## JSON Schema

The following properties are available in your `book.json`

ID                 | Type             | Required | Default                                   | Description                          
------------------ | ---------------- | -------- | ----------------------------------------- | --------------------------
title              | String           | *Yes*    | -                                         | Title of the book, supports translation keys.
subtitle           | String           | *No*     | -                                         | Subtitle of the book, supports translation keys.
type               | ResourceLocation | *No*     | `modopedia:classic`                       | The type of book this is, this is further explained in [[Book Types]].
landing_text       | FString          | *No*     | -                                         | The landing text displayed on the book's front page.
texture            | ResourceLocation | *No*     | `modopedia:default`                       | The GUI texture for this book. This is explained further in [[Book Textures]]
model              | ResourceLocation | *No*     | `modopedia:item/book_default`             | The item model for this book.
font               | ResourceLocation | *No*     | `modopedia:default`                       | The default font for all formatted text in this book. Other options include `minecraft:default` and `minecraft:uniform`.
text_colour        | HString          | *No*     | "000000"                                  | The default colour for formatted text in this book.
header_colour      | HString          | *No*     | "000000"                                  | The default colour for headers in this book.
line_width         | Integer          | *No*     | 100                                       | The default line width for formatted text in this book.
category_list_type | ResourceLocation | *No*     | `modopedia:list`                          | The default line width for formatted text in this book.

## Example Book JSON

```
{
  "title": "Test Book",
  "subtitle": "Test Subtitle",
  "landing_text": "$(b)Landing Text"
}
```