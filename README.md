# Calculator Quality Testing

A Java Maven project that focuses on improving and testing a calculator implementation.

## Overview

The project contains a calculator class with common arithmetic operations and a small command-line app for evaluating simple expressions. The test suite checks the expected behavior for arithmetic operations, input validation, and edge cases such as division by zero and negative factorial input.

## Features

- Addition, subtraction, multiplication, and division
- Factorial calculation
- Expression parsing for simple operations
- Input validation for invalid expressions
- Error handling for division by zero
- JUnit 5 tests
- JaCoCo test coverage configuration

## Tech Stack

- Java 17
- Maven
- JUnit 5
- JaCoCo

## Project Structure

```text
CalculatorQualityTesting/
├── pom.xml
├── src/main/java/edu/pnu/badcalc/
│   ├── App.java
│   └── Calculator.java
└── src/test/java/edu/pnu/badcalc/
    └── CalculatorTest.java
```

## How To Run

Run the test suite:

```bash
mvn test
```

Generate the coverage report:

```bash
mvn test jacoco:report
```

Run the console app:

```bash
mvn exec:java -Dexec.mainClass="edu.pnu.badcalc.App"
```

The console accepts expressions in this format:

```text
2 + 3
10 / 2
```

Type `quit` to exit.

## Concepts Demonstrated

- Unit testing with JUnit 5
- Refactoring faulty logic
- Edge-case testing
- Exception testing
- Basic command-line interaction
- Code coverage with JaCoCo
