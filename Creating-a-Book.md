Books in Modopedia are defined by two parts; the `book.json` located in your datapack and the book folder in your resource pack which contains the contents of your book in all of the languages it's available in.

## Book.json (Datapack)

Every book starts with a `book.json` used to define the basic properties of the book such as the title, subtitle, type and more. The `book.json` for your book should be in a datapack located at `data/<namespace>/modopedia_books/<book_id>.json` where `namespace` is the ID of your mod or namespace of your modpack, and `book_id` is the ID of your book. Both of these need to follow Minecraft's [ResourceLocation rules](https://minecraft.wiki/w/Resource_location).

The full structure of `book.json` can be viewed here [[Book JSON]].

## Book Contents (Resource Pack)

The contents of every book can be broken down into two parts; Categories and Entries. Each of these is defined by JSON files within your resource pack. All book contents will be located under `assets/<namespace>/modopedia_books/<book_id>/<lang_code>` where `namespace` and `book_id` are as explained above, while the `lang_code` is the language code for that set of content. This location will be referred to as the `BASE_LOCATION` of that set of content.

### Localisation (Language)

Modopedia supports having a different set of content for different languages. By default, books attempt to use the language selected by user, but will default to `en_us` (can be changed via book.json) if content for that language can't be found. The language for a set of content is defined by the language code used in it's folder, as mentioned above.

### Entries

An Entry is a collection of Pages you should use to give information about a specific topic. For example, the "Iron Ore" entry might contain pages about where to find Iron Ore and what it can be used for. All entries for a content set should be located at `BASE_LOCATION/entries/<entry_id>.json` where `entry_id` will be the ID the entry is referred to within this book.

The full JSON structure of an Entry can be viewed here [[Entry JSON]].

### Categories

A Category is a collection of entries used to organise them. In the `modopedia:classic` (default) book type a category is **required** for an Entry to appear in a book. All categories for a content set should be located at `BASE_LOCATION/categories/<category_id>.json` where `category_id` will be the ID the category is referred to within this book.

The full JSON structure of a Category can be viewed here [[Category JSON]].
