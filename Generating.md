## Getting a generator
To get an instance of a generator, you need an instance of OffsetConfig538.  
We will use the OffsetConfig538 instance later to add support for custom objects.
```java
private static final OffsetConfig538 offsetConfig538 = new OffsetConfig538();

public static void main(String[] args) {
    Generator generator = offsetConfig538.getGenerator();
}
```

The Generator has a `generateFromObjects` method which takes in the entries.

## Generating basic values
Say we want to write the file `myConfig.oconf`. To do that we'll need to make a map containing the entries and pass it to the `generateFromObjects` method.  
The `generateFromObjects` method will return a `String` containing the data.  
The built-in types are:
- String
- int
- float
- boolean

Lets create the Map like this:
```java
// We use a LinkedHashMap to make sure the map isn't randomly ordered.
Map<String, Object> entries = new LinkedHashMap<>();
entries.put("myStringValue", "Hello, World!");
entries.put("myIntValue", 1234);
entries.put("myFloatValue", 12.34f);
entries.put("myBooleanValue", true);
```
Now generate the content from the entries:
```java
String fileContent = generator.generateFromObjects(entries);
```
And then write it to our `myConfig.oconf` file:
```java
Files.write(Path.of("myConfig.oconf"), fileContent.getBytes());
```
Now when we run that, out file should contain the following:
```
myStringValue = "Hello, World!"
myIntValue = 1234
myFloatValue = 12.34
myBooleanValue = true

```

What if we wanted comments explaining what a value does?

## Generating with comments
Comments allow us to explain what a specific value does. So how do we add them?  
To add comments we need to use the `generateFromConfigEntries` method instead of `generateFromObjects`.  
The `generateFromConfigEntries` also takes in a map containing the entries, but this time the values are `ConfigEntries`.  
A `ConfigEntry` stores both the comment and the value for a specific entry. It is created like this: `new ConfigEntry("Cool comment", 1234);`  
Let's use `ConfigEntries` instead of `Objects` to add comments:
```java
// We use a LinkedHashMap to make sure the map isn't randomly ordered.
Map<String, ConfigEntry> entries = new LinkedHashMap<>();
entries.put("myStringValue", new ConfigEntry("This is a String value. It has to be surrounded in double quotes", "Hello, World!"));
entries.put("myIntValue", new ConfigEntry("This is an int value.", 1234));
entries.put("myFloatValue", new ConfigEntry("This is a float value.", 12.34f));
entries.put("myBooleanValue", new ConfigEntry("And this is a boolean value. It can be either \"true\" or \"false\"", true));

String fileContent = generator.generateFromConfigEntries(entries);
Files.write(Path.of("myConfig.oconf"), fileContent.getBytes());
```
Now the `myConfig.oconf` file should include comments and look like this:
```
# This is a String value. It has to be surrounded in double quotes
myStringValue = "Hello, World!"
# This is an int value.
myIntValue = 1234
# This is a float value.
myFloatValue = 12.34
# And this is a boolean value. It can be either "true" or "false"
myBooleanValue = true

```

What if we wanted to have different so-called "sections" in the config file?

## Nested values
Nesting allows us to organize our config files.  


Let's try using the following code for populating our Map:
```
entries.put("myFirstSection.myStringValue", "Hello, World!");
entries.put("myFirstSection.myIntValue", 1234);
entries.put("myFirstSection.myFloatValue", 12.34f);
entries.put("myFirstSection.myBooleanValue", true);
entries.put("myFirstSection.anotherSection.myStringValue", "Goodbye, World!");
entries.put("myFirstSection.anotherSection.anotherIntValue", 4321);
entries.put("myFirstSection.anotherSection.anotherBoolean", false);
entries.put("myFirstSection.anotherSection.anotherFloat", 3.14f);
```
As you can see, nested values are accessed by separating the parents and key using dots.  

Now the `myConfig.oconf` file should contain this:
```
# The start of a section is looks like this
myFirstSection:
    myStringValue = "Hello, World!"
    myIntValue = 1234
    myFloatValue = 12.34
    myBooleanValue = true
    anotherSection:
        myStringValue = "Goodbye, World!"
        anotherIntValue = 4321
        anotherBoolean = false
        anotherFloat = 3.14

```

Ok so we can generate values, but what about arrays of values? Can we do those too?

## Arrays
We can generate arrays, and it's actually very easy!  
It's exactly like normal values, just with arrays.  

We just need to use the following code for populating our Map:
```java
entries.put("myIntArray", new int[] {
    1234,
    4321,
    6789,
    9876
});
```
And we should get the following content in our `myConfig.oconf` file: 
```
myIntArray = Tint [
    1234
    4321
    6789
    9876
]

```
It's exactly like with normal values, just arrays need to define their type (prefixed with `T`) and the content is surrounded with [...].

Ok, we have basic values, we have nesting and we have arrays. Is there anything else?  
Well yes, as I mentioned at the start, we can also have Object!  
You can continue learning about Objects [here](Objects)!