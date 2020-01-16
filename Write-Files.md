## writeFile
Writes the config as JSON to the specified (in an argument or previously) file, with optional pretty-printing.

`writeFile(boolean pretty)`  
Writes to the previously specified file. If `pretty` is true, it is pretty-printed.  
Throws an `IOException` if one occurs while writing.  
   
`writeFile(String fileLocation, boolean pretty)`  
Writes to the file specified in `fileLocation`. If `pretty` is true, it is pretty-printed.  
Throws an `IOException` if one occurs while writing.