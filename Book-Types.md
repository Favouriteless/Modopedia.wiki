A `BookType` is essentially a factory for the Screens any given book will open. These are mostly quite similar and should not be confused with [[Book Textures]]. Modopedia provides a few built-in types but other mod developers may wish to add their own to suit their needs. 

The available book types are listed below alongside what they do.

## Classic (`modopedia:classic`)

Classic patchouli-styled book with a landing screen containing categories, and each category containing a list of entries. Users coming from patchouli will find this type of book the most familiar and it is the default type for all books.

<p align="center">
  <img src="images/book_types/classic.png" alt="Classic book type"/>
</p>

## Pamphlet (`modopedia:pamphlet`)

A pamphlet is another book type from Patchouli. In this type, the book will open directly into it's first category. Modopedia allows you to choose which category this is via the `display_on_front_page` field in `category.json`. The first category found with this value as true will be the one Modopedia opens.

<p align="center">
  <img src="images/book_types/pamphlet.png" alt="Classic book type"/>
</p>

## Page (`modopedia:page`)

A page is a book which only contains one single entry and will open straight into it, with no category or landing screens. If you have multiple entries, Modopedia will not gaurantee which one it opens, it will just open the first one it finds.

<p align="center">
  <img src="images/book_types/page.png" alt="Classic book type"/>
</p>