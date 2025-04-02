# ConfigLib

ConfigLib is a flexible, annotation-based configuration system that makes writing, loading, and saving plugin configs intuitive while offering advanced customization and extensibility.

This is a core part of SYSEngine and includes support for:
- Declarative config classes via annotations
- Deep integration with YAML
- Custom mappers
- Field/section comments
- Collections and nested sections

---

## 📦 Basic Setup

### Create a `ConfigManager` instance
```java
private ConfigManager configManager = ConfigLib.createConfigManager();
```

### Optional: Customize options
```java
private ConfigManager configManager = ConfigLib.createConfigManager()
    .setConfigOptions(new ConfigOptions()
        .setSectionSpacing(1)
        .setFieldSpacing(0));
```

### Create a Config Class
```java
public class ExampleConfig implements Configuration {

    @Section("section.example")
    @Field public Material blockMaterial = Material.BAMBOO;
    @Field public int amount = 5;

    @FieldInlineComment("In format DD/MM/YYYY")
    @Field public String date = "22/11/2024";
}
```

### YAML Output
```yaml
section:
  example:
    block-material: BAMBOO
    amount: 5
    date: 22/11/2024 # In format DD/MM/YYYY
```

### Register & Load the Config
```java
private ExampleConfig exampleConfig;

@Override
public void onEnable() {
    exampleConfig = new ExampleConfig();
    configManager.registerConfig(exampleConfig, new File(getDataFolder(), "example-config.yml"));
}
```

### Save & Reload
```java
public void reloadConfigs() {
    configManager.reload(exampleConfig);
}

public void saveConfigs() {
    configManager.save(exampleConfig);
}
```

---

## 🧩 Supported Annotations

- `@Field(path)`
- `@Section(path)`
- `@FieldComment(...)`
- `@SectionComment(...)`
- `@FieldInlineComment(...)`
- `@SectionInlineComment(...)`
- `@Mapper(mapperClass)`

Annotations provide YAML structure and inline documentation directly from your class. Leaving parameters empty will auto-generate names from the field/section names.

---

## 🛠️ Built-in Type Mappers

- Primitives: `int`, `double`, `boolean`, `String`, etc.
- Enums
- Java collections: `List`, `Set`, `Map<String, ?>`

Explore mappers in [[this directory](https://github.com/SplitYoSis/SYSEngine/tree/master/src/main/java/dev/splityosis/sysengine/configlib/mappers)](https://github.com/SplitYoSis/SYSEngine/tree/master/src/main/java/dev/splityosis/sysengine/configlib/mappers).

---

## 🧪 Custom Mappers

You can define and register your own mappers. Example:

```java
public class VectorMapper implements AbstractMapper<Vector> {
    @Override
    public Vector getFromConfig(ConfigManager manager, ConfigurationSection section, String path) {
        String vecString = section.getString(path);
        if (vecString == null || vecString.isEmpty()) return null;

        String[] parts = vecString.split(" ");
        if (parts.length != 3) return null;

        double x = Double.parseDouble(parts[0]);
        double y = Double.parseDouble(parts[1]);
        double z = Double.parseDouble(parts[2]);

        return new Vector(x, y, z);
    }

    @Override
    public void setInConfig(ConfigManager manager, Vector instance, ConfigurationSection section, String path) {
        if (instance == null) {
            section.set(path, "");
            return;
        }

        String vecString = String.format("%f %f %f", instance.getX(), instance.getY(), instance.getZ());
        section.set(path, vecString);
    }
}
```

### Register it:
```java
ConfigLib.getMapperRegistry().registerMapper(new VectorMapper());
```

---

## ➕ Extended Features

- [Actions](ConfigLib - Actions)
- [Functions](ConfigLib - Functions)
- [Scheduling](ConfigLib - Scheduling)

These are sub-libraries built into ConfigLib to allow logic and behavior to be written directly inside config files.

---

Return to [[Home](https://chatgpt.com/c/Home)](Home)