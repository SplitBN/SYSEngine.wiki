<html>
<body>
<!--StartFragment--><html><head></head><body><p><img src="https://img.shields.io/badge/version-1.3.4-blue.svg" alt="Version"></p>
<p><strong>SYSEngine</strong> is a powerful, flexible engine designed to help developers build Minecraft plugins that work across versions <strong>1.8 to 1.21</strong>.</p>
<p>It simplifies complex plugin development with tools for:</p>
<ul>
<li>
<p>📁 Configuration via <code inline="">ConfigLib</code></p>
</li>
<li>
<p>💬 Commands via <code inline="">CommandLib</code></p>
</li>
<li>
<p>⏱️ Scheduling and mathematical <code inline="">Functions</code></p>
</li>
<li>
<p>🎯 Runtime behaviors via <code inline="">Actions</code></p>
</li>
<li>
<p>🛠️ Utility classes</p>
</li>
</ul>
<hr>
<h2>🚀 Features At a Glance</h2>

Feature | Description
-- | --
ConfigLib | Annotation-based config system with YAML mapping and mappers
Actions | Define behaviors in configs like messaging, teleporting, sounds
Functions | Conditional math expressions (e.g., XP curves)
Scheduling | Scheduled config-driven tasks (daily, weekly, etc.)
CommandLib | Dynamic commands and argument parsing
Utility Classes | ColorUtil, TimeUtil, VersionUtil, and more


<hr>
<h2>🧰 External Libraries</h2>
<p>SYSEngine comes bundled with:</p>
<ul>
<li>
<p><strong>XSeries</strong>: For cross-version materials/sounds (see: <a href="https://github.com/CryptoMorin/XSeries">XSeries</a>)</p>
</li>
<li>
<p><strong>NBT API</strong>: For easy, fluent NBT operations (see: <a href="https://github.com/tr7zw/Item-NBT-API">Item-NBT-API</a>)</p>
</li>
</ul>
<hr>
<h2>Installation</h2>
<p>To use the engine, include the following dependencies based on your build system.</p>
<h3>Maven Dependency</h3>
<p>Add the following repository and dependency to your <code inline="">pom.xml</code> file:</p>
<h4>Repository</h4>
<pre><code class="language-xml">&lt;repository&gt;
    &lt;id&gt;octane&lt;/id&gt;
    &lt;url&gt;https://repo.octanepvp.com/repository/maven-releases/&lt;/url&gt;
&lt;/repository&gt;
</code></pre>
<h4>Dependency</h4>
<pre><code class="language-xml">&lt;dependency&gt;
    &lt;groupId&gt;dev.splityosis&lt;/groupId&gt;
    &lt;artifactId&gt;sysengine&lt;/artifactId&gt;
    &lt;version&gt;{VERSION}&lt;/version&gt;
    &lt;scope&gt;provided&lt;/scope&gt;
&lt;/dependency&gt;
</code></pre>
<h3>Gradle Dependency</h3>
<p>If you're using Gradle, add this to your <code inline="">build.gradle</code> file:</p>
<h4>Repository</h4>
<pre><code class="language-gradle">repositories {
    maven {
        url 'https://repo.octanepvp.com/repository/maven-releases/'
    }
}
</code></pre>
<h4>Dependency</h4>
<pre><code class="language-gradle">dependencies {
    implementation 'dev.splityosis:sysengine:{VERSION}'
}
</code></pre>
<hr>
<h2>Shading</h2>
<p>While shading the library into your plugin’s JAR file is possible, it is not recommended in most cases. This is because some cross-plugin features that rely on dynamically loaded classes or plugin-to-plugin interactions might not work as expected when shaded (e.g., <code inline="">ConfigMappers</code>, <code inline="">CommandArguments</code>, etc.). If you do decide to shade it in, you must call <code inline="">SYSEngine#initialize(plugin)</code> to initialize the libraries. Additionally, ensure you relocate the package <code inline="">dev.splityosis.sysengine</code> to avoid class conflicts.</p></body></html><!--EndFragment-->
</body>
</html>![Version](https://img.shields.io/badge/version-1.3.4-blue.svg)

**SYSEngine** is a powerful, flexible engine designed to help developers build Minecraft plugins that work across versions **1.8 to 1.21**.

It simplifies complex plugin development with tools for:
- 📁 Configuration via `ConfigLib`
- 💬 Commands via `CommandLib`
- ⏱️ Scheduling and mathematical `Functions`
- 🎯 Runtime behaviors via `Actions`
- 🛠️ Utility classes

---

## 🚀 Features At a Glance

| Feature       | Description |
|---------------|-------------|
| [[ConfigLib](https://chatgpt.com/c/ConfigLib)](ConfigLib) | Annotation-based config system with YAML mapping and mappers |
| [[Actions](https://chatgpt.com/c/ConfigLib-Actions)](ConfigLib-Actions) | Define behaviors in configs like messaging, teleporting, sounds |
| [[Functions](https://chatgpt.com/c/ConfigLib-Functions)](ConfigLib-Functions) | Conditional math expressions (e.g., XP curves) |
| [[Scheduling](https://chatgpt.com/c/ConfigLib-Scheduling)](ConfigLib-Scheduling) | Scheduled config-driven tasks (daily, weekly, etc.) |
| [[CommandLib](https://chatgpt.com/c/CommandLib)](CommandLib) | Dynamic commands and argument parsing |
| [[Utility Classes](https://chatgpt.com/c/Utility-Classes)](Utility-Classes) | ColorUtil, TimeUtil, VersionUtil, and more |

---

## 🧰 External Libraries

SYSEngine comes bundled with:
- **XSeries**: For cross-version materials/sounds (see: [[XSeries](https://github.com/CryptoMorin/XSeries)](https://github.com/CryptoMorin/XSeries))
- **NBT API**: For easy, fluent NBT operations (see: [[Item-NBT-API](https://github.com/tr7zw/Item-NBT-API)](https://github.com/tr7zw/Item-NBT-API))

---

## Installation

To use the engine, include the following dependencies based on your build system.

### Maven Dependency
Add the following repository and dependency to your `pom.xml` file:

#### Repository
```xml
<repository>
    <id>octane</id>
    <url>https://repo.octanepvp.com/repository/maven-releases/</url>
</repository>
```

#### Dependency
```xml
<dependency>
    <groupId>dev.splityosis</groupId>
    <artifactId>sysengine</artifactId>
    <version>{VERSION}</version>
    <scope>provided</scope>
</dependency>
```

### Gradle Dependency
If you're using Gradle, add this to your `build.gradle` file:

#### Repository
```gradle
repositories {
    maven {
        url 'https://repo.octanepvp.com/repository/maven-releases/'
    }
}
```

#### Dependency
```gradle
dependencies {
    implementation 'dev.splityosis:sysengine:{VERSION}'
}
```

---

## Shading
While shading the library into your plugin’s JAR file is possible, it is not recommended in most cases. This is because some cross-plugin features that rely on dynamically loaded classes or plugin-to-plugin interactions might not work as expected when shaded (e.g., `ConfigMappers`, `CommandArguments`, etc.). If you do decide to shade it in, you must call `SYSEngine#initialize(plugin)` to initialize the libraries. Additionally, ensure you relocate the package `dev.splityosis.sysengine` to avoid class conflicts.