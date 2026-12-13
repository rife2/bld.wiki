As mentioned in the [Configuring Files](Configuring-Files) section, unlike other
build tools, `bld` doesn't rely on automatic dependency resolution to create the classpaths
and modules paths for your Java project. Instead, the jar files inside your project's `lib`
directory will be used to create the classpath and module path for the various scopes:

```
...
├── lib              // library files creating classpaths for different scopes 
│   ├── bld          // libraries for bld
│   ├── compile      // libraries for compiling your project
│   │   └── modules  // java modules for compiling your project
│   ├── provided     // libraries for compiling, provided by a container
│   │   └── modules  // java modules for compiling, provided by a container
│   ├── runtime      // libraries for running your project
│   │   └── modules  // java modules for running your project
│   ├── standalone   // libraries for running your project standalone
│   │   └── modules  // java modules for running your project standalone
│   └── test         // libraries for testing your project
│       └── modules  // java modules for testing your project
...
```

> **NOTE:** the [Project Creation](Project-Creation) section contains more details about your project structure.

## Defining project dependencies

Putting files inside those `lib` directories can be done manually, without ever using any
automated dependency downloads. For many projects this can be inconvenient, especially
since Maven has inspired such a [rich ecosystem](https://central.sonatype.com) of readily
available artifact repositories.

`bld` supports the Maven dependency management style and syntax, directly integrating with
any Maven repository and resolving dependency trees in the same way, but with a Java API.

For instance:

```java
// ...
public class MyAppBuild extends WebProject {
    public MyAppBuild() {
        // ...
        repositories = List.of(MAVEN_CENTRAL, RIFE2_RELEASES);
        scope(compile)
            .include(dependency("com.uwyn.rife2", "rife2", version(1,10,1)));
        scope(test)
            .include(dependency("org.jsoup", "jsoup", version(1,23,2)))
            .include(dependency("org.junit.jupiter", "junit-jupiter", version(6,1,3)))
            .include(dependency("org.junit.platform", "junit-platform-console-standalone", version(6,1,3)));
        scope(standalone)
            .include(dependency("org.eclipse.jetty.ee10", "jetty-ee10", version(12,1,12)))
            .include(dependency("org.eclipse.jetty.ee10", "jetty-ee10-servlet", version(12,1,12)))
            .include(dependency("org.slf4j", "slf4j-simple", version(2,0,18)));
    }
    // public static void main ...
}
```

This sets up Maven Central, and RIFE2's own artifact repository as the repositories your
project will use to find dependencies. They will be queried in the order they are specified.

Then, for each scope, a series of dependencies are defined.

If you prefer, a shorter dependency syntax can also be used, which could be convenient
if you're copy-pasting dependencies from Maven central by using the Gradle (short) format.

```java
        // ...
        scope(compile)
            .include(dependency("com.uwyn.rife2:rife2:1.10.1"));
        scope(test)
            .include(dependency("org.jsoup:jsoup:1.23.2"))
            .include(dependency("org.junit.jupiter:junit-jupiter:6.1.3"))
            .include(dependency("org.junit.platform:junit-platform-console-standalone:6.1.3"));
        scope(standalone)
            .include(dependency("org.eclipse.jetty.ee10:jetty-ee10:12.1.12"))
            .include(dependency("org.eclipse.jetty.ee10:jetty-ee10-servlet:12.1.12"))
            .include(dependency("org.slf4j:slf4j-simple:2.0.18"));
        // ...
```

The downside of the shorter syntax is that it can be less convenient to use Java language
capabilities for your dependencies, like extracting common groups and versions:

```java
        // ...
        var jetty_group = "org.eclipse.jetty.ee10";
        var jetty_version = version(12,1,12);
        scope(standalone)
            .include(dependency(jetty_group, "jetty-ee10", jetty_version))
            .include(dependency(jetty_group, "jetty-ee10-servlet", jetty_version))
            .include(dependency("org.slf4j", "slf4j-simple", version(2,0,18)));
        // ...
```

With these dependencies defined, nothing really changed, the jar files are still
not in the `lib` directories. You get them there by telling `bld` that it should download
the dependencies for your project:

```console
./bld download
```
```
Analyzing dependencies...
Downloading: …/maven2/org/eclipse/jetty/ee10/jetty-ee10/12.1.12/jetty-ee10-12.1.12.jar ... not found
Downloading: …/maven2/jakarta/servlet/jakarta.servlet-api/6.0.0/jakarta.servlet-api-6.0.0.jar ... done
Downloading: …/maven2/org/eclipse/jetty/jetty-security/12.1.12/jetty-security-12.1.12.jar ... done
Downloading: …/maven2/org/eclipse/jetty/ee10/jetty-ee10-servlet/12.1.12/jetty-ee10-servlet-12.1.12.jar ... done
Downloading: …/maven2/org/eclipse/jetty/jetty-server/12.1.12/jetty-server-12.1.12.jar ... done
Downloading: …/maven2/org/eclipse/jetty/jetty-session/12.1.12/jetty-session-12.1.12.jar ... done
Downloading: …/maven2/org/eclipse/jetty/jetty-http/12.1.12/jetty-http-12.1.12.jar ... done
Downloading: …/maven2/org/eclipse/jetty/jetty-io/12.1.12/jetty-io-12.1.12.jar ... done
Downloading: …/maven2/org/slf4j/slf4j-simple/2.0.18/slf4j-simple-2.0.18.jar ... done
Downloading: …/maven2/org/eclipse/jetty/jetty-util/12.1.12/jetty-util-12.1.12.jar ... done
Downloading: https://repo.rife2.com/releases/org/eclipse/jetty/ee10/jetty-ee10/12.1.12/jetty-ee10-12.1.12.jar ... not found
Downloading: …/maven2/org/slf4j/slf4j-api/2.0.18/slf4j-api-2.0.18.jar ... done
Downloading: …/maven2/org/junit/jupiter/junit-jupiter/6.1.3/junit-jupiter-6.1.3.jar ... done
Downloading: …/maven2/org/jsoup/jsoup/1.23.2/jsoup-1.23.2.jar ... done
Downloading: …/maven2/org/junit/jupiter/junit-jupiter-api/6.1.3/junit-jupiter-api-6.1.3.jar ... done
Downloading: …/maven2/com/uwyn/rife2/rife2/1.10.1/rife2-1.10.1.jar ... done
Downloading: …/maven2/org/junit/jupiter/junit-jupiter-engine/6.1.3/junit-jupiter-engine-6.1.3.jar ... done
Downloading: …/maven2/org/opentest4j/opentest4j/1.3.0/opentest4j-1.3.0.jar ... done
Downloading: …/maven2/org/junit/platform/junit-platform-commons/6.1.3/junit-platform-commons-6.1.3.jar ... done
Downloading: …/maven2/org/apiguardian/apiguardian-api/1.1.2/apiguardian-api-1.1.2.jar ... done
Downloading: …/maven2/org/jspecify/jspecify/1.0.0/jspecify-1.0.0.jar ... done
Downloading: …/maven2/org/junit/platform/junit-platform-engine/6.1.3/junit-platform-engine-6.1.3.jar ... done
Downloading: …/maven2/org/junit/platform/junit-platform-console-standalone/6.1.3/junit-platform-console-standalone-6.1.3.jar ... done
Downloading: …/maven2/org/junit/jupiter/junit-jupiter-params/6.1.3/junit-jupiter-params-6.1.3.jar ... done
Downloading finished successfully.
```

If you now look into the `lib` directory, you'll see that all the transitive dependencies
have been downloaded into the directories of their respective scopes:

```
lib
├── bld
├── compile
│   ├── modules
│   └── rife2-1.10.1.jar
├── provided
│   └── modules
├── runtime
│   └── modules
├── standalone
│   ├── modules
│   ├── jakarta.servlet-api-6.0.0.jar
│   ├── jetty-ee10-servlet-12.1.12.jar
│   ├── jetty-http-12.1.12.jar
│   ├── jetty-io-12.1.12.jar
│   ├── jetty-security-12.1.12.jar
│   ├── jetty-server-12.1.12.jar
│   ├── jetty-session-12.1.12.jar
│   ├── jetty-util-12.1.12.jar
│   ├── slf4j-api-2.0.18.jar
│   └── slf4j-simple-2.0.18.jar
└── test
    ├── modules
    ├── apiguardian-api-1.1.2.jar
    ├── jsoup-1.23.2.jar
    ├── jspecify-1.0.0.jar
    ├── junit-jupiter-6.1.3.jar
    ├── junit-jupiter-api-6.1.3.jar
    ├── junit-jupiter-engine-6.1.3.jar
    ├── junit-jupiter-params-6.1.3.jar
    ├── junit-platform-commons-6.1.3.jar
    ├── junit-platform-console-standalone-6.1.3.jar
    ├── junit-platform-engine-6.1.3.jar
    └── opentest4j-1.3.0.jar
```

Now, for as long as you're using the same dependencies, you don't have to issue the
`download` command again. The jar files just remain in these directories and `bld`
uses them to construct the classpaths. Dependency resolution doesn't need to happen
anymore until you actually change the dependencies of your project.

This saves a lot on execution time and makes your project directory fully
self-contained with the following benefits:

* You always have everything you need to work, even without network access.
* IDEs can use the same jars and properly analyze your project, compile and run it.
* Automated backup system always capture a complete snapshot of your project at any given time.
* and more ...

## Updating dependencies

As time goes on, you'll likely want to check if there's newer versions of your
dependencies available and update them. `bld` comes with a handy `updates` command that
checks if there's any updates for your project's dependencies:

```console
./bld updates
```
```
The following dependency updates were found.
test:
    org.jsoup:jsoup:1.24.1
standalone:
    org.eclipse.jetty.ee10:jetty-ee10:12.1.16
    org.eclipse.jetty.ee10:jetty-ee10-servlet:12.1.16
    org.slf4j:slf4j-simple:2.0.20
```

You can then decide if this is a version you want to update to, and change your
build file accordingly:

```java
    // ...
    var jetty_group = "org.eclipse.jetty.ee10";
    var jetty_version = version(12,1,16);
    scope(standalone)
        .include(dependency(jetty_group, "jetty-ee10", jetty_version))
        .include(dependency(jetty_group, "jetty-ee10-servlet", jetty_version))
        .include(dependency("org.slf4j", "slf4j-simple", version(2,0,18)));
    // ...
```

Now it's time to run the `download` command again:

```console
./bld download
```
```
Analyzing dependencies...
Downloading: …/org/eclipse/jetty/ee10/jetty-ee10/12.1.16/jetty-ee10-12.1.16.jar ... not found
Downloading: …/org/eclipse/jetty/jetty-security/12.1.16/jetty-security-12.1.16.jar ... done
Downloading: …/org/eclipse/jetty/jetty-server/12.1.16/jetty-server-12.1.16.jar ... done
Downloading: …/org/eclipse/jetty/ee10/jetty-ee10-servlet/12.1.16/jetty-ee10-servlet-12.1.16.jar ... done
Downloading: …/org/eclipse/jetty/jetty-session/12.1.16/jetty-session-12.1.16.jar ... done
Downloading: …/com/uwyn/rife2/rife2/1.10.1/rife2-1.10.1.jar ... exists
Downloading: …/org/eclipse/jetty/jetty-http/12.1.16/jetty-http-12.1.16.jar ... done
Downloading: …/jakarta/servlet/jakarta.servlet-api/6.0.0/jakarta.servlet-api-6.0.0.jar ... exists
Downloading: …/org/eclipse/jetty/jetty-io/12.1.16/jetty-io-12.1.16.jar ... done
Downloading: …/org/slf4j/slf4j-simple/2.0.18/slf4j-simple-2.0.18.jar ... exists
Downloading: …/org/slf4j/slf4j-api/2.0.20/slf4j-api-2.0.20.jar ... done
Downloading: …/org/jsoup/jsoup/1.23.2/jsoup-1.23.2.jar ... exists
Downloading: …/org/junit/jupiter/junit-jupiter/6.1.3/junit-jupiter-6.1.3.jar ... exists
Downloading: …/org/eclipse/jetty/jetty-util/12.1.16/jetty-util-12.1.16.jar ... done
Downloading: …/org/junit/jupiter/junit-jupiter-api/6.1.3/junit-jupiter-api-6.1.3.jar ... exists
Downloading: …/org/junit/jupiter/junit-jupiter-params/6.1.3/junit-jupiter-params-6.1.3.jar ... exists
Downloading: …/org/junit/jupiter/junit-jupiter-engine/6.1.3/junit-jupiter-engine-6.1.3.jar ... exists
Downloading: …/org/junit/platform/junit-platform-commons/6.1.3/junit-platform-commons-6.1.3.jar ... exists
Downloading: …/org/opentest4j/opentest4j/1.3.0/opentest4j-1.3.0.jar ... exists
Downloading: …/org/jspecify/jspecify/1.0.0/jspecify-1.0.0.jar ... exists
Downloading: …/org/apiguardian/apiguardian-api/1.1.2/apiguardian-api-1.1.2.jar ... exists
Downloading: …/org/junit/platform/junit-platform-engine/6.1.3/junit-platform-engine-6.1.3.jar ... exists
Downloading: …/org/junit/platform/junit-platform-console-standalone/6.1.3/junit-platform-console-standalone-6.1.3.jar ... exists
Downloading: https://repo.rife2.com/releases/org/eclipse/jetty/ee10/jetty-ee10/12.1.16/jetty-ee10-12.1.16.jar ... not found
Downloading finished successfully.
```

`bld` is smart enough to check the existing files and to detect that they exist and are
identical, and downloads the new files for your updated dependencies.

However, since you might be combining automated dependency downloads with manually providing
jars, `bld` doesn't automatically delete the old dependency jars. Since these are still
in the `lib` directories, they will be included in the classpaths. This is most likely not
what you want, so you can manually delete them, or if you fully rely on `bld` for your
dependency management, you can use the `purge` command to get rid of any jar that
doesn't correspond to the current dependencies of your project:

```console
./bld purge
```
```
Deleting from standalone:
    jetty-server-12.1.12.jar
    jetty-security-12.1.12.jar
    jetty-io-12.1.12.jar
    jetty-http-12.1.12.jar
    slf4j-api-2.0.18.jar
    jetty-ee10-servlet-12.1.12.jar
    jetty-session-12.1.12.jar
    jetty-util-12.1.12.jar
Purging finished successfully.
```

In practice, many people will just combine these command in one line:

```console
./bld download purge
```

or abbreviated:

```console
./bld do pur
```

## Automating download and purge

If you fully want to hand over dependency management to `bld` and have all jars
automatically update as soon as you make changes to your project's dependencies, you
can set the `autoDownloadPurge` option to `true`:

```java
// ...
public class MyAppBuild extends WebProject {
    public MyAppBuild() {
        // ...
        autoDownloadPurge = true;
        // ...
    }
    // public static void main ...
}
```

`bld` will now calculate and store a signature of your project's dependencies and
automatically download and purge them when that signature changes. This will still keep
your build running as fast as before, as long your dependencies stay the same.

If you have any `SNAPSHOT` dependency versions in your dependencies, this will also
cause `bld` to access the internet every time you run it for your project. To work
offline, you'll then have to use `bld` with the `--offline` argument.

## Parallel resolution and downloads

Since v3.0, `bld` resolves transitive dependencies and transfers artifacts in
parallel. Artifacts are downloaded with at most six simultaneous connections, and
while the dependency tree is being walked during resolution, the POMs of
dependencies that have already been discovered are speculatively retrieved in
parallel. The result is guaranteed to be identical to a sequential resolution.

Two properties are available anywhere in the property hierarchy to tune this,
for instance when a repository can't handle multiple simultaneous connections:

```properties
# the number of parallel artifact transfers, 1 makes them sequential, defaults to 6
bld.transferParallelism=4
# the number of parallel POM retrievals during resolution, 1 disables them, defaults to 6
bld.resolutionParallelism=4
```

When `bld` is running in an interactive terminal, the progress of all the
parallel downloads is displayed live while they are happening.

## Local jars and directories

Not every dependency comes from a repository. When you have jars sitting on
disk, point at them directly:

```java
scope(compile)
    .include(local("libs/some-tool.jar"))
    .include(local("libs"));
```

A path to a jar file includes that jar, a path to a directory includes every
jar in it. Paths are relative to your project directory, and absolute paths
work too, which is convenient for jars that are shared between projects or
that live outside your source tree.

Local jars are used as they are. They're not resolved, so `bld` doesn't know
anything about their own dependencies, and nothing transitive is pulled in
for them.

The same works for modules with `localModule`:

```java
scope(compile)
    .include(localModule("mods/some-module.jar"));
```

> **NOTE:** you don't have to declare local jars at all. As described at the
> top of this section, the jars in your `lib` directories are used directly,
> so dropping one into `lib/compile` is enough to compile against it and
> `lib/test` is enough to test with it. If you manage your libraries yourself
> and stay within one project, you can skip dependencies altogether.

## Java modules

`bld` has direct support for [Java modules](https://dev.java/learn/modules/), which are distributed as regular jars.

The main difference when using Java modules is that alongside the traditional Java
classpath, there's now also a module path. Any jar that is specified on the module path
will be interpreted as an explicit or an automatic Java module.

`bld` automatically creates the module path for the various scopes by looking inside
the `lib/*/modules` directories. You can freely use any organization of classpaths and
module paths.

In order to have `bld` download project dependencies inside those `modules` directories,
all that is necessary is to replace `dependency(…)` with `module(…)`.

For example:

```java
    // ...
    scope(compile)
        .include(module("com.uwyn.rife2", "rife2", version(1,10,1)));
    scope(test)
        .include(dependency("org.jsoup", "jsoup", version(1,23,2)))
        .include(dependency("org.junit.jupiter", "junit-jupiter", version(6,1,3)))
        .include(dependency("org.junit.platform", "junit-platform-console-standalone", version(6,1,3)));
    scope(standalone)
        .include(module("org.eclipse.jetty.ee10", "jetty-ee10", version(12,1,16)))
        .include(module("org.eclipse.jetty.ee10", "jetty-ee10-servlet", version(12,1,16)))
        .include(module("org.slf4j", "slf4j-simple", version(2,0,18)));
    // ...
```

If you now look into the `lib` directory, you'll see that the module dependencies have
been placed inside the appropriate `modules` sub-directories:

```
lib
├── bld
│   ├── bld-wrapper.jar
│   ├── bld-wrapper.properties
│   └── bld.cache
├── compile
│   └── modules
│       └── rife2-1.10.1.jar
├── provided
│   └── modules
├── runtime
│   └── modules
├── standalone
│   └── modules
│       ├── jakarta.servlet-api-6.0.0.jar
│       ├── jetty-ee10-servlet-12.1.16.jar
│       ├── jetty-http-12.1.16.jar
│       ├── jetty-io-12.1.16.jar
│       ├── jetty-security-12.1.16.jar
│       ├── jetty-server-12.1.16.jar
│       ├── jetty-session-12.1.16.jar
│       ├── jetty-util-12.1.16.jar
│       ├── slf4j-api-2.0.20.jar
│       └── slf4j-simple-2.0.18.jar
└── test
    ├── modules
    ├── apiguardian-api-1.1.2.jar
    ├── jsoup-1.23.2.jar
    ├── jspecify-1.0.0.jar
    ├── junit-jupiter-6.1.3.jar
    ├── junit-jupiter-api-6.1.3.jar
    ├── junit-jupiter-engine-6.1.3.jar
    ├── junit-jupiter-params-6.1.3.jar
    ├── junit-platform-commons-6.1.3.jar
    ├── junit-platform-console-standalone-6.1.3.jar
    ├── junit-platform-engine-6.1.3.jar
    └── opentest4j-1.3.0.jar
```
## Version numbers

`bld` projects use [semantic versioning](https://maven.apache.org/pom.html#version-order-specification)
for its projects. Dependencies that also use semantic versioning, use the precedence
rules defined by that specification. When a dependency version can't be parsed as a
semantic version, `bld` will fall back to a generic version that uses the exact same
complex rules as those that Maven uses in this case. This allows `bld` to support any
existing Maven artifact versioning scheme, while promoting a more standardized approach
for its own projects.

When no version number is specified for a dependency, `bld` will look for the latest
version in the specified repositories and use that for the dependency in question.

## Version resolution

When dependency trees get bigger, you'll start seeing the same dependencies being pulled
in by others. It's also very common that the versions of those common
dependencies are not the same. To ensure that only one version of a particular
dependency is used in the classpaths of your project, like Maven and Gradle, `bld`
keeps the version that sits closest to the top of the tree it is resolving, and uses
that for any deeper instance of the same dependency. What decides is how deep a
dependency sits, not the order in which a pom lists it.

The dependencies that you declare yourself in a scope are each resolved with a tree
of their own, and when the same dependency turns up in more than one of those trees,
the highest of its versions is the one that ends up in your `lib` directory. So
declaring a version yourself doesn't lock it, a dependency of another one of your
dependencies can still bring a higher version along. The version overriding below
does lock it.

## Version overriding

As detailed in [Sensitive and Common Data](Sensitive-and-Common-Data), `bld` allows you
to use RIFE2's [hierarchical properties](https://github.com/rife2/rife2/wiki/Hierarchical-Properties)
infrastructure to pass properties into your project. The same hierarchical properties
function with `bld` [extensions](Extensions) with the `bld-wrapper.properties` file being
the final property collection.

Here's an overview of how the property collection hierarchies work for your `bld`
project and for the extension `bld` wrapper. Please refer to the [Sensitive and Common Data](Sensitive-and-Common-Data)
section for more details:

```
   Project Properties           Bld Wrapper Properties
           ↓                               ↓
Java System Properties          Java System Properties
           ↓                               ↓
[Local Properties File]         [Local Properties File] 
           ↓                               ↓
 [Bld Properties File]           [Bld Properties File] 
           ↓                               ↓
[Custom Properties File]        [Custom Properties File]
           ↓                               ↓
  System Env Variables            System Env Variables
```

`bld` supports a special property format that allows you to override the version of
any dependency that is encountered in your project or extensions. All that is required
is to use a property key that starts with `bld.override` somewhere in the property
hierarchy, and then to list the dependencies you want to override, seperated by commas.

For instance:

```properties
bld.override=org.jsoup:jsoup:1.18.2,org.slf4j:slf4j-simple:2.0.15
```

For clarity this can also be written as such, as long as each key starts with `bld.override`:

```properties
bld.override-jsoup=org.jsoup:jsoup:1.18.2
bld.override-slf4j=org.slf4j:slf4j-simple:2.0.15
```

There are so many use-cases for this, like making sure your organization only uses a
particular version of a dependency throughout, overriding a transitive dependency in your
extensions, trying out new dependency versions before fully committing, and more ...

For example, typing this:

```console
./bld -Dbld.override=org.jsoup:jsoup:1.18.2,org.slf4j:slf4j-simple:2.0.15 \
    download purge compile test
```

Allows you to quickly check if your project compiles with different dependency versions
and if the tests still pass, without having to make a change to the project file itself.

```
Analyzing dependencies...
Downloading: …/org/eclipse/jetty/ee10/jetty-ee10/12.1.16/jetty-ee10-12.1.16.jar ... not found
Downloading: …/org/eclipse/jetty/jetty-security/12.1.16/jetty-security-12.1.16.jar ... exists
Downloading: …/org/eclipse/jetty/jetty-server/12.1.16/jetty-server-12.1.16.jar ... exists
Downloading: …/com/uwyn/rife2/rife2/1.10.1/rife2-1.10.1.jar ... exists
Downloading: …/jakarta/servlet/jakarta.servlet-api/6.0.0/jakarta.servlet-api-6.0.0.jar ... exists
Downloading: …/org/eclipse/jetty/jetty-session/12.1.16/jetty-session-12.1.16.jar ... exists
Downloading: …/org/eclipse/jetty/jetty-http/12.1.16/jetty-http-12.1.16.jar ... exists
Downloading: …/org/slf4j/slf4j-api/2.0.20/slf4j-api-2.0.20.jar ... exists
Downloading: …/org/eclipse/jetty/ee10/jetty-ee10-servlet/12.1.16/jetty-ee10-servlet-12.1.16.jar ... exists
Downloading: …/org/eclipse/jetty/jetty-io/12.1.16/jetty-io-12.1.16.jar ... exists
Downloading: …/org/eclipse/jetty/jetty-util/12.1.16/jetty-util-12.1.16.jar ... exists
Downloading: …/org/junit/jupiter/junit-jupiter/6.1.3/junit-jupiter-6.1.3.jar ... exists
Downloading: https://repo.rife2.com/releases/org/eclipse/jetty/ee10/jetty-ee10/12.1.16/jetty-ee10-12.1.16.jar ... not found
Downloading: …/org/slf4j/slf4j-simple/2.0.15/slf4j-simple-2.0.15.jar ... done
Downloading: …/org/junit/jupiter/junit-jupiter-params/6.1.3/junit-jupiter-params-6.1.3.jar ... exists
Downloading: …/org/junit/jupiter/junit-jupiter-api/6.1.3/junit-jupiter-api-6.1.3.jar ... exists
Downloading: …/org/junit/jupiter/junit-jupiter-engine/6.1.3/junit-jupiter-engine-6.1.3.jar ... exists
Downloading: …/org/junit/platform/junit-platform-commons/6.1.3/junit-platform-commons-6.1.3.jar ... exists
Downloading: …/org/jspecify/jspecify/1.0.0/jspecify-1.0.0.jar ... exists
Downloading: …/org/apiguardian/apiguardian-api/1.1.2/apiguardian-api-1.1.2.jar ... exists
Downloading: …/org/jsoup/jsoup/1.18.2/jsoup-1.18.2.jar ... done
Downloading: …/org/junit/platform/junit-platform-engine/6.1.3/junit-platform-engine-6.1.3.jar ... exists
Downloading: …/org/junit/platform/junit-platform-console-standalone/6.1.3/junit-platform-console-standalone-6.1.3.jar ... exists
Downloading: …/org/opentest4j/opentest4j/1.3.0/opentest4j-1.3.0.jar ... exists
Downloading finished successfully.
Deleting from modules:
    slf4j-simple-2.0.18.jar
Deleting from test:
    jsoup-1.23.2.jar
Purging finished successfully.
Compilation finished successfully.
Test plan execution started. Number of static tests: 2
╷
├─ JUnit Jupiter
│  ├─ MyAppTest
│  │  ├─ verifyHello()
│  │  │       tags: []
│  │  │   uniqueId: [engine:junit-jupiter]/[class:com.example.MyAppTest]/[method:verifyHello()]
│  │  │     parent: [engine:junit-jupiter]/[class:com.example.MyAppTest]
│  │  │     source: MethodSource [className = 'com.example.MyAppTest', methodName = 'verifyHello', methodParameterTypes = '']
│  │  │   duration: 103 ms
│  │  │     status: ✔ SUCCESSFUL
│  │  ├─ verifyRoot()
│  │  │       tags: []
│  │  │   uniqueId: [engine:junit-jupiter]/[class:com.example.MyAppTest]/[method:verifyRoot()]
│  │  │     parent: [engine:junit-jupiter]/[class:com.example.MyAppTest]
│  │  │     source: MethodSource [className = 'com.example.MyAppTest', methodName = 'verifyRoot', methodParameterTypes = '']
│  │  │   duration: 4 ms
│  │  │     status: ✔ SUCCESSFUL
│  └─ MyAppTest finished after 115 ms.
└─ JUnit Jupiter finished after 122 ms.
Test plan execution finished. Number of all tests: 2

Test run finished after 148 ms
[         2 containers found      ]
[         0 containers skipped    ]
[         2 containers started    ]
[         0 containers aborted    ]
[         2 containers successful ]
[         0 containers failed     ]
[         2 tests found           ]
[         0 tests skipped         ]
[         2 tests started         ]
[         0 tests aborted         ]
[         2 tests successful      ]
[         0 tests failed          ]
```

## Bills of materials (BOMs)

Many projects publish a bill of materials (BOM), a POM whose dependency
management section contains the versions of a collection of artifacts that are
tested and released together. Vert.x, Spring, Jackson and JUnit are well-known
examples. Since v3.0, `bld` can import BOMs with the `bom(…)` method.

Dependencies that are declared without a version take the version that the BOM
manages, and transitive dependencies that match a BOM entry are pinned to the
BOM's version at any depth of the dependency tree. Upgrading to a new release
of a whole collection of artifacts then becomes a single version change of the
BOM.

For example:

```java
    // ...
    scope(compile)
        .include(bom("io.vertx", "vertx-stack-depchain", version(4,5,12)))
        .include(dependency("io.vertx", "vertx-core"))
        .include(dependency("com.fasterxml.jackson.core", "jackson-databind"));
    // ...
```

Both `vertx-core` and `jackson-databind` will now resolve to the versions that
are managed by the vert.x BOM, exactly as they would with Maven, instead of
resolving to their latest versions.

BOMs can also be written in a string format, with an optional `@bom` or `@pom`
type suffix:

```java
        .include(bom("io.vertx:vertx-stack-depchain:4.5.12"))
```

When resolving versions, the following precedence applies:

1. a version from a `bld.override` property always wins, this also applies to the version of the BOM itself
2. a version that is explicitly declared in your build file is never rewritten by a BOM
3. a version from a BOM that applies to the scope, when multiple BOMs manage the same dependency, a BOM declared in the dependency's own scope wins over an inherited one, and within a scope the first declared BOM wins
4. dependencies without a version that are not covered by any applicable BOM, resolve to their latest version as before

BOMs are declared per scope and only participate in version resolution, no
artifacts are transferred for them. BOMs that import other BOMs and dependency
management that is inherited from parent POMs, are all taken into account. BOM
entries are matched on their group and artifact identifiers.

BOMs follow the same scope composition as the classpaths:

* `compile` scope BOMs also apply to the `provided`, `runtime` and `test` scopes
* `runtime` and `provided` scope BOMs also apply to the `test` scope
* `test` scope BOMs only apply to the `test` scope
* `standalone` is a world of its own and only uses `standalone` scope BOMs

A BOM declared in the `compile` scope therefore also covers version-less
dependencies in the `test` scope, while a `test` scope BOM never influences
the published classpaths. When several applicable BOMs manage the same
dependency, a BOM declared in the scope where the dependency is used takes
precedence over a BOM that is inherited from a broader scope. For instance
if the `compile` scope imports a large platform BOM that also manages the
JUnit version, and the `test` scope declares the JUnit BOM explicitly, the
`test` scope JUnit BOM wins for the test dependencies. Among the inherited
BOMs the more fundamental scope wins, so the precedence order for the
`test` scope is `test`, `compile`, `provided`, `runtime`, and within a
scope the first declared BOM wins.

Because each scope resolves separately, a dependency that is managed by
BOMs in more than one scope, at different versions, can resolve to a
different version per scope. The `download` and `purge` commands warn when
that happens, showing the version that is used and the alternatives, so
that the conflict is visible.

When BOMs apply to a scope, the `download` and `purge` commands warn about
version-less dependencies in that scope that no BOM covers, since those
resolve to their latest version. Dependencies whose version comes from a
`bld.override` property are not reported. Some BOMs deliberately leave artifacts
unmanaged, for instance `junit-bom` doesn't manage
`junit-platform-console-standalone`, declare an explicit version for those
dependencies to pin them.

The `updates` command also checks the declared BOMs for newer versions and
reports them with an `@bom` suffix. Dependencies without a version that are
covered by an applicable BOM are not checked individually anymore, the BOM update itself
carries their update signal.

---

*Next learn more about [Team Setup](Team-Setup)*
