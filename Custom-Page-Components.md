Modopedia allows you to register your own Page Components for books. I'll be using `TextPageComponent` as an example of how to implement one.

## Step 1.) Create a PageComponent class

First, create a new class extending `net.favouriteless.modopedia.api.books.page_components.PageComponent`, the JavaDocs in the class will explain how to use it.

```java
public class TextPageComponent extends PageComponent {

    @Override
    public void render(GuiGraphics graphics, BookRenderContext context, int mouseX, int mouseY, float partialTicks) {
    }

}
```

## Step 2.) Grab your variables from the lookup

Next, override `init` and use it to grab the values you need from the `Lookup` provided to you. You'll want to cache every value you need here as the `Lookup` is only provided to you once. Make sure to call `super.init` if you want the position and page number to load correctly.

Mandatory fields should use `Lookup#get` while optional fields should use `Lookup#getOrDefault` or `Lookup#has`. The keys used here are what your component JSONs will need to match. If any exceptions are thrown, the component will get replaced with an error component on the page, so the user can see what happened.
```java
public class TextPageComponent extends PageComponent {

    protected List<TextChunk> textChunks = new ArrayList<>();
    protected String rawText;
    protected int width;
    protected int lineHeight;

    @Override
    public void init(Book book, Lookup lookup, Level level) {
        super.init(book, lookup, level);
        width = lookup.getOrDefault("width", book.getLineWidth()).asInt();
        lineHeight = lookup.getOrDefault("line_height", Minecraft.getInstance().font.lineHeight).asInt();
        textChunks = TextParser.parse(lookup.get("text").asString(), width, lineHeight, Style.EMPTY.withFont(book.getFont()).withColor(book.getTextColour()));
    }

    ...
```

## Step 3.) Rendering and click handling

The final step of creating your PageComponent class is to (if your component needs it) implement `render` and/or some page event (e.g. mouse click) handlers. The PoseStack in render is already transformed to the position of the PageComponent and the mouse positions provided are relative to the page.

```java
    ...

    @Override
    public void render(GuiGraphics graphics, BookRenderContext context, int mouseX, int mouseY, float partialTicks) {
        for(TextChunk word : textChunks) {
            word.render(graphics, x, y, mouseX, mouseY);
        }
    }

    @Override
    public boolean mouseClicked(BookRenderContext context, double mouseX, double mouseY, int button) {
        for(TextChunk chunk : textChunks) {
            if(chunk.mouseClicked(context, mouseX, mouseY, button))
                return true;
        }
        return false;
    }

}
```

## Step 4.) Registering your PageComponent

The last thing you need to do for Modopedia to load your new PageComponent is add it to `PageComponentRegistry`. You can do this by calling `PageComponentRegistry#register` from inside your mod's initialiser. The ResourceLocation you provide should be under your mod's ID and be unique.

```java
PageComponentRegistry.get().register(Modopedia.id("text"), TextPageComponent::new);
```