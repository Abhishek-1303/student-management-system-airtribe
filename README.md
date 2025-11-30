# Student Management System

## Overview
A sample Java console application demonstrating core Java concepts and a simple Student Management System using in-memory `ArrayList`. Implements OOP (encapsulation, inheritance, polymorphism), primitives & casting, constructors, package structure, and a menu-driven UI.

## Requirements satisfied (mapping)
1. Environment Setup & JVM Understanding
    - See `docs/JVM_Architecture_Report.md` for full report (diagram, JIT vs Interpreter, bytecode, WORA)
    - Setup steps below include JDK install and environment variable instructions.

2. Package Structure & Basic Syntax
    - Packages: `com.airtripe.studentmanagement.entity`, `.service`, `.util`, `.main`
    - Demonstrates package-private class `ConsoleUtil`, FQCN usage and imports, primitives and casting in `PrimitiveDemo`.

3. OOP Implementation
    - Encapsulation: private attributes + getters/setters in `Person`, `Student`.
    - Inheritance: `Person -> Student -> GraduateStudent`. Constructor chaining implemented.
    - Polymorphism: method overloading, overriding. Dynamic dispatch shown in `Application.PersonRefTest`.

4. Advanced OOP Concepts
    - Abstraction/Interfaces: (You can add an interface if needed; the structure easily allows adding `Registrable` interface.)
    - Constructors: default, parameterized, copy constructors present.

5. Application Logic & Problem Solving
    - Entities: Student, Course, Enrollment
    - CRUD: implemented in `StudentService`
    - ArrayList used for data management
    - Search by ID/name implemented; menu-driven console provided in `Application`

## Setup & Installation (JDK + Maven)
### Install JDK 17 (example - Linux/macOS/Windows)
- **Windows**
    1. Download JDK 17 from Oracle/OpenJDK (e.g., Temurin) and run installer.
    2. Set `JAVA_HOME` to JDK folder (e.g., `C:\Program Files\Adoptium\jdk-17`).
    3. Add `%JAVA_HOME%\bin` to `PATH`.

- **macOS (Homebrew)**
```bash
brew install --cask temurin17
export JAVA_HOME=$(/usr/libexec/java_home -v 17)
