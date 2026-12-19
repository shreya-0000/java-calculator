# Java Calculator with GitHub Actions

A command-line calculator built using Java and Maven. It supports addition, subtraction, multiplication, division, and modulo, with JUnit 5 unit tests and a GitHub Actions CI workflow.

## Requirements
- JDK 21+
- Apache Maven 3.9+
- Git

## Run locally
```bash
mvn clean test
mvn package
java -cp target/classes com.chatura.calculator.Main
```

## GitHub Actions
On pushes or pull requests to `main`, the workflow builds and tests the project with Maven, then uploads the packaged JAR as an artifact.
