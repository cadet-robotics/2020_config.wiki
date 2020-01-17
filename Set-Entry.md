## setEntry

`setEntry(String category, String name, String description, String value)`  
`setEntry(String category, String name, String description, int value)`  
Sets the entry in the given `category` with the given `name` to have the given `description` and `value`, creating a new Entry and replacing the old entry if it exists.

`setEntry(String name, String description, String value)`  
`setEntry(String name, String description, int value)`  
Sets the entry with the given `name` to have the given `description` and `value`, creating a new Entry and replacing the old entry if it exists. To set an entry in a category, use the syntax `category:name` in the `name` string.

`setEntry(ConfigEntry entry)`  
Internal method that sets a full entry, not available to users.

### Examples
```java
// These two lines do the same thing
someConfig.setEntry("example category", "example entry", "An example entry called 'example entry' found in 'example category'", "asdf");
someConfig.setEntry("example category:example entry", "An example entry called 'example entry' found in 'example category'", "asdf");
```