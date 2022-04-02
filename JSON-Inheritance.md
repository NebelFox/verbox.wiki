### Base keyword
In both Box and Style objects the `base` property
could be specified, which takes a `string`
with the name of _**a Box**_ or a _**Style**_ to derive respectively.

The derived object is basically the copy of the base object,
extended with properties, defined in derived object.
> **Note**. It's _**not necessary**_ for the base object
> to be defined in _**the same file**_ or only _**above**_ the derived one.
> _**The**_ _**requirements**_ are that _**both base and derived**_ objects
> must be loaded by _**the same**_ box/style _**deserializer**_ 
> before retrieving _**any**_ of them and there is _**no circular inheritance**_.  

> **Note**. Similar with _**style for box**_ - style may be defined in _**another file**_,
> but the _**box-serializer**_, that deserializes the box,
> must use the _**style-serializer**_, 
> that deserialized the specified style.

### Style inheritance example
```json
{
    "styles": {
        "base-style": {
            "dialogue": {
                "greeting": "Hi there!",
                "farewell": "See ya!"
            }
        },
        "derived-style": {
            "base": "base-style",
            "dialogue.farewell": "Bye..."
        }
    }
}
```
In this case, the `"derived-style"` is equal to the next one:
```json
{
    "style": {
        "dialogue": {
            "greeting": "Hi there!",
            "farewell": "Bye..."
        }
    }
}
```
---
### Insert-commands property of Box
_**Alternatively**_ to the `command` property,
an `insert-commands`  property
may be specified. It takes _**an array**_ of `command insert blocks`.
Each `command insert block` contains a `commands` property,
which is absolutely identical to the [same box property](JSON-Box#commands-property);
and one of three position specifiers: 
- `at` - takes either `"top"` or `"bottom"` as a value, and inserts the commands at the beginning or at the end respectively.
- `above` - takes the name of the executable to place the commands above.
- `below` - takes the name of the executable to place the commands below.  
Example:
```json
{
    "insert-commands": [
        {
            "at": "top",
            "commands": ["foo"]
        },
        {
            "above": "foo",
            "commands": ["bar"]
        },
        {
            "below": "bar",
            "commands": ["baz"]
        }
    ]
}
```
The order would be:
- bar
- baz
- foo

> **Note**. Inserts into _**nested**_ namespaces currently are _**not supported**_.
---
### Box inheritance example
(`"derived-style"` from [Inheritance](JSON-Inheritance#style-inheritance-example))
```json
{
    "boxes": {
        "common": {
            "style": "derived-style",
            "commands": [
                "main",
                "exit"
            ]
        },
        "derived": {
            "style": {
                "base": "derived-style",
                "dialogue.greeting": "Welcome!"
            },
            "insert-commands": [
                {
                    "above": "exit",
                    "commands": ["help"]
                }
            ]
        }
    }
}
```
