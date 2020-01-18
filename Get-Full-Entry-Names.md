## getFullEntryNames

`getFullEntryNames(String category)`  
Returns a `Set<String>` of the _full_ entry names in the given `category`, in the syntax `category:name`. Use `getEntryNames` to only get the names. With full entry names, you can use `getValue` or `getDescription` with only that string. Pass an empty string to `category` in order to get items without a category.

### Examples
```java
// With Config someConfig
for(String name : someConfig.getFullEntryNames("examples")) { // This will print the information for all values in the "examples" category
    System.out.println("Name: " + name.substring(name.indexOf(":") + 1) +
                     "\nCategory: " + name.substring(0, name.indexOf(":")) +
                     "\nDescription: " + someConfig.getDescription(name) +
                     "\nValue: " + someConfig.getValue(name) + "\n");
}
```