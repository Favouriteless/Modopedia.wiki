A `BookTexture` is not just a texture-- it is a JSON file containing information about a texture such as it's file path, dimensions, the size of the texture and where various widgets are. This feature is one of the things which makes Modopedia stand out from other guidebook mods.

### Resource Pack Location

`assets/<namespace>/modopedia_books/book_textures/<book_texture>.json` where `namespace` is the ID of your mod or namespace of your modpack, and `book_texture` is the ID of your texture. Both of these need to follow Minecraft's [ResourceLocation rules](https://minecraft.wiki/w/Resource_location). Inside your template you should define a list containing it's components.

When using your BookTexture, the ID you should provide is `namespace:book_texture`.


### JSON Schema

The following properties are available in your `booktexture.json`.

ID             | Type             | Required | Default | Description                          
-------------- | ---------------- | -------- | ------- | --------------------------
texture        | ResourceLocation | *Yes*    | -       | The location of the texture to be used, with .png included.
width          | Integer          | *Yes*    | -       | The width of the book on the texture.
height         | Integer          | *Yes*    | -       | The height of the book on the texture.
tex_width      | Integer          | *Yes*    | -       | The full width of the texture file.
tex_height     | Integer          | *Yes*    | -       | The full height of the texture file.
pages          | Rectangle[]*     | *Yes*    | -       | An array containing 1 or more Rectangles to be used as pages (see below).
left_button    | WidgetDetails*   | *Yes*    | -       | WidgetDetails for the left arrow button (see below).
right_button   | WidgetDetails*   | *Yes*    | -       | WidgetDetails for the right arrow button (see below).
back_button    | WidgetDetails*   | *Yes*    | -       | WidgetDetails for the back button (see below).
refresh_button | WidgetDetails*   | *Yes*    | -       | WidgetDetails for the refresh book button (see below).
separator      | Rectangle*       | *Yes*    | -       | Rectangle with the location and size of the separator widget (see below).

### Rectangle
Rectangle is an object used to describe the location and size of a rectangle on a book's texture. You need at least one, but there are no restrictions on how many you can have. Feel free to make your textures as unique as you want!

ID     | Type    | Required | Default | Description                          
------ | ------- | -------- | ------- | --------------------------
x      | Integer | *Yes*    | -       | The x location of the page.
y      | Integer | *Yes*    | -       | The y location of the page.
width  | Integer | *Yes*    | -       | The width of the page.
height | Integer | *Yes*    | -       | The height of the page.

### WidgetDetails
WidgetDetails is similar to Rectangle-- it's an object used to describe a widget on the texture and where it should be rendered on the Screen. There is a chance some custom BookTypes may not use these but the built-in ones all do and the codec requires them to be present.

ID     | Type    | Required | Default | Description                          
------ | ------- | -------- | ------- | --------------------------
x      | Integer | *Yes*    | -       | The x location the widget should be displayed at on the Screen.
y      | Integer | *Yes*    | -       | The y location the widget should be displayed at on the Screen.
width  | Integer | *Yes*    | -       | The width of the widget in pixels.
height | Integer | *Yes*    | -       | The height of the widget in pixels.
u      | Integer | *Yes*    | -       | The x location of the widget on the texture.
v      | Integer | *Yes*    | -       | The y location of the widget on the texture.

## Example BookTexture JSON
Here's the default BookTexture provided by Modopedia as an example of how to write one of these JSON files.

```json
{
  "texture": "modopedia:textures/gui/book/default.png",
  "width": 271,
  "height": 180,
  "tex_width": 512,
  "tex_height": 512,
  "pages": [
    {
      "x": 24,
      "y": 15,
      "width": 100,
      "height": 148
    },
    {
      "x": 147,
      "y": 15,
      "width": 100,
      "height": 148
    }
  ],
  "left_button": {
    "x": 0,
    "y": 182,
    "width": 18,
    "height": 8,
    "u": 0,
    "v": 180
  },
  "right_button": {
    "x": 253,
    "y": 182,
    "width": 18,
    "height": 8,
    "u": 19,
    "v": 180
  },
  "back_button": {
    "x": 126,
    "y": 182,
    "width": 18,
    "height": 10,
    "u": 54,
    "v": 180
  },
  "refresh_button": {
    "x": 0,
    "y": 0,
    "width": 16,
    "height": 16,
    "u": 38,
    "v": 180
  }
}
```