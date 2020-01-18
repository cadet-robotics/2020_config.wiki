## getCategories

`getCategories()`  
Returns a `Set<String>` of the categories as found from the available entries. If entries exist without a category, one of the categories is an empty string.

### Examples
```java
// With Config someConfig
System.out.println("Available Categories:");
for(String cat : getCategories) {
    System.out.println(cat);
}
```