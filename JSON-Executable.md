### Common properties

- `name`: _mandatory_ **string**. Executable identifier, unique within the containing namespace.
- `brief`: _optional_ **string**. Short info about the executable. Is displayed next to the name in the help message of the containing namespace.
- `description`: _optional_ **string**(single-line) or **string[]**(multiline). Is displayed in the executable help message.

Example:
```json
{
    "commands": [
        {
            "name": "foo",
            "brief": "does nothing",
            "description": "single-line description"
        },
        {
            "name": "bar",
            "description": [
                "first line of a multiline description",
                "second line of a multiline description"
            ]
        }
    ]
}
```

Any executable is either a Command or a Namespace.

### Namespace:
`commands` property - the same as in the box. Allows nesting.  
Example:
```json
{
    "commands": [
        {
            "name": "command"
        },
        {
            "name": "namespace",
            "commands": [
                {
                    "name": "nested-command"
                },
                {
                    "name": "nested-namespace",
                    "commands": [
                        {
                            "name": "even-more-nested-command"
                        }
                    ]
                }
            ]
        }
    ]
}
```
### Command:
`parameters` or `params` property - a **string**(single parameter) or **string[]**(multiple parameters) each [defining a parameter](Parameters).  
Example:
```json
{
    "commands": [
        {
            "name": "foo",
            "parameters": "[bar:int...]"
        },
        {
            "name": "baz",
            "params": [
                "mandatory",
                "[optional:int]",
                "collective:float..."
            ]
        }
    ]
}
```

> **Note**. If _**neither**_ `commands` _**nor**_ `parameters/params` property
> specified, the executable is _**interpreted as a Command**_.
> If **both** specified - the executable is  _**interpreted as a Namespace**_,
> and the `parameters/params` property is ignored.

> **Note**. A single _**string**_ may be used _**instead**_ of an _**executable object**_.
> It is _**interpreted as a Command**_ with _**just a name**_, set to the value
> of _**this string**_. Examples of usage could be found [here](JSON-Inheritance#box-inheritance-example)
