Adding your own [[Book Types]] in Modopedia is incredibly simple.

## Step 1.) Create a BookType implementation

First, create a class implementing `BookType`. This class will be used to open the screens for your book, there is no requirement on what screens you return, and nulls are also allowed if something is wrong.
```java
public class ClassicBookType implements BookType {

    @Override
    public Screen openLandingScreen(Book book, LocalisedBookContent content) {
        return new ClassicLandingScreen(book, content);
    }

    @Override
    public Screen openCategoryScreen(Book book, LocalisedBookContent content, String category) {
        Category cat = content.getCategory(category);
        return cat != null ? new CategoryScreen(book, content, cat) : null;
    }

    @Override
    public Screen openEntryScreen(Book book, LocalisedBookContent content, String entry) {
        Entry ent = content.getEntry(entry);
        return ent != null ? new EntryScreen(book, content, ent) : null;
    }

}
```

## Step 2.) Registering your BookType

All you need to do now is register your BookType by calling `BookTypes#register` during mod initialisation.
```java
BookTypes.get().register(ResourceLocation.fromNamespaceAndPath("modopedia", "classic"), new ClassicBookType());
```
