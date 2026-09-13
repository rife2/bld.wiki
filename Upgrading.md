## Moving to 3.0

Two things changed in 3.0 that can break an existing project.

The `SONATYPE_RELEASES`, `SONATYPE_SNAPSHOTS`, `SONATYPE_RELEASES_LEGACY` and
`SONATYPE_SNAPSHOTS_LEGACY` repositories were removed. Sonatype retired those
endpoints, replace them with `CENTRAL_RELEASES` and `CENTRAL_SNAPSHOTS`.

A repository name that doesn't resolve is now reported and skipped instead of
being used. Before, a name like `repository("myrepo")` that had no matching
`bld.repo.myrepo` property became a repository at that relative path, which
silently published into a directory instead of uploading anything. Now it
warns and is left out. Declare the property, use one of the standard names, or
write out the location. A `bld.repo.` property that holds something that isn't
an absolute path or a URL is refused outright.

> **NOTE:** `bld` now bundles RIFE2's JSON support, so `rife.json` is
> available to your build logic without declaring anything.

`bld` offers a very convenient way to upgrade an existing project to the
latest version. If you use a package manager like Homebrew or SDKMAN!, a
global `bld` tool will be installed on your system. This tool can be used to
automatically upgrade your project.

## Verify the installed bld version

Do to so, just type:

```console
bld
```

> **NOTE**: you can also use the self-contained `bld` jar instead, you can find
> more information in the [installation](installation) section.

You'll see the welcome message with a list of commands that are supported, for
instance:

```
Welcome to bld 3.0.1.
Java version 25.0.3 (Oracle Corporation).

The bld CLI provides its features through a series of commands that
perform specific tasks. The help command provides more information about
the other commands.

Usage: help [command] [--json]

The following commands are supported:

  create        Creates a new project from multiple choice
  create-app    Creates a new Java application project
  create-base   Creates a new Java baseline project
  create-lib    Creates a new Java library project
  create-rife2  Creates a new RIFE2 web application project
  help          Provides help about any of the other commands
  upgrade       Upgrades the bld wrapper to the latest version
  version       Outputs the version of the build system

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

You'll notice that the version is `3.0.1` and also that `upgrade` is one
of the available commands.

> **NOTE**: you could have used the `bld version` command to directly
> check the version, but I wanted to highlight the `upgrade` command at
> the same time

## Verify the bld version of your project

With your project as your current directory, you can check the version directly:

```console
./bld version
bld 1.9.1
```

You can see that the version is older than the installed version of `bld`.

## Upgrade your project

Still with your project as your current directory, you can use the globally
installed version of `bld` to perform the upgrade.

```console
bld upgrade
The wrapper was successfully upgraded to 3.0.1.
```

> **NOTE**: it can be confusing to spot the difference between `bld` and `./bld`,
> the first one is installed in your global path, the second one is project specific.
> Upgrading is only available from the globally installed `bld`.

> **TIP**: since `bld` doesn't need to be installed and can be ran directly from its
> jar file, you can upgrade any project without requiring any installation, for
> instance: 
> 
> `bash -c "$(curl -fsSL https://rife2.com/bld/upgrade.sh)"`

## Verify that the upgrade succeeded

You can now use the version command again with your project's bld:

```console
./bld version
bld 3.0.1
```

By using `git` you can also verify exactly which files were changed:

```console
git status
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   .idea/libraries/bld.xml
	modified:   .vscode/settings.json
	modified:   lib/bld/bld-wrapper.jar
	modified:   lib/bld/bld-wrapper.properties

no changes added to commit (use "git add" and/or "git commit -a")
```

---

*Next learn more about [Extensions](Extensions)*