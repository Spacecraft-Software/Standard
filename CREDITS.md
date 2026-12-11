<!--
SPDX-FileCopyrightText: 2026 Mohamed Hammad <Mohamed.Hammad@SpacecraftSoftware.org>
SPDX-License-Identifier: CC-BY-SA-4.0
-->

# CREDITS

Third-party work that The Steelbore Standard substantially builds upon, per
§15.3. This file is the human-readable narrative counterpart to the mechanical
SPDX metadata every file in this repository carries under §4.3 — §15.2 tells
consumers who maintains Spacecraft Software, and this file tells them whose
work it stands on.

Nothing here is a dependency in the §24 sense; every entry is a specification
or published method whose *principles* were imported while the standard was
written.

## ISO/IEC/IEEE 29148:2018

*Systems and software engineering — Life cycle processes — Requirements
engineering.*

Informs **§20 — Requirements Engineering** and **§21 — Verification,
Validation & Traceability**, added in v2.00. Taken as principles: the
separation of stakeholder needs from a requirements specification; the nine
individual and five set characteristics a requirement is assessed against
(§20.4); the attribute set each requirement carries, including the
verification method chosen at authoring time; and the four admissible
verification methods of §21.1.

**No text is reproduced.** ISO/IEC/IEEE 29148:2018 is copyrighted and sold
under restrictive terms; this document is CC-BY-SA-4.0. Every clause in §20
and §21 is written in this standard's own words, and the characteristic lists
are restatements rather than quotations. Where 29148 assumes a
customer/supplier contract and a tree of deliverable documents, this standard
substitutes what a single maintainer at hobby pace can execute (§19).

Copyright ISO/IEC/IEEE. <https://www.iso.org/standard/72089.html>

## ECSS-E-ST-40C

*Space engineering: Software.* European Cooperation for Space Standardization.

Informs **§19 — Assurance Categories, Tailoring & Conformance**, **§21.4**,
**§22 — Resource Budgets & Margins**, **§25 — Baselines, Anomalies & Release
Acceptance**, and **§26 — Operations, Maintenance & Support**, added in v2.00.
Taken as principles: the criticality-category model and its graded
obligations; the recorded tailoring register that replaces an ad-hoc "not
applicable"; the staged review sequence, compressed to the three gates of
§19.4; the resource-budget and margin-band discipline of §22; the
consequence-based anomaly classification of §25; and the principle that
verification independence scales with criticality (§21.4).

**No text is reproduced.** ECSS standards are copyrighted by the European
Cooperation for Space Standardization. Where ECSS assumes an independent
verification organization, this standard obtains independence from a different
*mechanism* rather than a different person (§21.4) — the principles are
imported, the organizational structure is not.

Copyright ECSS / ESA. <https://ecss.nl/>

## Machado, Oliveira & Fernandes (2009)

Gustavo M. Machado, Manuel M. Oliveira, and Leandro A. F. Fernandes, "A
Physiologically-based Model for Simulation of Color Vision Deficiency",
*IEEE Transactions on Visualization and Computer Graphics* 15(6), 2009,
pp. 1291–1298. doi:10.1109/TVCG.2009.113.

Informs **§11.1.1 — Color-vision-deficiency siblings** and **§18.6**, added
in v2.18. Taken as method: the simulation of protan, deutan, and tritan
deficiency at a given severity as a 3×3 transform applied in linear RGB,
which the §11.1.1 gate uses at severities 1.0 and 0.6. The numeric matrices
are applied by the palette tooling as published by the authors; no text is
reproduced here.

## CIEDE2000 — CIE/ISO 11664-6, and Sharma, Wu & Dalal (2005)

*ISO/CIE 11664-6: Colorimetry — Part 6: CIEDE2000 colour-difference
formula.* Implemented following Gaurav Sharma, Wenchen Wu, and Edul N. Dalal,
"The CIEDE2000 color-difference formula: Implementation notes,
supplementary test data, and mathematical observations", *Color Research &
Application* 30(1), 2005, pp. 21–30.

Informs **§11.1.1**, added in v2.18: the color-difference metric behind its
separability rule. The threshold of 12 is this standard's own design choice
and is not taken from either source. **No text is reproduced.** ISO/CIE
11664-6 is copyrighted and sold under restrictive terms; the formula is
applied, and §11.1.1 describes it in this standard's own words.

Copyright CIE / ISO.
