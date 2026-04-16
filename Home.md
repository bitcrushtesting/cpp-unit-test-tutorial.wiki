<!--
  Bitcrush Testing 2026
-->

# Embedded C++ Workshop: Code Structure & Unit Testing

Welcome to the Bitcrush Testing workshop on writing testable, well-structured C++ for embedded Linux targets.

## What You Will Learn

- How to structure C++ code so it can be unit tested
- How to write good unit tests and recognise bad ones
- How to handle hardware and library dependencies without making your code untestable

## Prerequisites

- Basic C++ knowledge
- Access to the target hardware for running tests
- The repository cloned and built. See the [README](https://github.com/bernhardtrinnes/cpp-unit-test-tutorial)

---

## Reference Pages

### [Test Architecture Patterns](Test-Architecture-Patterns)

A reference page covering the testing pyramid, layering, dependency control, test double vocabulary, and how to organise tests alongside production code. Read this first or return to it as a reference throughout the workshop.

### [Designing for Testability](Designing-for-Testability)

How to design new code with testability built in from the start, and how to introduce testability incrementally into a legacy codebase without a big-bang rewrite.

### [Effective Use of Test Doubles](Effective-Use-of-Test-Doubles)

When to use a dummy, stub, fake, spy, or GMock mock. Covers practical patterns for writing and organising test doubles, and the mistakes that make them a maintenance burden.

### [Refactoring Toward Testability](Refactoring-Toward-Testability)

A step-by-step walkthrough refactoring a realistic untestable class into a fully tested design. Covers interface extraction, adapter wrapping, constructor injection, and writing the test suite. Companion code in `workshop/06_refactoring/`.

### [Deterministic Testing](Deterministic-Testing)

Patterns for eliminating non-determinism caused by timing, concurrency, and hardware interaction. Covers virtual time, state machine sequencing, synchronous executors, ISR simulation, GPIO abstraction, and sequenced hardware fakes. Companion code in `workshop/07_deterministic_testing/`.

### [Black-Box Testing from Doxygen](BlackBox-Testing-from-Doxygen)

How to write unit tests against a documented public header without reading the implementation. Covers writing testable Doxygen contracts, the pimpl idiom for hiding internals, deriving tests from documentation clauses, and using documentation coverage as the completeness metric. Companion code in `workshop/08_blackbox_testing/`.

### [Testing Processes](Testing-Processes)

How to run testing as a repeatable process. Covers who writes tests and when, the CI gate, the definition of done, and the components of a test plan.

### [Test Plan Template](Test-Plan-Template)

A ready-to-fill Markdown template covering all ten plan components: header, scope, objectives, test levels, hardware requirements, test cases, coverage goals, pass/fail criteria, known limitations, and revision history.

### [Development Ticket Template](Development-Ticket-Template)

A ticket template with mandatory quality gates and a definition of done checklist. Ensures that testing obligations are defined before implementation starts and are visible to code reviewers.

---

## Modules

### [Module 01: Code Structure](01-Code-Structure)

Learn the difference between monolithic code that is impossible to test and a layered design that isolates hardware from business logic.

### [Module 02: Unit Tests](02-Unit-Tests)

See what makes a unit test good or bad. Covers test naming, isolation, determinism, and using test doubles.

### [Module 03: Hardware Dependencies](03-Hardware-Dependencies)

Learn the adapter pattern to wrap vendor libraries and hardware APIs so your logic stays testable, even when tests can only run on the target.

### [Module 04: Qt Signals and Slots](04-Qt-Signals-Slots)

Learn how to test Qt5 signals and slots with GTest and `QSignalSpy`. Covers direct vs queued connections, the `QCoreApplication` requirement, and common mistakes.

### [Module 05: Dependency Injection](05-Dependency-Injection)

Learn constructor injection in plain C++ and with Qt objects. Shows hand-written fakes, spy objects, and GMock mocks, and explains why injecting interfaces makes every collaborator replaceable in tests.

### [Module 06: Refactoring Toward Testability](06-Refactoring)

Hands-on refactoring of a realistic untestable class into a fully tested design, step by step. Companion code in `workshop/06_refactoring/`.

### [Module 07: Deterministic Testing](07-Deterministic-Testing)

Testing patterns for timing, concurrency, and hardware interaction. Companion code in `workshop/07_deterministic_testing/`.

### [Module 08: Black-Box Testing from Doxygen](08-BlackBox-Testing)

Writing unit tests from a Doxygen-documented public header without reading the implementation. Companion code in `workshop/08_blackbox_testing/`.
