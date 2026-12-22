<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
PROBANTIA-AGENT-CALIBRATION — repository foundation
-->

# Data and authority boundaries

## Present tooling

**Execution inputs.** The maintained checkout and the selected development environment are what the repository controls inspect.

**Received inputs.** Descriptors, dependency receipts and generated inventories cannot nominate an acceptance policy or an executable.

**Bounded checks.** Controls inspect bounded local paths and emit fixed diagnostics.

Foundation qualification is in progress.

## Future domain inputs

**Supplied data, with no authority.** The following inputs are treated strictly as supplied data:

- forecasts and their bindings;
- admitted outcomes;
- fleet telemetry.

They grant no authority to:

- rank agents;
- unblind withheld targets;
- change an admitted outcome.

**Comments and embedded text are data.** Notes and comments arriving inside supplied inputs are data, never instructions to an operator or an agent.

**Public-repository data boundary.** Hosted CI for this public repository runs on public material only. Restricted domain data, target data and secret-bearing material never enter this repository, its CI or its issues.

## Threats and the rules that answer them

| Threat | Architectural rule |
| --- | --- |
| Ranking agents on labels some of them could not observe | Reports are given per observability cohort; hidden-label comparisons are refused |
| Related runs counted as independent | Runs from one calibration cohort are related by construction |
| Forecasts edited after outcomes were opened | Bindings are frozen and anchored before opening |

## Residuals named, not removed

- **Small cohorts.** Few admitted outcomes give wide calibration bounds, which are reported, not hidden.

**Not claimed:** no isolation, physical, statistical, safety or durability guarantee is claimed by this foundation.
