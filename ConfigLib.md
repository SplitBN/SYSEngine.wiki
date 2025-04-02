**ConfigLib** is a flexible and powerful engine component designed to simplify configuration management using annotations. It allows you to write YAML configuration files through annotated classes while giving full control over behavior and structure.

The library offers deep functionalities such as `ConfigMappers` and annotations such as:
- `@Field(path)` - Declares a field in the config, and if the parameter is left empty it will generate a path from the field name.
- `@Section(path)` - Declares a section in the config and if the parameter is left empty it will go back to the root section.
- `@FieldComment(comments...)` - Sets comments above the field.
- `@SectionComment(comments...)` - Sets comments above the section.
- `@FieldInlineComment(comments...)` - Sets comments inline after the field.
- `@SectionInlineComment(comments...)` - Sets comments inline after the section.
- `@Mapper(mapper)` - Sets a custom mapper to be used when mapping the object to the config, if left empty or undeclared it will use the default one (if exists) or fall back to spigot's logic.

### Simple Usage Example
**Create a `ConfigManager` instance in your main plugin class.**
```java
private ConfigManager configManager = ConfigLib.createConfigManager();
```

***(Optional)* Set a custom `ConfigOptions` to match your likings.**
```java
private ConfigManager configManager = ConfigLib.createConfigManager()
    .setConfigOptions(new ConfigOptions()
            .setSectionSpacing(1)
            .setFieldSpacing(0));
```

**Make a class and implement `Configuration`, write your config using annotations:**
```java
public class ExampleConfig implements Configuration {

    @Section("section.example") // Everything under this will be inside the section until another @Section is declared

    @Field public Material blockMaterial = Material.BAMBOO; // Enums are automatically parsed
    @Field public int amount = 5;

    @FieldInlineComment("In format DD/MM/YYYY")
    @Field public String date = "22/11/2024";
}
```

```yaml
section:
  example:
    block-material: BAMBOO
    amount: 5
    date: 22/11/2024 # In format DD/MM/YYYY
```

**Initialize and register the config using the ConfigManager:**
```java
private ExampleConfig exampleConfig;

@Override
public void onEnable() {
    exampleConfig = new ExampleConfig();
    configManager.registerConfig(exampleConfig, new File(getDataFolder(), "example-config.yml"));
}
```

**Reload a registered config:**
```java
public void reloadConfigs() {
    configManager.reload(exampleConfig);
}
```

**Save a registered config:**
```java
public void saveConfigs() {
    configManager.save(exampleConfig);
}
```

### Types:
The library includes several pre-registered mappers that simplify working with common data types. These can be explored in detail [[here](https://github.com/SplitYoSis/SYSEngine/tree/master/src/main/java/dev/splityosis/sysengine/configlib/mappers)](https://github.com/SplitYoSis/SYSEngine/tree/master/src/main/java/dev/splityosis/sysengine/configlib/mappers). Additionally, collections like `List`, `Set`, and `Map` (with `String` keys) are automatically handled, ensuring seamless integration into your configuration files.

#### Example: Creating and Registering a Custom Mapper
You can define custom mappers for your specific needs. Here’s an example of a mapper for handling `Vector` objects:

```java
public class VectorMapper implements AbstractMapper<Vector> {

    @Override
    public Vector getFromConfig(ConfigManager manager, ConfigurationSection section, String path) {
        String vecString = section.getString(path);
        if (vecString == null || vecString.isEmpty()) {
            return null;
        }

        String[] parts = vecString.split(" ");
        if (parts.length != 3) {
            return null;
        }

        double x = Double.parseDouble(parts[0]);
        double y = Double.parseDouble(parts[1]);
        double z = Double.parseDouble(parts[2]);

        return new Vector(x, y, z);
    }

    @Override
    public void setInConfig(ConfigManager manager, Vector instance, ConfigurationSection section, String path) {
        if (instance == null) {
            section.set(path, ""); // Set to an empty string if vector is null
            return;
        }

        String vecString = String.format("%f %f %f", instance.getX(), instance.getY(), instance.getZ());
        section.set(path, vecString);
    }
}
```

To register this custom mapper with `ConfigLib`:
```java
ConfigLib.getMapperRegistry().registerMapper(new VectorMapper());
```

This allows `Vector` objects to be seamlessly serialized to and deserialized from your configuration files, enabling more versatile and dynamic plugin development.

### Related Pages
- [[ConfigLib-Actions](https://chatgpt.com/c/ConfigLib-Actions)](ConfigLib-Actions)
- [[ConfigLib-Functions](https://chatgpt.com/c/ConfigLib-Functions)](ConfigLib-Functions)
- [[ConfigLib-Scheduling](https://chatgpt.com/c/ConfigLib-Scheduling)](ConfigLib-Scheduling)

Return to [[Home](https://chatgpt.com/c/Home)](Home)