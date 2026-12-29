# Contributing to xmlConfig4J

## Reporting a problem or suggesting a feature

For a bug report, include your JDK and xmlConfig4J versions, what you expected
and what happened. A small class with the relevant `@Value` fields, your
`BindingBuilder` settings and a sample of the XML can help reproduce the problem.
Replace any private configuration values with sample data.

For a new feature, use the [feature request template](.github/ISSUE_TEMPLATE/feature_request.md)
to describe the use case, your proposed solution and alternatives.
For security issues, follow the private reporting instructions in
[SECURITY.md](SECURITY.md).

## Building and testing the library

Use JDK 21 and Maven. From the root of your clone, check the Java version
Maven is using, then run the library tests and build the JAR.

```sh
mvn --version
mvn -f xmlConfig4J/pom.xml package
```

The JAR goes into `xmlConfig4J/target/`. The [example](example/pom.xml) is a
separate Maven project that specifies its own version of the library.

The [library POM](xmlConfig4J/pom.xml) selects tests under
[`xmlConfig4J/test/test/`](xmlConfig4J/test/test/). To also run the annotation
tests under [`xmlConfig4J/test/validation/`](xmlConfig4J/test/validation/),
run this command separately.

```sh
mvn -f xmlConfig4J/pom.xml "-Dtest=validation/**/*.java" test
```

## Preparing a pull request

You can start a branch from `master` in your fork. The library code lives in
[`xmlConfig4J/src/`](xmlConfig4J/src/). For a bug fix, try to reproduce the
problem in a JUnit test alongside a similar case.

* [TestRecord](xmlConfig4J/test/test/TestRecord.java) uses
  [`Validator.validate`](xmlConfig4J/test/utils/Validator.java) to compare a
  value with the result of writing and reading it as XML.
* [TestCyclicData](xmlConfig4J/test/test/TestCyclicData.java) uses
  `Validator.validate2` to compare the XML before and after a round trip.

Open a pull request against `master`. Use the [pull request template](.github/pull_request_template.md)
to describe the change, link any related issue and mention what you tested.
If the XML format changes, show a small before-and-after example and explain
how existing files are handled.
