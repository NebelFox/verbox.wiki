C# & Json
---
***verbox.json***
```json
{
    "boxes": {
        "main": {
            "commands": [
                {
                    "name": "exit",
                    "brief": "terminates the application"
                }
            ]
        }
    }
}
```

***Program.cs***
```c#
var serializer = new Serializer();
serializer.Deserialize("verbox.json");
BoxBuilder builder = serializer.Boxes["main"];
builder.SetActionsByPaths(new Dictionary<string, Action<Context>>
{
    ["exit"] = context => context.Box.Terminate()
});
builder.Build()
       .StartDialogue();
```

Only C#
---
```c#
new BoxBuilder()
   .Command(new Command("exit", "terminates the application")
           .Action(context => context.Box.Terminate()))
   .Build()
   .StartDialogue();
```
