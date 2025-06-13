Adding your own [[Book Types]] in Modopedia is incredibly simple.

## Step 1.) Creating a BookType

First, create a class implementing `BookType`, this class will be used to provide data for your `BookScreenFactory`. Every BookType must provide a `Type` which contains it's ID and a `MapCodec<? extends BookType>` used to encode and decode this type. This documentation will not explain how to write codecs. No additional steps are needed for the `BookType` to synchronise correctly, Modopedia will handle that for you.
```java
public record ExampleBookType(String exampleField) implements BookType {

    public static final MapCodec<ExampleBookType> CODEC = RecordCodecBuilder.mapCodec(instance -> instance.group(
            Codec.STRING.fieldOf("example_field").forGetter(ExampleBookType::exampleField)
    ).apply(instance, ExampleBookType::new));
    
    public static final Type<ExampleBookType> TYPE = new Type<>(ResourceLocation.fromNamespaceAndPath("modopedia", "example"), CODEC);

    @Override
    public Type<ExampleBookType> type() {
        return TYPE;
    }

}
```

## Step 2.) Registering your BookType

Next, register your BookType by calling `BookTypeRegistry#register` and providing your `Type`. This should be done from the **Common Entrypoint** of your mod.

```java
BookTypeRegistry.get().register(ExampleBookType.TYPE);
```

## Step 3.) Creating a BookScreenFactory

Now your book has a type and can synchronise correctly, you need to tell Modopedia what to do with that type. This is done by implementing `BookScreenFactory`. The example below is just replicating what the `modopedia:classic` factory does. Returning null from any of these methods will cause Modopedia to not open a screen. Your `BookType` is provided if you need to grab any of your values.

```java
public class ExampleScreenFactory implements BookScreenFactory<ExampleBookType> {

    @Override
    public BookScreen openLandingScreen(ExampleBookType type, Book book, String langCode, LocalisedBookContent content, BookScreen lastScreen) {
        return new ClassicLandingScreen(book, langCode, content);
    }

    @Override
    public BookScreen openCategoryScreen(ExampleBookType type, Book book, String langCode, LocalisedBookContent content, String category, BookScreen lastScreen) {
        Category cat = content.getCategory(category);
        return cat != null ? new CategoryScreen(book, langCode, content, cat, lastScreen) : lastScreen;
    }

    @Override
    public BookScreen openEntryScreen(ExampleBookType type, Book book, String langCode, LocalisedBookContent content, String entry, BookScreen lastScreen) {
        Entry ent = content.getEntry(entry);
        return ent != null ? new EntryScreen(book, langCode, content, ent, lastScreen) : null;
    }

}
```

## Step 4.) Registering your BookScreenFactory

Just like your BookType, `BookScreenFactory` also needs to be registered. This should be done from the **Client Entrypoint** of your mod. Your new BookType should be fully functional after this.
```java
BookScreenFactoryRegistry.get().register(ExampleBookType.TYPE, new ExampleScreenFactory());
```