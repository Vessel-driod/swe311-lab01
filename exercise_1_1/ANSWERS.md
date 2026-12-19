# SWE 311 Lab 1.1 – Answers

## 1. What is the purpose of a license compliance audit?

A license compliance audit helps identify the licenses used by a project's dependencies. It helps developers understand their legal obligations and avoid using software in ways that violate license conditions.

## 2. What licenses were identified in this project?

The license audit identified the following licenses:

- MIT
- ISC
- Apache-2.0
- BSD-3-Clause
- BSD-2-Clause
- BlueOak-1.0.0
- CC-BY-3.0
- CC0-1.0
- MIT AND CC-BY-3.0

The full dependency audit identified 128 packages, while the production dependency audit identified 76 packages.

## 3. What is the difference between permissive and copyleft licenses?

Permissive licenses, such as MIT and Apache-2.0, generally allow users to use, modify, and distribute software with relatively few conditions.

Copyleft licenses, such as GPL and AGPL, impose additional requirements on distributing modified or combined works covered by those licenses.

## 4. What are the implications of the AGPL license?

The AGPL is a strong copyleft license. It includes requirements relating to providing source code to users who interact with a modified version over a network. Developers must review its requirements before incorporating AGPL-covered software into a project.

## 5. Why is SPDX integration important?

SPDX identifiers provide a standard way to declare software licenses. They make license information easier for developers and automated tools to identify and review.

In this project, the package license was set to Apache-2.0, and an SPDX identifier was added to the JavaScript source file.

## 6. What files support license compliance in this project?

The project includes:

- `LICENSE` – contains the Apache License 2.0 text.
- `NOTICE` – provides project and third-party attribution information.
- `LICENSE_AUDIT.md` – documents the license audit and findings.
- `package.json` – declares the project's license.
- `src/index.js` – contains an SPDX license identifier.

## 7. What did I learn from this exercise?

I learned how to inspect dependency licenses using license-checker, understand the differences between common open-source licenses, and add SPDX license information to a project. I also learned the importance of documenting license obligations and maintaining compliance when using third-party packages.

## GitHub Repository

https://github.com/Vessel-driod/swe311-lab01
