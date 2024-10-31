Modopedia has it's own simplified version of markdown used for text formatting, fields which support this will be marked as `formattable` in the documentation. Text formatting works by supplying `Formatting Tags` which change the style of text. For example:
```
This text has ($b)bold$() inside it
```
This will be displayed as "This text has **bold** inside it".

## Default Formatting Tags

* **$(b)** - Bold
* **$(/b)** - Stop bold
* **$(i)** - Italics
* **$(/i)** - Stop italics
* **$(u)** - Underline
* **$(/u)** - Stop underline
* **$(o)** - Obfuscated
* **$(/o)** - Stop obfuscated
* **$(s)** - Strikethrough
* **$(/s)** - Stop strikethrough
* **$(c:mycolor)** - Text colour where `mycolor` is a hex colour code (e.g. `#FF0000`), a ChatFormatting name (e.g. red, dark_red) or a ChatFormatting ID (0-15)
* **$(l:https://...)** - Opens link when clicked
* **$(clip:text)** - Copy `text` to clipboard when clicked
* **$(cmd:/command)** - Run `command` as a command when clicked
* **$(/l) $(/clip) $(/cmd)** - Stop current click event (link, clipboard or command)
* **$(t:tooltip)** - Show `tooltip` as a tooltip when hovering
* **$(/t)** - Stop current hover event (tooltip)
* **$()** - Clear all formatting

## Example Formatted Paragraph
The following is an example of a formatted paragraph and how the mod displays it ingame.
```
$(c:#32A852)Testing text $(t:tooltipped)with$()$(b) $(u)bold$(/b) and$(c:red) red $(i)$(l:https://https://docs.neoforged.net/)italic$() text! And a bunch of$(b) text to make it longer\n\nplus$(/b) newline test. j1io34joi1m4ojpasdqenrmioermtcf
```

