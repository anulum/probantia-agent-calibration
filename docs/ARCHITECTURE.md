<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
PROBANTIA-AGENT-CALIBRATION — repository foundation
-->

# Repository architecture

## Current executable tooling

**What it contains:** the repository's metadata, source-provenance, workflow, dependency-alignment, documentation, inventory and preflight controls.

**What each control does:** it inspects its fixed, declared local scope.

**What received metadata cannot do:** select another acceptance policy or grant domain authority.

Foundation qualification is in progress.

## Intended domain boundaries

| Record | Responsibility | Required evidence |
| --- | --- | --- |
| Forecast binding | One forecast | Attempt identity, probabilities, abstention, denominator, window |
| Cohort manifest | Which attempts count | Rights per outcome projection, frozen before opening |
| Calibration report | How well forecasts matched | Cohort, denominators, unobserved outcomes |
| Playbook | A method step | Version and the cycle step it serves |
| Independence measurement | Reviewer independence | Admitted outcomes and vendor relation |

## Isolation

- **Admitted outcomes only.** Calibration never uses an outcome that admission did not accept.
- **Separate custody.** Withheld targets and fitting data are never stored here.
- **Dependencies.** A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.

## Planned record schemas

- `probantia_agent_calibration.forecast_binding.v1`
- `probantia_agent_calibration.cohort_manifest.v1`
- `probantia_agent_calibration.calibration_report.v1`
- `probantia_agent_calibration.playbook.v1`
- `probantia_agent_calibration.independence_measurement.v1`

These are planned identifiers. None of them is registered or qualified here.

Read [validation tooling](validation-tooling.md) for the executable repository interfaces.
