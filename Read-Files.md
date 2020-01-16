## readFile
These methods will read the file specified previously or in an argument. Returns the the instance for convenient construction and loading.

`readFile()`  
Reads the previously specified file (in the constructor or with `setFileLocation`), loading config information.  
Throws an `IOException` if the file isn't found or one occurs while loading

`readFile(String fileLocation)`  
Reads the specified file, loading config information. The file location as specified by the constructor or `setFileLocation` remains unchanged.  
Throws an `IOException` if the file isn't found or one occurs while loading

### Examples
```java
Config cfg1 = new Config("config_1.json").readFile();
cfg1.readFile("config_2.json");
```