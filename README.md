<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
PROBANTIA-AGENT-CALIBRATION — repository foundation
-->

<p align="center">
  <img src="docs/assets/probantia_agent_calibration_header.png" width="1280" alt="Probantia Agent Calibration — agent calibration on admitted outcomes">
</p>

# Probantia Agent Calibration

[![Repository correctness](https://github.com/anulum/probantia-agent-calibration/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anulum/probantia-agent-calibration/actions/workflows/ci.yml)
[![Documentation](https://github.com/anulum/probantia-agent-calibration/actions/workflows/docs.yml/badge.svg?branch=main)](https://github.com/anulum/probantia-agent-calibration/actions/workflows/docs.yml)
[![Coverage](https://codecov.io/gh/anulum/probantia-agent-calibration/graph/badge.svg)](https://codecov.io/gh/anulum/probantia-agent-calibration)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/anulum)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-anulum-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/anulum)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](LICENSE)
[![REUSE status](https://api.reuse.software/badge/github.com/anulum/probantia-agent-calibration)](https://api.reuse.software/info/github.com/anulum/probantia-agent-calibration)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/17493/badge)](https://www.bestpractices.dev/projects/17493)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/anulum/probantia-agent-calibration/badge)](https://scorecard.dev/viewer/?uri=github.com/anulum/probantia-agent-calibration)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24905891.svg)](https://doi.org/10.5281/zenodo.24905891)

Probantia Agent Calibration is being built to measure the agent fleet itself as a scientific instrument: do the agents' stated probabilities and predictions match the outcomes that admission later accepts, and how independent are reviewers from different vendors in practice? It covers:

- binding every forecast probability, abstention, denominator and outcome window to its attempt;
- rights-cleared cohort manifests;
- calibration reports by observability and shared calibration cohort;
- the scientific-method playbooks the agents follow;
- measured reviewer independence.

Probantia Agent Calibration is part of the **Scientific Discovery and Experimentation** group (SCIENTIFIC-DISCOVERY-AND-EXPERIMENTATION). The [group and project map](https://github.com/anulum/probantia/blob/main/docs/ecosystem.md) shows the group's seven repositories, their dependencies and where this repository sits.

**What this checkout holds:** the package `probantia-agent-calibration`, which prints the declared design and implements none of it, with the repository's validation tooling and documentation. Full foundation qualification is in progress.

There is no calibrate, measure or rank command, no registered record format, and no calibration round, cohort or playbook.

**What does not exist yet:**

- a forecast binding or cohort manifest;
- a calibration report or independence measurement;
- a playbook;
- a registered record schema;
- any calibration round.

## Boundary

**What this project owns:**

| Record | Scope |
|---|---|
| Forecast binding | A forecast's probabilities, predeclared abstention, denominator and outcome window, bound to its attempt |
| Cohort manifest | A rights-cleared set of attempts and their permitted outcome projections |
| Calibration report | Calibration by observability and shared calibration cohort, with related runs counted as related |
| Playbook | A versioned scientific-method procedure for one step of the cycle |
| Independence measurement | How often reviewers from different vendors agree and disagree, measured on admitted outcomes |

**Static imports allowed by the design, none of them made yet:** only Probantia Admission and Congruentia Benchmark. A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.

**Records read without importing their code:**

| Source | Records consumed |
|---|---|
| Probantia Registry | admitted outcomes by digest |
| Fleet telemetry | read-only operational data, owned outside this group |

**Planned downstream:** fleet assurance reads its results by digest.

**Explicit non-claims and operating boundaries:**

- Agents are never ranked on hidden or missing labels.
- Runs from one calibration cohort are related and are counted as such.
- Withheld targets and fitting data stay under separate custody.

## Current tooling

Repository controls inspect:

- metadata and source attribution;
- workflows and dependency alignment;
- native documentation and repository inventory;
- preflight orchestration.

Metadata declares architecture-only maturity with empty implemented domain capability and claim inventories.

- Use the exact environment in [Contributing](CONTRIBUTING.md).
- Full CI and preflight belong in CI or in an explicitly admitted pre-push environment.
- See [Validation](VALIDATION.md) for the maintained validation scope.

## Intended evidence

Every calibration round will be frozen before outcomes are opened, and every report will state its cohort, denominators and the outcomes it could not observe.

None of the planned record schemas is registered or qualified by this foundation.

## Documentation and support

The [documentation](https://anulum.github.io/probantia-agent-calibration/) has a tutorial, the command reference and the validation tooling. Read also [Architecture](ARCHITECTURE.md), [support](SUPPORT.md), [security reporting](SECURITY.md) and [citation metadata](CITATION.cff). Each release is archived on Zenodo. The DOI badge links the concept DOI, which always resolves to the newest archived release.

**Not claimed:**

- a hosted service or a package on PyPI;
- a calibration result, an agent ranking or an independence figure.

## Licence

Source is licensed under [AGPL-3.0-or-later](LICENSE). A commercial licence is available through the contact in [NOTICE](NOTICE.md).

<p align="center">
  <a href="https://www.anulum.li">
    <img src="docs/assets/protoscience_logo.png" height="44" alt="PROTOSCIENCE">
  </a>
  <br><br>
  <a href="https://www.anulum.li">
    <img src="docs/assets/brand/anulum_aaa_transparent.png" height="70" alt="ANULUM">
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.anulum.li">
    <img src="docs/assets/fortis_studio_logo.jpg" height="70" alt="Fortis Studio">
  </a>
  <br>
  <em>Developed by <a href="https://www.anulum.li">ANULUM</a> / Fortis Studio under PROTOSCIENCE</em>
</p>

## Text and data mining reservation

The rightsholder, Miroslav Šotek (ANULUM), expressly reserves the use of the
works in this repository for text and data mining, including the collection of
this content for, and its use in, training, fine-tuning or evaluating machine
learning and artificial intelligence models, in accordance with Article 4(3) of
Directive (EU) 2019/790 and the national provisions transposing it.

No permission for such use has been granted beyond what the licence in
`LICENSE` grants. This reservation does not change that licence: uses the
licence permits remain permitted on its terms, including its attribution and
share-alike conditions.

Reservation made on 2026-12-03. Requests for permission: contact the
rightsholder through the contact listed in this repository.
