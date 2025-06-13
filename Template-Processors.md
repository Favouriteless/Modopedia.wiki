A template processor is used to transform a `MutableLookup` before components are initialised with it. This allows mod developers to do things like grab items from a recipe and pass those into template components. Creating a Template Processor is extremely simple:

## Step 1.) Create a TemplateProcessor 

TemplateProcessor is a functional interface, you could just pass a lambda or method reference into registration but for the purposes of the documentation it's being implemented as a class. In this example we'll just be replacing `input_string` with 'b' if it was 'a'.
```java
public class MyTemplateProcessor implements TemplateProcessor {

    @Override
    public void init(Book book, MutableLookup lookup, Level level) {
        String input = lookup.get("input_string").asString();

        if(input.equals("a"))
            lookup.set("input_string", Variable.of("b"));
    }

}
```

## Step 2.) Registering your Template Processor

All you need to do now is register your Template Processor by calling `TemplateRegistry#registerTemplateProcessor` during mod initialisation. To make a template use your new processor, you need to add a `processor` field to the template pointing at your processor's ID. For example, `"processor": "mymod:myprocessor"`.
```java
TemplateRegistry.get().registerTemplateProcessor(ResourceLocation.fromNamespaceAndPath("mymod", "myprocessor"), new MyTemplateProcessor());
```
