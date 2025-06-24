[Kotlin](https://kotlinlang.org) is supported via [Extensions](Extensions).

Be sure to satisfy the [Kotlin compiler requirement](https://github.com/rife2/bld-kotlin?tab=readme-ov-file#kotlin-compiler-requirement).

## TL;DR

The quickest way to create a bld project with Kotlin support is by using the [Kotlin Example Project for bld](https://github.com/rife2/kotlin-bld-example) template on GitHub.

![Screenshot from 2024-01-21 08-41-55](https://github.com/rife2/bld/assets/705618/3fbeabfe-27bd-47db-bfd8-bdcbf113ba56)

The template has built-in support for Kotlin, [Dokka](https://github.com/Kotlin/dokka) and [Detekt](https://detekt.dev/).

## Manual Steps

### Create a New Project

To create a new project:

```console
bld create-lib
```

You'll be asked for some configuration options, use something like:

```console
❯ bld create-lib
Please enter a package name (for instance: com.example):
com.example
Please enter a project name (for instance: my-app):
MyKotlinExample
Please enter the base name for generated project classes (default: MyKotlinExample):
MyKotlinExample
Downloading finished successfully.
The project was successfully created at '/tmp/MyKotlinExample'.
```

### Install the [Kotlin Extension](https://github.com/rife2/bld-kotlin)

First, go to the new project directory:

```console
cd MyKotlinExample
```

Then, edit the `lib/bld/bld-wrapper.properties` file by changing:

```properties
bld.extensions=
bld.repositories=MAVEN_CENTRAL,RIFE2_RELEASES
```

to:

```properties
bld.extensions=com.uwyn.rife2:bld-kotlin:1.1.0
bld.repositories=MAVEN_CENTRAL,RIFE2_RELEASES,RIFE2_SNAPSHOTS
```

And finally, download the extension and dependencies:

```console
./bld download
```

### Configure the Project

#### Create the Source Directories

```console
mkdir src/{main,test}/kotlin
```

#### Configure the Build File

Open the project in [IntelliJ IDEA](https://www.jetbrains.com/idea/) (or [Visual Studio Code](https://code.visualstudio.com/))

Make sure the `compile` command is using the extension by adding the following to the `src/bld/java/com/example/MyKotlinExampleBuild.java` build file, right before the `main` method:

```java
@BuildCommand(summary = "Compiles the Kotlin project")
@Override
public void compile() throws IOException {
   // The source code located in src/main/kotlin and src/test/kotlin will be compiled
   new CompileKotlinOperation()
           .fromProject(this)
           .execute();
}
```

#### Configure Kotlin

Include the standard repositories and Kotlin standard library dependency within the build file `ExampleBuild` method:

```java
repositories = List.of(MAVEN_CENTRAL, RIFE2_RELEASES);

final var kotlin = version(2, 1, 10);
scope(compile).include(dependency("org.jetbrains.kotlin", "kotlin-stdlib", kotlin));
```

and download again:

![Screenshot from 2024-01-19 11-26-08](https://github.com/rife2/bld/assets/705618/73b1039e-7d90-4626-90c9-736e226685fa)


### Configure IntelliJ IDEA Modules

In IDEA, select `File > Project Structure > Project Settings > Modules` and add the `src/main/kotlin` and `src/test/kotlin` directories:

![Screenshot from 2024-01-19 00-06-45](https://github.com/rife2/bld/assets/705618/4fb9fb39-e7f8-48f2-a465-271736b57975)
![Screenshot from 2024-01-19 00-07-14](https://github.com/rife2/bld/assets/705618/bd8b08c7-80ef-4dfc-98ed-bbead4a6c250)

### Done!

You are done. The project will compile everything located in the `src/main/kotlin` and `src/test/kotlin` directories.

Open the terminal pane and type:

![Screenshot from 2024-01-19 00-44-38](https://github.com/rife2/bld/assets/705618/5a5012c3-35da-4cd4-a830-a100a5e0d86e)


### Convert the Example Sources (*IntelliJ IDEA*, *Optional*)

For example, to convert the main example source to Kotlin:

1. Create a `MyKotlinExampleLib.kt` file in `src/main/kotlin`
2. Copy the content of the `src/main/java/com/example/MyKotlinExampleLib.java`and paste in the new Kotlin file
3. IDEA will ask you to convert it, do so.
4. Delete the Java file that was just converted.

The same process can be used to copy the test example source. 

_Do not use the IDEA option to convert a class to Kotlin, as it will mess up the project._

### Using [JUnit](https://junit.org/) (*Optional*)

In order to use JUnit for tests, remove the following line from the Build file:

```java
testOperation().mainClass("com.example.MyKotlinExampleTest");
```

and add the JUnit test dependencies:

```java
scope(test)
    .include(dependency("org.jetbrains.kotlin", "kotlin-test-junit5", kotlin))
    .include(dependency("org.junit.jupiter", "junit-jupiter", version(5, 13, 1)))
    .include(dependency("org.junit.platform", "junit-platform-console-standalone", version(1, 13, 1)))
    .include(dependency("org.junit.platform", "junit-platform-launcher", version(1, 13, 1)));
```

---

*Next learn more about [JDK Tools](JDK-Tools)*