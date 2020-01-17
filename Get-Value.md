## getValue

`getValue(String category, String name)`  
Returns the string value of the entry in the given `category` with the given `name`. If the entry does not exist, this returns `null`.

`getValue(String name)`  
Returns the string value of the entry with the given `name`. To get an entry from a category, use the syntax `category:name` in the `name` string. If the entry does not exist, this returns `null`.

### Examples
```java
Config cfg = new Config();
cfg.setEntry("example", "entry", "an example", "asdf");

String a = cfg.getValue("example", "entry"), // Returns "asdf"
       b = cfg.getValue("entry"),            // Returns null
       c = cfg.getValue("example:entry");    // Returns "asdf"
```