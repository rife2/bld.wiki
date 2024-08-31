`bld` provide direct access to various tools provided with the JDK, including:

## [jlink](https://docs.oracle.com/en/java/javase/22/docs/specs/man/jlink.html)

This tool can be used to assemble and optimize a set of modules and their dependencies into a custom runtime image.

For example, assembling a module with a launcher in `bld` might look something like:

```java
var options = new JlinkOptions()
        .modulePath(new File(buildDirectory(), "jmod"))
        .addModules("com.example.mylib")
        .launcher("foo", "com.example.mylib", "com.example.mylib.Foo")
        .output(new File(buildDirectory(), "jlink")
        .compress(ZipCompression.ZIP_9);

new JlinkOperation().jlinkOptions(options).execute();
```

Please check the [JlinkOperation documentation](https://rife2.github.io/bld/rife/bld/operations/JlinkOperation.html#method-summary) for all available configuration options.

## [jmod](https://docs.oracle.com/en/java/javase/22/docs/specs/man/jmod.html)

This tool can be used to create JMOD files and list the content of existing JMOD files.

For example, creating a JMOD file in `bld` might look something like:

```java
var options = new JmodOptions()
        .classpath(new File(buildDistDirectory(), "mylib-0.1.jar")
        .compress(ZipCompression.ZIP_9);

new JmodOperation()
        .operationMode(OperationMode.CREATE)
        .jmodFile(new File(buildDirectory(), "jmod/com.example.mylib.jmod"))
        .jmodOptions(options)
        .execute();
```

Please check the [JmodOperation documentation](https://rife2.github.io/bld/rife/bld/operations/JmodOperation.html#method-summary) for all available configuration options.

## [jpackage](https://docs.oracle.com/en/java/javase/22/docs/specs/man/jpackage.html)

This tool can be used to package self-contained Java applications.

For example, packaging an application in `bld`, might look something like:

```java
var jlinkOptions = new JlinkOptions()
        .compress(JlinkOptions.CompressionLevel.ZIP)
        .stripNativeCommands(true);

var options = new JpackageOptions()
        .input(buildDistDirectory())
        .name("MyApp")
        .mainJar("myapp-0.1.jar")
        .javaOptions("--enable-preview")
        .dest(new File(buildDirectory(), "packages")
        .verbose(true)
        .jlinkOptions(jlinkOptions);
            
new JpackageOperation().jpackageOptions(options).execute();
```

Please check the [JpackageOperation documentation](https://rife2.github.io/bld/rife/bld/operations/JpackageOperation.html#method-summary) for all available configuration options.

---

*Next learn more about [Examples](Examples)*
