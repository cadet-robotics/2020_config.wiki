## getEntryNames

`getEntryNames(String category)`  
Returns a `Set<String>` of the names of every entry in the given `category`. To get information from their entries, use both the category and name strings in `getValue` and `getDescription`. Pass an empty string to `category` to get the names of entries without a category

### Examples
```java
// With Config someConfig
String category = "examples";
for(String name : someConfig.getEntryNames(category)) { // Prints the information of all entries in the category
    System.out.println("Name: " + name +
                     "\nCategory: " + category +
                     "\nDescription: " + someConfig.getDescription(category, name) +
                     "\nValue: " + someConfig.getValue(category, name) + "\n");
}
```