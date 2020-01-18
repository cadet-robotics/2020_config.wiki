## Config File Format
While the config files are JSON text files, they must follow a specific structure in order to be read.  
The structure is:
 * An enclosing outer object, with `categories` as values
 * `categories` are arrays of `entry` objects
 * `entries` are objects containing string values of their `name`, `description`, and `value`.

For Example:
```json
{
    "examples": [
        {
            "name":"example 1",
            "description":"An example entry in the examples category",
            "value":"42"
        },
        {
            "name":"example 2",
            "description":"Another example, what to even put here",
            "value":"999"
        }
    ],
    "": [
        {
            "name":"empty",
            "description":"An entry without a category",
            "value":"0"
        }
    ]
}
```