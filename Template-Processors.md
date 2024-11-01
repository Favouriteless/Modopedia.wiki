A template processor is used to transform a `MutableLookup` before components are initialised with it. This allows mod developers to do things like grab items from a recipe and pass those into template components. Creating a Template Processor is extremely simple:

## Step 1.) Create a TemplateProcessor 

TemplateProcessor is a functional interface, you could just pass a lambda or method reference into registration but for the purposes of the documentation it's being implemented as a class. In this example we'll just be replacing `input_string` with 'b' if it was 'a'.
```java
public class MyTemplateProcessor implements TemplateProcessor {

    @Override
    public void init(MutableLookup lookup, Level level) {
        String input = lookup.get("input_string").asString();

        if(input.equals("a"))
            lookup.set("input_string", Variable.of("b"));
    }

}
```

## Step 2.) Registering your Template Processor

All you need to do now is register your Template Processor by calling `ModopediaApi#registerTemplateProcessor` during mod initialisation. The ID you provide should match the one you specified in your `template.json` (See [[Templates]]).
```java
ModopediaApi.get().registerTemplateProcessor(ResourceLocation.fromNamespaceAndPath("mymod", "myprocessor"), MyTemplateProcessor());
```
