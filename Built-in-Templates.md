Modopedia provides a variety of built-in templates for common things, but you're still expected to use these to create your own to aid writing your books. The JSON schema of all available templates and what they look like can be found on this page.

## Headered Text (`modopedia:headered_text`)

Contains a body of formatted text with a header and separator. The text will automatically align itself underneath the separator.

<p align="center">
  <img  src="images/templates/headered_text.png" alt="Headered text template"/>
</p>

### JSON Schema

ID          | Type    | Required | Default | Description                          
----------- | ------- | -------- | ------- | --------------------------
header      | String  | &check;  | -       | Header text.
text        | FString | &check;  | -       | Formatted text to show under the header.
width       | Integer | &cross;  | *       | Width of the text box. Defaults to the book's line width.
line_height | Integer | &cross;  | 9       | Spacing between lines of text.
centered    | Boolean | &cross;  | true    | If true, header will be centered.
bold        | Boolean | &cross;  | false   | If true, header will be bold.
underline   | Boolean | &cross;  | false   | If true, header will be underlined.

## Framed Item (`modopedia:framed_item`)

Contains an item component inside a small frame. The frame will automatically adjust it's position so the 16x16 item is centered.

<p align="center">
  <img  src="images/templates/framed_item.png" alt="Framed item template"/>
</p>

### JSON Schema

ID     | Type          | Required | Default | Description                          
------ | ------------- | -------- | ------- | --------------------------
items  | ItemStack[][] | &check;  | -       | Items to be shown inside the frame.

## Medium Framed Image (`modopedia:medium_framed_image`)

Contains an image gallery inside a medium frame. The frame will automatically adjust it's position so a 50x50 image is centered.

<p align="center">
  <img  src="images/templates/medium_framed_image.png" alt="Medium framed image template"/>
</p>

### JSON Schema

ID      | Type               | Required | Default | Description                          
------- | ------------------ | -------- | ------- | --------------------------
images  | ResourceLocation[] | &check;  | -       | Images to be shown inside the frame

## Large Framed Image (`modopedia:large_framed_image`)

Contains an image gallery inside a large frame. The frame will automatically adjust it's position so a 100x100 image is centered.

<p align="center">
  <img src="images/templates/large_framed_image.png" alt="Large framed image template"/>
</p>


### JSON Schema

ID      | Type               | Required | Default | Description                          
------- | ------------------ | -------- | ------- | --------------------------
images  | ResourceLocation[] | &check;  | -       | Images to be shown inside the frame

## Medium Framed Multiblock (`modopedia:medium_framed_multiblock`)

Contains a multiblock display inside a medium frame. The frame will automatically adjust it's position so a 50x50 multiblock display is centered.

<p align="center">
  <img src="images/templates/medium_framed_multiblock.png" alt="Medium framed multiblock template"/>
</p>

### JSON Schema

ID            | Type             | Required | Default | Description                          
------------- | ---------------- | -------- | ------- | --------------------------
multiblock_id | ResourceLocation | *        | -       | The ID of the multiblock to be rendered.
multiblock    | Multiblock       | *        | -       | The multiblock to be rendered.
offset_x      | Float            | &cross;  | 0       | X viewing offset of the multiblock.
offset_y      | Float            | &cross;  | 0       | Y viewing offset of the multiblock.
offset_z      | Float            | &cross;  | 0       | Z viewing offset of the multiblock.

## Large Framed Multiblock (`modopedia:large_framed_multiblock`)

Contains a multiblock display inside a large frame. The frame will automatically adjust it's position so a 100x100 multiblock display is centered.

<p align="center">
  <img src="images/templates/large_framed_multiblock.png" alt="Large framed multiblock template"/>
</p>

### JSON Schema

ID            | Type             | Required | Default | Description                          
------------- | ---------------- | -------- | ------- | --------------------------
multiblock_id | ResourceLocation | *        | -       | The ID of the multiblock to be rendered.
multiblock    | Multiblock       | *        | -       | The multiblock to be rendered.
offset_x      | Float            | &cross;  | 0       | X viewing offset of the multiblock.
offset_y      | Float            | &cross;  | 0       | Y viewing offset of the multiblock.
offset_z      | Float            | &cross;  | 0       | Z viewing offset of the multiblock.

## Shaped Recipe (`modopedia:shaped_recipe`)

Contains the inputs and outputs of a shaped crafting recipe. All frames should automatically adjust their positions to fit. Hovering over the arrow should display a tooltip with the type of recipe on it.

<p align="center">
  <img src="images/templates/shaped_recipe.png" alt="Shaped recipe template"/>
</p>

### JSON Schema

ID     | Type             | Required | Default | Description                          
------ | ---------------- | -------- | ------- | --------------------------
recipe | ResourceLocation | &check;  | -       | The ID of the recipe to be displayed.

## Shapeless Recipe (`modopedia:shapeless_recipe`)

Contains the inputs and outputs of a shapeless crafting recipe. All frames should automatically adjust their positions to fit. Hovering over the arrow should display a tooltip with the type of recipe on it.

<p align="center">
  <img src="images/templates/shapeless_recipe.png" alt="Shapeless recipe template"/>
</p>

### JSON Schema

ID     | Type             | Required | Default | Description                          
------ | ---------------- | -------- | ------- | --------------------------
recipe | ResourceLocation | &check;  | -       | The ID of the recipe to be displayed.

## Smelting, Blasting and Smoking Recipes (`modopedia:smelting_recipe`, `modopedia:blasting_recipe`, `modopedia:smoking_recipe`)

Contains the inputs and outputs of a cooking recipe. All frames should automatically adjust their positions to fit. Hovering over the arrow should display a tooltip with the type of recipe on it. Each of these three templates are interchangable, the only difference is the translation key used for the hover text.

<p align="center">
  <img src="images/templates/cooking_recipe.png" alt="Cooking recipe templates"/>
</p>

### JSON Schema

ID     | Type             | Required | Default | Description                          
------ | ---------------- | -------- | ------- | --------------------------
recipe | ResourceLocation | &check;  | -       | The ID of the recipe to be displayed.

## Medium Framed Entity (`modopedia:medium_framed_entity`)

Contains an entity display inside a medium frame. The frame will automatically adjust it's position so a 50x50 entity display is centered.

<p align="center">
  <img src="images/templates/medium_framed_entity.png" alt="Medium framed entity template"/>
</p>

### JSON Schema

ID       | Type             | Required | Default | Description                          
-------- | ---------------- | -------- | ------- | --------------------------
entity   | ResourceLocation | &check;  | -       | ID of the entity to be rendered.
tag      | CompoundTag      | &cross;  | -       | NBT data to be applied to the entity.
offset_y | Float            | &cross;  | 0       | Y viewing offset of the entity.

## Large Framed Entity (`modopedia:large_framed_entity`)

Contains an entity display inside a large frame. The frame will automatically adjust it's position so a 100x100 entity display is centered.

<p align="center">
  <img src="images/templates/large_framed_entity.png" alt="Large framed entity template"/>
</p>

### JSON Schema

ID       | Type             | Required | Default | Description                          
-------- | ---------------- | -------- | ------- | --------------------------
entity   | ResourceLocation | &check;  | -       | ID of the entity to be rendered.
tag      | CompoundTag      | &cross;  | -       | NBT data to be applied to the entity.
offset_y | Float            | &cross;  | 0       | Y viewing offset of the entity.