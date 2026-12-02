# Java scope encapsulation

Java coursework exercises covering variable scope, constructors, encapsulation, packages, arrays, and ArrayList operations.

## Coursework identity

Original repository: `sanalif/105223004_Latihan-W5-PBO`. This README retains the original assignment identifier. Repository name: `java-scope-encapsulation`.

## Features

- Instance, local, and static variables with this references
- Getters, setters, and access modifiers across packages
- String arrays, ArrayList edits, and arrays of student objects

## Source map

- `Encapsulasi/Car.java`
- `Encapsulasi/Mahasiswa.java`
- `Encapsulasi/Main.java`
- `Mahasiswa.java`
- `Main.java`
- `arraylist/Main.java`
- `arrayobject/Main.java`
- `myPackage/Main.java`
- `myPackage/MyClass.java`

## Requirements

- JDK with javac and java; exact supported version is not specified
- Java standard library only; no external library imports found

## Installation and run status

No installation or run procedure has been verified for this snapshot. Executable setup commands are intentionally withheld from this draft. Review the requirements and known limitations first; an isolated build or preview is needed before publishing a tested procedure.

## Known limitations and review findings

- Car fields are never initialized, so the access-modifier demo prints null/default values (Encapsulasi/Car.java:4-10; Encapsulasi/Main.java:24-27).
- A comment says nama cannot be accessed directly although its package-private field is accessed from the same package (Main.java:6,13; Mahasiswa.java:4).
- tampilkanInfo prints a local name instead of the instance name; this should be explicitly labeled as a scope demonstration (Mahasiswa.java:19-23).
- No project-specific README is supplied.
- No automated tests or build-tool manifest are present in the collected snapshot.

## Suggested follow-up (not implemented)

- Clarify intentional default values and shadowing in the exercise notes.
- Correct the access-modifier explanation without changing the coursework identity.
- Add project-specific setup notes and focused tests while retaining the original assignment identifier.

## Review scope and evidence

Static review of the downloaded default-branch snapshot only; no commit-history scan, dependency installation, compilation, or runtime execution was performed. No source files or remote repositories were modified.

- `Mahasiswa.java:19-45`
- `Encapsulasi/Mahasiswa.java:3-50`
- `arraylist/Main.java:8-46`
- `arrayobject/Main.java:10-32`
- `myPackage/Main.java:3-15`

## Attribution and licensing

This is documentation for the existing coursework in `sanalif/105223004_Latihan-W5-PBO`; it does not assert new authorship or relicense the code. No license file was present in the collected snapshot. No license changes are proposed or applied; confirm reuse permissions with the owner.
## Repository identity

Current repository: `sanalif/java-scope-encapsulation`. Original repository identifier: `105223004_Latihan-W5-PBO`. The original coursework context and contribution history are retained.
