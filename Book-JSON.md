The `book.json` file is what tells Modopedia the basic properties of your book such as the title, subtitle, type, and that it exists. Books without a `book.json` can't be loaded by Modopedia.

### Datapack Location

The `book.json` for your book should be in a datapack located at `data/<namespace>/modopedia_books/<book_id>.json` where `namespace` is the ID of your mod or namespace of your modpack, and `book_id` is the ID of your book. Both of these need to follow Minecraft's [ResourceLocation rules](https://minecraft.wiki/w/Resource_location).


## JSON Schema

The following properties are available in your `book.json`

ID                 | Type             | Required | Default                                   | Description                          
------------------ | ---------------- | -------- | ----------------------------------------- | --------------------------
title              | String           | &check;  | -                                         | Title of the book, supports translation keys.
subtitle           | String           | &cross;  | -                                         | Subtitle of the book, supports translation keys.
type               | ResourceLocation | &cross;  | `modopedia:classic`                       | Type of book, this is further explained in [[Book Types]].
landing_text       | FString          | &cross;  | -                                         | Landing text displayed on the book's front page.
texture            | ResourceLocation | &cross;  | `modopedia:default`                       | GUI texture for this book. This is explained further in [[Book Textures]]
model              | ResourceLocation | &cross;  | `modopedia:item/book_default`             | Item model for this book. **These models must be placed in `models/item/modopedia_books` for Modopedia to load them for you**.
font               | ResourceLocation | &cross;  | `modopedia:default`                       | Default font for all formatted text in this book. Other options include `minecraft:default` and `minecraft:uniform`.
text_colour        | HString          | &cross;  | "000000"                                  | Default colour for formatted text in this book.
header_colour      | HString          | &cross;  | "000000"                                  | Default colour for headers in this book.
line_width         | Integer          | &cross;  | 100                                       | Default line width for formatted text in this book.
category_list_type | ResourceLocation | &cross;  | `modopedia:list`                          | Default line width for formatted text in this book.
creative_tab       | ResourceLocation | &cross;  | -                                         | Creative tab this book should be added to.

## Example Book JSON

```
{
  "title": "Example Book",
  "subtitle": "Example Subtitle",
  "landing_text": "$(b)Landing Text$() example!"
  "type": "modopedia:pamphlet",
  "texture": "mymod:custom_texture"
}
```