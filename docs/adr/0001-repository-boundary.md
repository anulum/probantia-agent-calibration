<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
PROBANTIA-AGENT-CALIBRATION — repository foundation
-->

# Decision: measure agent calibration and reviewer independence in Probantia Agent Calibration

## Context

An agent fleet that runs science must itself be measured, or its confidence becomes an unexamined input. Measuring it inside fleet operations would mix scientific calibration with operational telemetry and let the operators grade themselves.

## Decision

**What Probantia Agent Calibration owns:**

- forecast binding;
- cohort manifest;
- calibration report;
- playbook;
- independence measurement.

**What it imports:** only Probantia Admission and Congruentia Benchmark.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| admission of outcomes | Probantia Admission |
| scoring formats | Congruentia Benchmark |
| stored outcomes | Probantia Registry |
| fleet operations and telemetry | fleet assurance, outside this group |

## Consequences

**What can be qualified now:** repository governance and validation tooling, before domain code exists.

**What it cannot qualify:** unimplemented schemas, checks or records.

**Architectural consequences:**

- Calibration is a scientific measurement on admitted outcomes, read by fleet assurance as data.
- Playbooks are versioned like any other method.
- A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.
