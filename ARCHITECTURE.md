<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
PROBANTIA-AGENT-CALIBRATION — repository foundation
-->

# Architecture

## Current executable surface

The checkout contains:

- the package `probantia-agent-calibration`, whose command prints the declared design;
- repository validation tooling;
- dedicated tests;
- workflow definitions;
- native documentation.

No domain component of Probantia Agent Calibration is implemented yet. The metadata keeps domain capabilities, claims and qualified record formats empty.

## Intended data flow

1. **Bind.** Each forecast is bound to its attempt with probabilities, abstention, denominator and window.
2. **Cohort.** A rights-cleared cohort is frozen before outcomes are opened.
3. **Measure.** Calibration and reviewer independence are measured on admitted outcomes only.
4. **Report.** Reports are given per observability and calibration cohort, never as a single league table.

## Ownership

**This project owns** the planned Probantia Agent Calibration records and their boundary rules.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| admission of outcomes | Probantia Admission |
| scoring formats | Congruentia Benchmark |
| stored outcomes | Probantia Registry |
| fleet operations and telemetry | fleet assurance, outside this group |

## Interpretation

- **Calibration is not competence.** A well-calibrated agent can still be wrong often; it says so in advance.
- **No hidden ranking.** A comparison on labels that some agents could not see is refused.

Read [the documentation architecture](docs/ARCHITECTURE.md) for the planned records, domain rules and schema identifiers.
