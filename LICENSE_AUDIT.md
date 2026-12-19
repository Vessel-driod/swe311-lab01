# SWE 311 – Lab Exercise 1.1

# License Compliance Audit & SPDX Integration

## 1. Introduction

The purpose of this exercise is to audit the software licenses of project dependencies and implement SPDX license identification.

The project uses Node.js and the following dependencies:

- Express
- Lodash
- MySQL2

The project itself is licensed under the Apache License 2.0.

## 2. Project Setup

The project directory is named `swe311-lab01`.

The project was initialized using:

```bash
npm init -y
```

The following dependencies were installed:

```bash
npm install express lodash mysql2
```

The license auditing tool was installed using:

```bash
npm install --save-dev license-checker
```

## 3. Dependency License Audit

The license auditing tool was used to inspect the licenses of direct and transitive dependencies.

The following command was executed:

```bash
npx license-checker --summary
```

### 3.1 Full Dependency License Summary

The audit identified 128 packages with the following license distribution:

| License           | Number of Packages |
| ----------------- | -----------------: |
| MIT               |                 98 |
| ISC               |                 19 |
| Apache-2.0        |                  4 |
| BSD-3-Clause      |                  2 |
| BlueOak-1.0.0     |                  1 |
| BSD-2-Clause      |                  1 |
| CC-BY-3.0         |                  1 |
| CC0-1.0           |                  1 |
| MIT AND CC-BY-3.0 |                  1 |
| **Total**         |            **128** |

### 3.2 Production Dependency License Summary

The following command was executed:

```bash
npx license-checker --production --summary
```

The production-only audit identified 76 packages.

| License      | Number of Packages |
| ------------ | -----------------: |
| MIT          |                 69 |
| ISC          |                  4 |
| Apache-2.0   |                  2 |
| BSD-3-Clause |                  1 |
| **Total**    |             **76** |

### 3.3 Audit Findings

The audit shows that MIT is the most common license among the project's dependencies.

The full audit includes development dependencies, while the production audit focuses on packages required by the application at runtime.

Most identified licenses are permissive and generally allow commercial software use, provided their respective conditions are followed.

Third-party license obligations must still be reviewed individually, particularly for packages with multiple or less familiar license identifiers.

## 4. License Compatibility Matrix

The following table compares four major open-source licenses.

| Feature                  | MIT                      | Apache 2.0            | GPLv3                                             | AGPLv3                                                                       |
| ------------------------ | ------------------------ | --------------------- | ------------------------------------------------- | ---------------------------------------------------------------------------- |
| Commercial use           | Allowed                  | Allowed               | Allowed                                           | Allowed                                                                      |
| Modification             | Allowed                  | Allowed               | Allowed                                           | Allowed                                                                      |
| Proprietary distribution | Allowed                  | Allowed               | Generally restricted for covered derivative works | Generally restricted for covered derivative works                            |
| Source code disclosure   | Not required             | Not required          | Required when distributing covered works          | Required when distributing covered works; network-use provision also applies |
| Patent grant             | No explicit patent grant | Explicit patent grant | Yes, with conditions                              | Yes, with conditions                                                         |
| Copyleft                 | No                       | No                    | Strong                                            | Strong, including network-use obligations                                    |

## 5. AGPL-3.0 Legal and Architectural Implications

If an organization develops a proprietary commercial product using MIT and Apache-licensed libraries, it can generally distribute the product as proprietary software while complying with the applicable license conditions.

However, integrating an AGPL-3.0 library introduces additional legal considerations.

AGPL-3.0 contains a network-use provision. Users interacting remotely with a modified version of AGPL-covered software must be offered access to its corresponding source code under the license terms.

This can affect proprietary Software-as-a-Service (SaaS) applications.

### 5.1 Legal Consequences

- The organization may need to provide the corresponding source code of the AGPL-covered work.
- Proprietary licensing arrangements may conflict with AGPL obligations.
- The organization must comply with applicable copyright, attribution, and license requirements.
- Legal review should be conducted before incorporating AGPL software into a commercial product.

### 5.2 Architectural Consequences

- The organization may need to reconsider how the AGPL component is integrated.
- Separate service boundaries may be considered, although separation alone does not guarantee license compatibility.
- Alternative permissively licensed libraries may be evaluated.
- The architecture should be reviewed to determine whether the integration creates a covered combined or derivative work.

## 6. SPDX Integration

The project uses the Apache License 2.0.

The following SPDX identifier was added to the JavaScript source file:

```javascript
// SPDX-License-Identifier: Apache-2.0
```

The project contains the following governance files:

- `LICENSE` – Contains the full Apache License 2.0 text.
- `NOTICE` – Contains project attribution information.
- `src/index.js` – Contains the SPDX license identifier.

The SPDX identifier helps developers and automated tools identify the license associated with the source file.

## 7. Conclusion

The license compliance audit identified 128 packages in the full dependency audit and 76 packages in the production-only audit.

MIT was the most common license in both results.

The audit demonstrates the importance of reviewing third-party licenses before incorporating dependencies into commercial software.

MIT, ISC, Apache 2.0, and BSD licenses generally permit commercial use subject to their respective conditions.

AGPL-3.0 requires additional consideration because of its network-use source-code provision.

The project also includes Apache 2.0 licensing documentation and an SPDX identifier to improve license identification and compliance documentation.

## 8. GitHub Repository

Repository URL: To be added after uploading the project to GitHub.

SPDX Verification: Pending final verification of all project source files.
