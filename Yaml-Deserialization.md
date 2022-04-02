### Overview
Yaml deserialization is not built-in. However, you can easily implement it! All you need is to convert a **yaml** to **json**. Here is an instruction how to do it.

### Convert:
```c#
// deserializes yaml file to JsonElement
private static JsonElement YamlToJson(string filepath)
{
    // create a yaml deserializer
    var yamlDeserializer = new DeserializerBuilder().Build();
    // use it do read your yaml file into object
    object yamlObject = yamlDeserializer.Deserialize(new StreamReader(filepath));
    // create a yaml serializer
    Serializer yamlSerializer = new SerializerBuilder().JsonCompatible().Build();
    // serialize obtained object to json string
    string json = yamlSerializer.Serialize(yamlObject);
    // deserialize the json string to JsonElement
    return JsonSerializer.Deserialize<JsonElement>(json);
}
```

> `JsonElement` is accepted by verbox Deserializer

### Usage
```c#
var deserializer = new Deserializer();
// use converted yaml
deserializer.Deserialize(YamlToJson("verbox.yaml"));
BoxBuilder builder = deserializer.Boxes["box-name"];
/* ... */
```

> **Note.** You may encounter name conflict with yaml deserializer and verbox deserializer, as they both name the same. 
> Use **alias** to resolve it, e.g.
> ```c#
> using YamlDeserializer = YamlDotNet.Serialization.Deserializer;
> using Deserializer = Verbox.Deserialization.Deserializer;
> ```