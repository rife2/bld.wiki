# Publishing to a Maven Repository

Publishing artifacts to a Maven repository with bld is straight forward.

## Setup

First, make sure that your build file is extending `Project`, so that the publishing operation is available:

```java
public class MyLibraryBuild extends Project {
  // ...
}
```

## Repository

Then you'll need to set up one or more repository to publish your artifact to.

For example, to publish to [Maven Central](https://central.sonatype.com/), add the following to your build file:

```java
publishOperation()
  .repository(CENTRAL_RELEASES)
          .withCredentials(
              property("centralUser"), 
              property("centralPassword"));
```

> **NOTE**: Sonatype has [sunset OSSRH](https://central.sonatype.org/pages/ossrh-eol/) and replaced it
> with Central Publisher Portal, and the OSSRH endpoints no longer exist. The repository constants that
> pointed at them, `SONATYPE_RELEASES` and `SONATYPE_SNAPSHOTS`, have been removed from `bld`. If your
> build file still references them, replace them with `CENTRAL_RELEASES` and `CENTRAL_SNAPSHOTS`. The
> rest of your build sources can stay the same.
> 
> `bld` uses the [Portal OSSRH Staging API](https://central.sonatype.org/publish/publish-portal-ossrh-staging-api/)
> with the repository `CENTRAL_RELEASES`. When publishing a release, `bld` will automatically
> close the staging repository so that your new deployment is ready for publication through
> your [portal deployments](https://central.sonatype.com/publishing/deployments).
> 
> Old OSSRH tokens don't work with Central Publisher Portal, a [new user token](https://central.sonatype.com/account)
> needs to be generated in order for your publications to succeed.

## Artifact

Next, you'll need to provide some information about your artifact, developer(s), license and scm, if any. For example:

```java
publishOperation()
  // ...
  .info(new PublishInfo()
          .groupId("com.example")
          .artifactId("my-cool-library")
          .name("My Library")
          .description("My Library is very cool!")
          .url("https://github.com/johndoe/mylibrary")
          .developer(new PublishDeveloper()
                  .id("johndoe")
                  .name("John Doe")
                  .email("john@doe.com")
                  .url("https://doe.com/"))
          .license(new PublishLicense()
                  .name("The Apache License, Version 2.0")
                  .url("https://www.apache.org/licenses/LICENSE-2.0.txt"))
          .scm(new PublishScm()
                  .connection("scm:git:https://github.com/johndoe/mylibrary.git")
                  .developerConnection("scm:git:git@github.com:johndoe/mylibrary.git")
                  .url("https://github.com/johndoe/mylibrary"))
          .signKey(property("signKey"))
          .signPassphrase(property("signPassphrase")));
```

## Credentials

In the examples above, you'll notice that the repository and signing credentials are set via properties. Be sure to read the section on how bld can be used to handle [sensitive data](Sensitive-and-Common-Data).

## Publish

Finally, to publish your artifact, use the following command:

```console
./bld publish
```

> **NOTE**: If you're not ready to publish your artifacts publicly, you can always use
> `./bld publish-local` and your project will be published to your local Maven repository.

## Dependency management

Since v3.0, the generated POM reflects the BOMs that your project declares in
the `compile`, `runtime` and `provided` scopes. They are emitted in a
`dependencyManagement` section as imports, and dependencies whose version is
managed by a BOM stay version-less in the POM, consumers receive their
versions through the imported BOM exactly as your project resolved them.

Version-less dependencies that no BOM covers are frozen to the version that
is resolved at publish time, as are version-less BOMs themselves, so the
published POM always declares reproducible versions. The repositories that
are used for this resolution can be customized with
`PublishOperation.dependencyRepositories()`, they default to your project's
regular dependency repositories.

---

*Next learn more about [Kotlin Support](Kotlin-Support)*