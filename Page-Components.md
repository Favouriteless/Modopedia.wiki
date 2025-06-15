`PageComponent`s are the most basic building block of a Modopedia book, used to add content to a page. Modopedia provides a variety of built-in components for you to use in your books, all of them have different JSON schemas and are documented below.

Every component has a number of fields which can be used to configure it. Each of these fields should be included as a key value pair on the JSON Object for the component.

---

### Common Fields

Modopedia has a couple fields which are used on every type of Page Component. These are:

ID       | Type    | Required | Default  | Description                          
-------- | ------- | -------- | -------- | --------------------------
x        | Integer | &cross;  | 0        | X position of the component on the page.
y        | Integer | &cross;  | 0        | Y position of the component on the page.

### Header (`modopedia:header`)
A header is bolder text used to denote the start of a page or section of a page.

ID        | Type        | Required | Default  | Description                          
--------- | ----------- | -------- | -------- | --------------------------
text      | String      | &check;  | -        | Text to be displayed.
centered  | Boolean     | &cross;  | true     | If true, header will center on page.
colour    | HString     | &cross;  | *        | Colour of header text. Defaults to book's header colour.
bold      | Boolean     | &cross;  | false    | If true, header will be bold.
underline | Boolean     | &cross;  | false    | If true, header will be underlined.

### Text Box (`modopedia:text`)
A text box allows you to display a body of formatted text on a page. This will likely be the component you use the most often.

ID          | Type       | Required | Default  | Description                          
----------- | ---------- | -------- | -------- | --------------------------
text        | FString    | &check;  | -        | Text to be displayed.
width       | Integer    | &cross;  | *        | Width at which lines of text will wrap. Defaults to the book's line width.
line_height | String     | &cross;  | 9        | Spacing between lines of text.
justify     | String*    | &cross;  | left     | Margin text inside the box should be justified on. Can be `left`, `center` or `right`

### Image Gallery (`modopedia:image`)
An image gallery will display an image from a resource pack on the page. If multiple images are specified, the gallery will include a small arrow button to change image.

ID         | Type               | Required | Default  | Description                          
---------- | ------------------ | -------- | -------- | --------------------------
images     | ResourceLocation[] | &check;  | -        | Images to be displayed.
width      | Integer            | &cross;  | 100      | Width of the images on the page.
height     | Integer            | &cross;  | 100      | Height of the images on the page.

### Tooltip Area (`modopedia:tooltip`)
Shows a text tooltip when the mouse is over a specified area. Can be used to add alt text to image galleries or for anything else you want.

ID         | Type     | Required | Default | Description                          
---------- | -------- | -------- | ------- | --------------------------
tooltip    | String[] | &check;  | -       | Tooltip strings to be displayed. Each string is a new line.
width      | Integer  | &check;  | -       | Width of the hover area.
height     | Integer  | &check;  | -       | Height of the hover area.

### Separator (`modopedia:separator`)
Renders a separator on the page, which will be taken from the [[Book Textures]]. Separators have extra fields and the X position will be ignored, it will automatically center itself using the book's line width.

### Item Gallery (`modopedia:item`)
An item gallery will display an ItemStack on the page. If multiple ItemStacks are specified, they will be laid out in rows going horizontally. You can get a column by setting the row width to 1.

ID      | Type          | Required | Default | Description                          
------- | ------------- | -------- | ------- | --------------------------
items   | ItemStack[][] | &check;  | -       | Items to be displayed in the gallery.
row_max | Integer       | &cross;  | MAX     | Maximum number of items per row.
padding | Integer       | &cross;  | 16      | Padding between items in the gallery.

### Multiblock Display (`modopedia:multiblock`)
Renders a multiblock on the page. **Must have either `multiblock_id` or `multiblock`, if both are present the ID will be prioritised.**

ID            | Type             | Required | Default | Description                          
------------- | ---------------- | -------- | ------- | --------------------------
multiblock_id | ResourceLocation | *        | -       | ID of the multiblock to be rendered.
multiblock    | Multiblock       | *        | -       | Multiblock to be rendered.
width         | Integer          | &cross;  | 100     | Width of the viewing window.
height        | Integer          | &cross;  | 100     | Height of the viewing window.
offset_x      | Float            | &cross;  | 0       | X viewing offset of the multiblock.
offset_y      | Float            | &cross;  | 0       | Y viewing offset of the multiblock.
scale         | Float            | &cross;  | 0       | Scale of the multiblock.
no_offsets    | Boolean          | &cross;  | false   | If true, blocks with an offset function (like flowers) will not be offset.
view_angle    | Float            | &cross;  | 30      | X axis angle the multiblock will be viewed at. Default is isometric.

### Entity Display (`modopedia:entity`)
Renders an entity on the page.

ID       | Type             | Required | Default | Description                          
-------- | ---------------- | -------- | ------- | --------------------------
entity   | ResourceLocation | &check;  | -       | ID of the entity to be rendered.
tag      | CompoundTag      | &cross;  | -       | NBT data to be applied to the entity.
width    | Integer          | &cross;  | 100     | Width of the viewing window.
height   | Integer          | &cross;  | 100     | Height of the viewing window.
offset_y | Float            | &cross;  | 0       | Y viewing offset of the entity.

### Item Showcase (`modopedia:showcase`)
Renders a large item on the page in 3D. Multiple items or a tag can be used to cycle between items.

ID       | Type             | Required | Default | Description                          
-------- | ---------------- | -------- | ------- | --------------------------
items    | ItemStack[]      | &check;  | -       | Items to be rendered.
width    | Integer          | &cross;  | 100     | Width of the viewing window.
height   | Integer          | &cross;  | 100     | Height of the viewing window.
scale    | Float            | &cross;  | 1       | Scale of the item

### Large Frame (`modopedia:large_frame`)
Renders a large frame on the page. This is taken from the [[Book Textures]].

### Medium Frame (`modopedia:medium_frame`)
Renders a large frame on the page. This is taken from the [[Book Textures]].

### Small Frame (`modopedia:small_frame`)
Renders a large frame on the page. This is taken from the [[Book Textures]].

### Crafting Frame (`modopedia:crafting_grid`)
Renders a crafting grid on the page. This is taken from the [[Book Textures]].

### Crafting Frame (`modopedia:crafting_arrow`)
Renders a crafting arrow on the page. This is taken from the [[Book Textures]].

### Crafting Frame (`modopedia:crafting_flame`)
Renders a crafting flame on the page. This is taken from the [[Book Textures]].