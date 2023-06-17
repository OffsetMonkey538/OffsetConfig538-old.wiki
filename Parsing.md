## Getting a parser
To get an instance of a parser, you need an instance of OffsetConfig538.  
We will use the OffsetConfig538 instance later to add support for custom objects.
```java
private static final OffsetConfig538 offsetConfig538 = new OffsetConfig538();

public static void main(String[] args) {
    Parser parser = offsetConfig538.getParser();
}
```

The Parser has a `parse` method which takes in the content.

## Parsing basic values
Say we want to read the file `myConfig.oconf`. To do that we'll need to get the content of the file and pass it to the `parse` method.  
The `parse` method will return a `Map<String, Object>` where String is the key of the entry and Object is the value of the entry.  
The built-in types are:
- String
- int
- float
- boolean

Lets create the `myConfig.oconf` file with the following content:
```
# It's fine to have comments, empty lines and trailing whitespaces.
# But we do not allow in-line comments. So the following would throw and exception while parsing:
# myBrokenValue = 1234 # this is an integer value

# This is a String value. It has to be surrounded in double quotes
myStringValue = "Hello, World!"

# This is an int value.
myIntValue = 1234

# This is a float value.
myFloatValue = 12.34

# And this is a boolean value. It can be either "true" or "false"
myBooleanValue = true
```
Now lets read that into a String: 
```java
String fileContent = Files.readString(Path.of("myConfig.oconf"));
```
And then parse it using our Parser and print the parsed values:
```java
Map<String, Object> parsedContent = parser.parse(fileContent);

for (Map.Entry<String, Object> entry : parsedContent.entrySet()) {
    System.out.printf("%s = %s\n", entry.getKey(), entry.getValue().toString());
}
```
Now when we run that, we see the following output:
```
myStringValue = Hello, World!
myIntValue = 1234
myFloatValue = 12.34
myBooleanValue = true
```

What if we wanted to have different so-called "sections" in the config file?

## Nested values
Nesting allows us to organize our config files.  
Let's try replacing the contents of `myConfig.oconf` with this:
```
# The start of a section is looks like this
myFirstSection:
    # Values in sections have to be indented

    # This is a String value. It has to be surrounded in double quotes
    myStringValue = "Hello, World!"

    # This is an int value
    myIntValue = 1234

    # This is a float value
    myFloatValue = 12.34

    # And this is a boolean value. It can be either "true" or "false"
    myBooleanValue = true

    # You can also have multiple levels of nesting!
    anotherSection:
        myStringValue = "Goodbye, World!"
        anotherIntValue = 4321
        anotherBoolean = false
        anotherFloat = 3.14
```
Now when parsing we get the following output: 
```
myFirstSection.myStringValue = Hello, World!
myFirstSection.myIntValue = 1234
myFirstSection.myFloatValue = 12.34
myFirstSection.myBooleanValue = true
myFirstSection.anotherSection.myStringValue = Goodbye, World!
myFirstSection.anotherSection.anotherIntValue = 4321
myFirstSection.anotherSection.anotherBoolean = false
myFirstSection.anotherSection.anotherFloat = 3.14
```
As you can see, nested values are accessed by separating the parents and key using dots.