### Style property
Sets the style for the box. Could be a string - name of a defined style
in `styles`.
```json
{
    "style": "derived-style"
}
```
Or it could be an "anonymous" style object, defined just in place.
It's a regular [Style](JSON-Style) object, so you can use all its features.
```json
{
    "style": {
        "base": "base-style",
        "dialogue": {
            "farewell": "Bye..."
        }
    }
}
```
### Commands property
Takes an array of [Executable](JSON-Executable).
The order is maintained.

### Example
"base-style" is from [Inheritance](JSON-Inheritance)
```json
{
    "style": {
        "base": "base-style",
        "dialogue.greeting": "Greetings!"
    },
    "commands": [
        "command-with-only-a-name",
        {
            "name": "parameterless-command"
        },
        {
            "name": "max",
            "brief": "prints the max integer",
            "params": ["values:int..."]
        },
        {
            "name": "namespace",
            "commands": [
                "nested-command",
                {
                    "name": "nested-namespace",
                    "commands": ["foo", "bar"]
                }
            ]
        }
    ]
}
```

Boxes support [inheritance](JSON-Inheritance)!