_Written by [Ethan McCue](https://github.com/bowbahdoe)_

## What is `bld`?

`bld` is a build tool for the Java ecosystem.

## Why use `bld`?

`bld` is a very simple build tool.

Unlike its contemporaries `Maven` and `Gradle`, which concern themselves
with abstract models of a project, lifecycles, declarative DSLs, and
avoiding repeated work, `bld` just runs Java code.

There are no `.xml` files, no Groovy/Kotlin DSLs to learn, and no [corporate trainings to attend](https://gradle.com/training/).
If you know Java, you already have the needed skill-set.

Once you try it, you'll get it.

## Installation

The easiest way to install `bld` is to use [`SDKMAN!`](https://sdkman.io/).

```console
sdk install bld
```

Other installation methods including `brew`, `jbang` are
[documented in the bld repo](Installation).

If you have an aversion to package management tools, you can also download
the jar [directly from the releases page](https://github.com/rife2/bld/releases/latest)

## Make a Project

If you installed `bld` with your package manager, then you should run

```console
bld create
```

After which you will be prompted for the kind of project you want to create.

```
Please enter a number for the project type:
  1: base   (Java baseline project)
  2: app    (Java application project)
  3: lib    (Java library project)
  4: rife2  (RIFE2 web application)
```

For the purposes of following along, select an `app` project.

If you downloaded `bld` as a jar from the releases page, then you should instead run

```console
java -jar bld-3.0.1.jar create
```

> **NOTE:** By the time you read this it is likely that the latest version is not `3.0.1`,
> so just substitute whatever the current name of the jar is.

After this you will be prompted to enter a package name.

```console
bld create
```

```
Please enter a number for the project type:
  1: base   (Java baseline project)
  2: app    (Java application project)
  3: lib    (Java library project)
  4: rife2  (RIFE2 web application)
2
Please enter a package name (for instance: com.example):
```

If you aren't familiar with the Java ecosystem, generally projects put their code in a package hierarchy.
This serves an important social purpose, but if you don't know what to put you can just use `com.example`
or `io.github.YOUR_GITHUB_USERNAME`.

Once you've entered that, you will be asked for a project name.

```
Please enter a number for the project type:
  1: base   (Java baseline project)
  2: app    (Java application project)
  3: lib    (Java library project)
  4: rife2  (RIFE2 web application)
2
Please enter a package name (for instance: com.example):
com.example
Please enter a project name (for instance: my-app):
```

Choose whatever you want for this. If you are just following along, use `my-app`.

Finally, `bld` will allow you to customize what the base name is for the blueprint classes it will
generate for you during the creation process.

```
Please enter a number for the project type:
  1: base   (Java baseline project)
  2: app    (Java application project)
  3: lib    (Java library project)
  4: rife2  (RIFE2 web application)
2
Please enter a package name (for instance: com.example):
com.example
Please enter a project name (for instance: my-app):
my-app
Please enter the base name for generated project classes (default: MyApp):
```

You can just press enter or return here if the default one suits you.

## Working with a `bld` Project

Once you've run the commands above, a folder should be generated which is structured like the following.

```
.
├── bld
├── bld.bat
├── lib
│   ├── bld
│   │   ├── bld-wrapper.jar
│   │   └── bld-wrapper.properties
│   ├── compile
│   │   └── modules
│   ├── provided
│   │   └── modules
│   ├── runtime
│   │   └── modules
│   └── test
│       ├── apiguardian-api-1.1.2-sources.jar
│       ├── apiguardian-api-1.1.2.jar
│       ├── jspecify-1.0.0-sources.jar
│       ├── jspecify-1.0.0.jar
│       ├── junit-jupiter-6.1.3-sources.jar
│       ├── junit-jupiter-6.1.3.jar
│       ├── junit-jupiter-api-6.1.3-sources.jar
│       ├── junit-jupiter-api-6.1.3.jar
│       ├── junit-jupiter-engine-6.1.3-sources.jar
│       ├── junit-jupiter-engine-6.1.3.jar
│       ├── junit-jupiter-params-6.1.3-sources.jar
│       ├── junit-jupiter-params-6.1.3.jar
│       ├── junit-platform-commons-6.1.3-sources.jar
│       ├── junit-platform-commons-6.1.3.jar
│       ├── junit-platform-console-standalone-6.1.3-sources.jar
│       ├── junit-platform-console-standalone-6.1.3.jar
│       ├── junit-platform-engine-6.1.3-sources.jar
│       ├── junit-platform-engine-6.1.3.jar
│       ├── modules
│       ├── opentest4j-1.3.0-sources.jar
│       └── opentest4j-1.3.0.jar
└── src
    ├── bld
    │   ├── java
    │   │   └── com
    │   │       └── example
    │   │           └── MyAppBuild.java
    │   └── resources
    ├── main
    │   ├── java
    │   │   └── com
    │   │       └── example
    │   │           └── MyApp.java
    │   └── resources
    │       └── templates
    └── test
        ├── java
        │   └── com
        │       └── example
        │           └── MyAppTest.java
        └── resources
```

> **NOTE:** Just like the version number of `bld` will evolve, so will the version
> numbers of the test dependency jars in the listing above.


In this case `src/main/java/com/example/MyApp.java` should contain something like the following.

```java
package com.example;

public class MyApp {
    public String getMessage() {
        return "Hello World!";
    }

    public static void main(String[] args) {
        System.out.println(new MyApp().getMessage());
    }
}
```

And `src/bld/java/com/example/MyAppBuild.java` should look like this.

```java
package com.example;

import rife.bld.Project;

import java.util.List;

import static rife.bld.dependencies.Repository.*;
import static rife.bld.dependencies.Scope.*;

public class MyAppBuild extends Project {
    public MyAppBuild() {
        pkg = "com.example";
        name = "my-app";
        mainClass = "com.example.MyApp";
        version = version(0,1,0);

        downloadSources = true;
        repositories = List.of(MAVEN_CENTRAL, RIFE2_RELEASES);
        scope(test)
            .include(dependency("org.junit.jupiter", "junit-jupiter", version(6,1,3)))
            .include(dependency("org.junit.platform", "junit-platform-console-standalone", version(6,1,3)));
    }

    public static void main(String[] args) {
        new MyAppBuild().start(args);
    }
}
```

> **NOTE:** `bld` supports different ways to describe dependencies, dependency("org.junit.jupiter", "junit-jupiter", version(6,1,3)) can for instance also be written as dependency("org.junit.jupiter:junit-jupiter:6.1.3"). Which format you use, is a matter of personal taste.

You can now open the project in your editor of choice. Out of the box, the needed configuration
for `IntelliJ` and `VSCode` will be present.

From this point on, you should use the generated `bld` and `bld.bat` (for Windows folks) files
instead any `bld` command that you globally installed.

Running `./bld` or `bld.bat` that will show you that are available to you.

```
Welcome to bld 3.0.1.
Java version 25.0.3 (Oracle Corporation).

The bld CLI provides its features through a series of commands that
perform specific tasks. The help command provides more information about
the other commands.

Usage: help [command] [--json]

The following commands are supported:

  clean            Cleans the build files
  compile          Compiles the project
  dependency-tree  Outputs the dependency tree of the project
  download         Downloads all dependencies of the project
  help             Provides help about any of the other commands
  instrument       Instruments compiled classes ahead of time, as an alternative to the java agent
  jar              Creates a jar archive for the project
  jar-javadoc      Creates a javadoc jar archive for the project
  jar-sources      Creates a sources jar archive for the project
  javadoc          Generates javadoc for the project
  mcp              Starts an MCP server that exposes the build commands
  precompile       Pre-compiles RIFE2 templates to class files
  publish          Publishes the artifacts of your project
  publish-local    Publishes to the local maven repository
  purge            Purges all unused artifacts from the project
  run              Runs the project (take option)
  test             Tests the project with JUnit (takes options)
  uberjar          Creates an UberJar archive for the project
  updates          Checks for updates of the project dependencies
  version          Outputs the version of the build system

The following help arguments are supported:

  --json            Outputs help in JSON format

The following bld arguments are supported:

  --auto-download-purge  Downloads and purges dependencies automatically
  --offline              Works without Internet (only as first argument)
  --use-stderr           Sends the build output to standard error
  -?, -h, --help         Shows the help
  -D<name>=<value>       Sets a JVM system property
  -s, --stacktrace       Prints out the stacktrace for exceptions
  -v, --verbose          Prints out detailed information about the operations
```

The most immediately useful commands will be `./bld compile` and `./bld run`.
You need to run `./bld compile` before `./bld run`.

```console
./bld compile
```

```
Compilation finished successfully.
```

```console
./bld run
```

```
Hello World!
```

Of course, commands can also be combined.

```console
./bld compile run
```

## Adding a Dependency

To add a dependency to your project, you need to edit your build file. If you have been following along, that will be
`src/bld/java/com/example/MyAppBuild.java`.

The line you need to add will look like

```java
scope(compile)
    .include(dependency("com.fasterxml.jackson.core", "jackson-databind", version(2,18,2)));
```

If you don't have a familiarity with the terminology of maven scopes, you can safely use `scope(compile)` for most things without issue.

```java
package com.example;

import rife.bld.Project;

import java.util.List;

import static rife.bld.dependencies.Repository.*;
import static rife.bld.dependencies.Scope.*;

public class MyAppBuild extends Project {
    public MyAppBuild() {
        pkg = "com.example";
        name = "my-app";
        mainClass = "com.example.MyApp";
        version = version(0,1,0);

        downloadSources = true;
        repositories = List.of(MAVEN_CENTRAL, RIFE2_RELEASES);
        scope(compile)
            .include(dependency("com.fasterxml.jackson.core", "jackson-databind", version(2,18,2)));
        scope(test)
            .include(dependency("org.junit.jupiter", "junit-jupiter", version(6,1,3)))
            .include(dependency("org.junit.platform", "junit-platform-console-standalone", version(6,1,3)));
    }

    public static void main(String[] args) {
        new MyAppBuild().start(args);
    }
}
```

Then you need to run `./bld download` to get any new dependencies. This is similar to the JavaScript
world where you need to run `npm install`.

After this, you can start to use any classes brought in by those dependencies in your project.

> **TIP:** `bld` searches for an existing command when there's no exact match,
> meaning that `./bld download` could be `./bld dl`. As long as there's no ambiguity
> about which command to use, it will be executed.

## Writing a Test

An example test should have been generated under `src/test/`

```java
package com.example;

import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.*;

public class MyAppTest {
    @Test
    void verifyHello() {
        assertEquals("Hello World!", new MyApp().getMessage());
    }
}
```

[`JUnit`](https://junit.org/junit5/) is included by default, and you can run any tests
you write with `./bld test`.

```console
./bld test
```

```
Test plan execution started. Number of static tests: 1
╷
├─ JUnit Jupiter
│  ├─ MyAppTest
│  │  ├─ verifyHello()
│  │  │       tags: []
│  │  │   uniqueId: [engine:junit-jupiter]/[class:com.example.MyAppTest]/[method:verifyHello()]
│  │  │     parent: [engine:junit-jupiter]/[class:com.example.MyAppTest]
│  │  │     source: MethodSource [className = 'com.example.MyAppTest', methodName = 'verifyHello', methodParameterTypes = '']
│  │  │   duration: 8 ms
│  │  │     status: ✔ SUCCESSFUL
│  └─ MyAppTest finished after 16 ms.
└─ JUnit Jupiter finished after 23 ms.
Test plan execution finished. Number of all tests: 1

Test run finished after 41 ms
[         2 containers found      ]
[         0 containers skipped    ]
[         2 containers started    ]
[         0 containers aborted    ]
[         2 containers successful ]
[         0 containers failed     ]
[         1 tests found           ]
[         0 tests skipped         ]
[         1 tests started         ]
[         0 tests aborted         ]
[         1 tests successful      ]
[         0 tests failed          ]
```

## Writing Custom Commands

If you have any custom logic you want to run, you need to add a method to the build class and annotate it with `@BuildCommand`.

```java
package com.example;

import rife.bld.BuildCommand;
import rife.bld.Project;

import java.util.List;

import static rife.bld.dependencies.Repository.*;
import static rife.bld.dependencies.Scope.*;

public class MyAppBuild extends Project {
    public MyAppBuild() {
        pkg = "com.example";
        name = "my-app";
        mainClass = "com.example.MyApp";
        version = version(0,1,0);

        downloadSources = true;
        repositories = List.of(MAVEN_CENTRAL, RIFE2_RELEASES);
        scope(compile)
            .include(dependency("com.fasterxml.jackson.core", "jackson-databind", version(2,18,2)));
        scope(test)
            .include(dependency("org.junit.jupiter", "junit-jupiter", version(6,1,3)))
            .include(dependency("org.junit.platform", "junit-platform-console-standalone", version(6,1,3)));
    }

    public static void main(String[] args) {
        new MyAppBuild().start(args);
    }

    @BuildCommand(summary = "Says Hello")
    public void hello() {
        System.out.println("Hello");
    }
}
```

Your new command should show up when you run `./bld`.

```console
./bld
```

```                                      
Welcome to bld 3.0.1.
Java version 25.0.3 (Oracle Corporation).

The bld CLI provides its features through a series of commands that
perform specific tasks. The help command provides more information about
the other commands.

Usage: help [command] [--json]

The following commands are supported:

  ...
  hello            Says Hello
  ...
```

And you can run it with `./bld methodName`

```console
./bld hello
```

```
Hello
```

## Spring Boot Integration

Chances are you are a [Spring](https://spring.io) developer.

While you don't need to do anything special to use Spring with `bld`, there
is an [extension](https://github.com/rife2/bld-spring-boot) that will help you make Spring Boot `JAR`s and `WAR`s.

To use it, edit the `lib/bld/bld-wrapper.properties` file and add this line.

```properties
bld.extensions=com.uwyn.rife2:bld-spring-boot:1.0.3
```

Then add a task to your project like that uses the classes the extension gives you.

> **NOTE:** the code below also changes your `Project` to a `WebProject` and adds a dependency
> for standalone execution of the Spring Boot Loader.

```java
package com.example;

import rife.bld.extension.BootJarOperation;
import rife.bld.WebProject;

// ...

public class MyAppBuild extends WebProject {
    public MyAppBuild() {
        // ...
        scope(standalone)
            .include(dependency("org.springframework.boot:spring-boot-loader:3.4.1"));
    }
    
    // ...

    @BuildCommand(summary = "Creates an executable JAR for the project")
    public void bootjar() throws Exception {
        new BootJarOperation()
            .fromProject(this)
            .execute();
    }
}
```

And you can use it like so.

```console
./bld compile bootjar
```

The [repository for the extension](https://github.com/rife2/bld-spring-boot)
has further code samples as well as links to example projects.

## Conclusion

Maven has been around since 2004, Gradle since 2008.

Take some time out of your day to try `bld`. It's new, it's different,
and you might like it, a lot.

---

*Next learn more about [Full Manual: Installation](Installation)*