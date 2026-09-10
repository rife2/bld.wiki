`bld` is designed with the following principles in mind:

* tasks don't happen without you telling them to happen
* no auto-magical behavior, task behavior is explicit and API-defined
* managing libs yourself is fine, automating that is fine too, or mix and match
* build logic is written in Java, with all the advantages of Java
* standard collection of Java-centric tasks for common operations
* bld is distributed as a single jar, if you have the jar, you have the build system

## Designed for modern Java

`bld` requires Java 17 or later and supports the latest JDK releases. Your
build logic stays concise and readable, and any Java IDE understands it. You
get auto-completion and javadoc documentation, and you can split your build
logic into multiple files and classes when you outgrow a single file.

Here is a complete `bld` file for a RIFE2 web application, nothing else is
needed to be able to run it, test it and deploy it:

```java
public class MyAppBuild extends WebProject {
    public MyAppBuild() {
        pkg = "com.example";
        name = "my-app";
        mainClass = "com.example.MyAppSite";
        uberJarMainClass = "com.example.MyAppSiteUber";
        version = version(0,1,0);

        downloadSources = true;
        repositories = List.of(MAVEN_CENTRAL, RIFE2_RELEASES);
        scope(compile)
            .include(dependency("com.uwyn.rife2", "rife2", version(1,10,0)));
        scope(test)
            .include(dependency("org.jsoup", "jsoup", version(1,23,2)))
            .include(dependency("org.junit.jupiter", "junit-jupiter", version(6,1,3)))
            .include(dependency("org.junit.platform", "junit-platform-console-standalone", version(6,1,3)));
        scope(standalone)
            .include(dependency("org.eclipse.jetty.ee10", "jetty-ee10", version(12,1,12)))
            .include(dependency("org.eclipse.jetty.ee10", "jetty-ee10-servlet", version(12,1,12)))
            .include(dependency("org.slf4j", "slf4j-simple", version(2,0,18)));

        precompileOperation()
            .templateTypes(HTML);
    }

    public static void main(String[] args) {
        new MyAppBuild().start(args);
    }
}
```

> **NOTE:** `bld` supports different ways to describe dependencies,
> `dependency("com.uwyn.rife2", "rife2", version(1,10,0))` can for instance also
> be written as `dependency("com.uwyn.rife2:rife2:1.10.0")`. Which format you use,
> is a matter of personal taste.

## Where does `bld` fit?

Maven and Gradle describe a build for the tool to execute. `bld` is ordinary
Java that runs directly.

|                              | Maven             | Gradle               | `bld`                                             |
|------------------------------|-------------------|----------------------|---------------------------------------------------|
| Language                     | XML               | Groovy / Kotlin      | Java                                              |
| IDE completion & refactoring | limited           | with a plugin        | full, it's Java                                   |
| Debugging                    | attach to the JVM | attach to the daemon | the whole Java debugger: breakpoints, watches, .. |
| Extensions                   | plugins           | plugins / DSL        | any Java jar, or a `bld` extension                |

Writing your build logic in the same language as your application (Java)
reduces the cognitive load, and taking actions immediately without having to
mentally construct a described plan makes it easier to reason about your
build.

`bld` lets your build logic get out of the way so that you can focus on writing
applications.

Let's take a look at how to install `bld`.

---

*Next learn more about [Quickstart Tutorial](Quickstart)*