`PageComponent`s are the most basic building block of a Modopedia book, used to add content to a page. Modopedia provides a variety of built-in components for you to use in your books, all of them have different JSON schemas and are documented below.

Every component has a number of fields which can be used to configure it. Each of these fields should be included as a key value pair on the JSON Object for the component.

---

### Common Fields

Modopedia has a couple fields which are used on every type of Page Component. These are:

ID       | Type    | Required | Default  | Description                          
-------- | ------- | -------- | -------- | --------------------------
x        | Integer | *No*     | 0        | The X position of the component on the page.
y        | Integer | *No*     | 0        | The Y position of the component on the page.

### Header (`modopedia:header`)
A header is bolder text used to denote the start of a page or section of a page.

ID        | Type        | Required   | Default  | Description                          
--------- | ----------- | ---------- | -------- | --------------------------
text      | String      | *Yes*      | -        | Text to be displayed.
centered  | boolean     | *No*       | true     | If true, header will center on page.
colour    | HString     | *No*       | *        | Colour of header text. Defaults to book's header colour.
bold      | boolean     | *No*       | false    | If true, header will be bold.
underline | boolean     | *No*       | false    | If true, header will be underlined.

### Text Box (`modopedia:text`)
A text box allows you to display a body of formatted text on a page. This will likely be the component you use the most often.

ID         | Type       | Required   | Default  | Description                          
---------- | ---------- | ---------- | -------- | --------------------------
text       | FString    | *Yes*      | -        | Text to be displayed.
width      | Integer    | *No*       | *        | The width at which lines of text will wrap. Defaults to the book's line width.
lineHeight | String     | *No*       | 9        | The spacing between lines of text.

### Image Gallery (`modopedia:image`)
An image gallery will display an image from a resource pack on the page. If multiple images are specified, the gallery will include a small arrow button to change image.

ID         | Type               | Required   | Default  | Description                          
---------- | ------------------ | ---------- | -------- | --------------------------
images     | ResourceLocation[] | *Yes*      | -        | The images to be displayed.
width      | Integer            | *No*       | 100      | The width of the images on the page.
height     | Integer            | *No*       | 100      | The height of the images on the page.

### Tooltip Area (`modopedia:tooltip`)
Shows a text tooltip when the mouse is over a specified area. Can be used to add alt text to image galleries or for anything else you want.

ID         | Type     | Required   | Default  | Description                          
---------- | -------- | ---------- | -------- | --------------------------
tooltip    | String[] | *Yes*      | -        | The tooltip strings to be displayed. Each string is a new line.
width      | Integer  | *Yes*      | -        | The width of the hover area.
height     | Integer  | *Yes*      | -        | The height of the hover area.

### Separator (`modopedia:separator`)
Renders a separator on the page, which will be taken from the [[Book Textures]]. Separators have extra fields and the X position will be ignored, it will automatically center itself using the book's line width.

### Item Gallery (`modopedia:item`)
An item gallery will display an ItemStack on the page. If multiple ItemStacks are specified, they will be laid out in rows going horizontally. You can get a column by setting the row width to 1.

ID      | Type        | Required   | Default | Description                          
------- | ----------- | ---------- | ------- | --------------------------
items   | ItemStack[] | *Yes*      | -       | The items to be displayed in the gallery.
row_max | Integer     | *No*       | MAX     | The maximum number of items per row.
padding | Integer     | *No*       | 16      | The padding between items in the gallery.