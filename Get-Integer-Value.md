## getIntValue

`getIntValue(String category, String name)`  
Returns the integer value of the entry in the given `category` with the given `name`. If the entry does not exist, this returns `0`.  
Throws a `NumberFormatException` if the value of the entry is not an integer.

`getIntValue(String name)`  
Returns the integer value of the entry with the given `name`. To access an entry in a category, use the syntax `category:name` in the `name` string. If the entry does not exist, this returns `0`.  
Throws a `NumberFormatException` if the value of the entry is not an integer.  

### Examples
```java
Config cfg = new Config();
cfg.setEntry("integers", "example int", "An example integer", 37);
cfg.setEntry("strings", "example string", "An example string", "asdf");

int a = cfg.getIntValue("integers", "example int"),   // 37
    b = cfg.getIntValue("example int"),               // 0 ("example int" doesn't exist without a category)
    c = cfg.getIntValue("strings", "example string"); // NumberFormatException
```