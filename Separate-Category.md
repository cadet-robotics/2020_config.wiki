## separateCategory

`separateCategory(String category)`  
Returns a new `Config` object containing only the specified category, as the blank category. The file location used in the new object is changed to prevent overwriting the original, full config.

### Examples
```java
// With Config someConfig, file at example.json
Config justExamples = someConfig.separateCategory("examples");
System.out.println(justExamples.getFileLocation()); // Prints "example-examples.json"
System.out.println(justExamples.getCategories());   // Prints "[]", empty category only
```