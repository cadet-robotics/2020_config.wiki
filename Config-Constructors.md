## Constructors
`Config(String fileLocation)`  
Creates an empty instance of the Config with a file location specified. Call `readFile()` to read the specified file into the instance
  
`Config()`  
Creates an empty instance without a specified file. To load a file, either call `setFileLocation(String fl)` before `readFile()` or use `readFile(String fileLocation)`.