## getDescription

`getDescription(String category, String name)`  
Returns the description of the entry in the given `category` with the given `name`. If the entry does not exist, this returns `null`.

`getDescription(String name)`  
Returns the description of the entry with the given `name`. To access entries in a category, use the syntax `category:name` in the `name` string. If the entry does not exist, this returns `null`.

### Examples
```java
Config cfg = new Config();
cfg.setEntry("examples", "example 1", "The first example", "");
cfg.setEntry("examples", "example 2", "The second example", "");

String a = cfg.getDescription("examples:example 1"),    // "The first example"
       b = cfg.getDescription("example 1"),             // null
       c = cfg.getDescription("examples", "example 2"); // "The second example"
```