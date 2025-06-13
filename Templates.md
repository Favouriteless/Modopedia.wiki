A template is a group of components which can be re-used from any book. For example, a template for an item showcase might contain a title text component, a body text component and an item component. Modopedia provides a list of built-in templates for common use cases, but you can also create your own using a single JSON file in your resource pack.

## Using Templates

Using a template is very similar to using a regular component; the only difference is that the `type` field in the component's JSON Object is replaced with a `template` field.
```json
{
    "template": "modopedia:text_page",
    "text": "Text, on a page!"
}
```

## Built-in Templates

Modopedia provides a variety of built-in templates for common things, but you're still expected to use these to create your own to aid writing your books. The JSON schema of all available templates and what they look like can be found in [[Built in Templates]].

## Creating a Template

The only thing required to make a new template is a `template.json`. It should be located at `assets/<namespace>/modopedia_books/templates/<template_id>.json` where `namespace` is the ID of your mod or namespace of your modpack, and `template_id` is the ID of your template. Both of these need to follow Minecraft's [ResourceLocation rules](https://minecraft.wiki/w/Resource_location). Inside your template you should define a list containing it's components.
```json
{
  "components": [
    {
      "type": "modopedia:text",
      "x": 0,
      "y": 0,
      "text": "#passthrough"
    },
    {
      "type": "modopedia:tooltip",
      "x": 10,
      "y": 0,
      "width": 30,
      "height": 9,
      "tooltip": ["Example tooltip line 1", "Line 2"]
    }
  ]
}
```

### Variable Passthrough

If the value of a component's variable begins with #, like `text` in the example above, it will be read as a "passthrough variable". This means that the value of the variable will be grabbed from the template component using the template. For example, if you put the following in your Entry json:
```json
"components": [
    {
      "template": "modopedia:test_template",
      "passthrough": "This gets passed through!"
    }
]
```
The value of `text` on the text component here would be `"This gets passed through!"`.

### Variable Types

By default, variables only support primitives and a select few codecs provided by Minecraft or Modopedia. All of the supported types are listed below:

* String
* Integer
* Long
* Float
* Double
* Boolean
* ResourceLocation (single, array or list)
* CompoundTag (single, array or list)
* ItemStack (single, array or list)
* ItemStack list list (Modopedia has it's own codec for this, inner lists can be a tag key)
* Multiblock
* StateMatcher
* Justify
* CompoundTag
* BlockState (string format)
* A Stream of any of the above. This will be an array in JSON.

The API allows you to register new codecs as needed, just call `Variable#registerCodec` from your mod's initialiser.

### Nesting

Templates fully support nesting, just put a template component inside your template.