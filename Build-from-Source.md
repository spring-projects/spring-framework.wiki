_This document describes how to build the Spring Framework from the command line
and how to import the Spring Framework projects into an IDE. You may also be
interested to see [[Code Style]] and [[IntelliJ IDEA Editor Settings]]._

The Spring Framework uses a [Gradle](https://gradle.org) build. The instructions below
use the [Gradle Wrapper](https://vimeo.com/34436402) from the root of the source tree.
The wrapper script serves as a cross-platform, self-contained bootstrap mechanism
for the build system.

### Before You Start

To build you will need [Git](https://docs.github.com/en/get-started/quickstart/set-up-git) and
[JDK 24](https://bell-sw.com/pages/downloads/#jdk-24).

For users of SDKMAN, Spring Framework provides `.sdkmanrc` files that configures the current Java version in your console.
Simply use `sdk env` to do so.
This command is also available in the 6.2 branch, which uses JDK 17.


### Get the Source Code

```shell
git clone git@github.com:spring-projects/spring-framework.git
cd spring-framework
```

### Build from the Command Line

To compile, test, and build all jars, distribution zips, and docs use:

```shell
./gradlew build
```

The first time you run the build it may take a while to download Gradle and all build dependencies, as well as to run all tests. Once you've bootstrapped a Gradle distribution and downloaded dependencies, those are cached in your `$HOME/.gradle` directory.

Gradle has good incremental build support, so run without `clean` to keep things snappy. You can also use the `-a` flag and the `:<project>` prefix to avoid evaluating and building other modules. For example, if iterating over changes in `spring-webmvc`, run with the following to evaluate and build only that module:

```shell
./gradlew -a :spring-webmvc:test
```


### Install in local Maven repository

If you need to publish Spring Framework artifacts locally for testing, you can do the following:

```shell
./gradlew pTML -PskipDocs
```

`pTML` is an abbreviation for the `publishToMavenLocal` task. The `skipDocs` property will skip the "documentation" and "distribution" tasks (typically, the javadoc, kdoc and zip artifacts for docs in general). This can be useful for local iterations, but it is advised to run the full build before submitting a Pull Request.

To install all Spring Framework jars in your local Maven repository, use the following.

```shell
./gradlew publishToMavenLocal
```


### Import into your IDE

Ensure JDK 17 is configured properly in the IDE.
Follow the instructions for [Eclipse](https://github.com/spring-projects/spring-framework/blob/master/import-into-eclipse.md) and [IntelliJ IDEA](https://github.com/spring-projects/spring-framework/blob/master/import-into-idea.md).
