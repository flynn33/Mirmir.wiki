# Legal, Licensing, and Notices

Mirmir contains ASH Model material governed by a specific bundled license. The repository does not currently provide a general root license that can be assumed to cover the entire project.

> This page summarizes repository facts for maintainers and users. It is not legal advice and does not replace the controlling license text.

## Controlling ASH notice

The application bundles:

<code>Mirmir/Resources/Legal/ASH-Model-LICENSE.txt</code>

The notice is titled **ASH Model License** and states:

- copyright © 2025–2026 James Daley;
- all rights reserved;
- limited permitted educational and individual non-commercial uses;
- a commercial-use restriction;
- notice-retention and academic-citation conditions;
- an “as is” warranty disclaimer and limitation of liability.

The About screen links to this bundled file as **ASH Model Acknowledgments**.

## Permitted uses described by the ASH license

The bundled license permits free use in two categories, subject to its conditions:

1. **Educational use** — academic study, classroom instruction, coursework, and teaching at an educational institution.
2. **Individual experimentation** — personal, non-commercial research and experimentation by individuals.

Modifications and derivative works are permitted only within the scope of those permitted uses. The notice and copyright text must remain with copies or substantial portions.

Do not generalize these permissions beyond the exact language of the bundled license.

## Restricted and separately licensed uses

The license prohibits all other uses without prior written permission from the copyright holder. Its examples include:

- commercial use of any kind;
- use within or on behalf of a commercial organization;
- incorporation into commercial products or services;
- commercial redistribution;
- use in production or operational systems;
- non-educational use by government agencies.

Commercial use requires a separate commercial license. The bundled notice directs licensing inquiries to GitHub Issues at the official ASH repository.

The presence of source code in a public repository, the ability to compile it, or a downloadable application artifact does not erase these restrictions.

## Required academic citation

The bundled license requires academic citation for any use or derivative work:

> Daley, J. (2026). “Adinkra-Stabilized Hypercube Model (ASH Model): Canonical Computational Specification and Reference Implementation,” version 1.1.0.

When citation formatting must follow a journal or institution style, preserve the author, year, title, and version while adapting punctuation and container details as required.

## Distribution checklist

Before distributing any application or source bundle containing ASH material:

- include the ASH copyright and license notice;
- confirm the bundled <code>ASH-Model-LICENSE.txt</code> is present in the final application resources;
- preserve required attribution and citation;
- determine whether the intended use is educational, individual non-commercial experimentation, or separately licensed;
- obtain written permission/commercial terms when the intended use falls outside the permitted categories;
- verify that the final application includes `ASH-Model-LICENSE.txt` and every other resource explicitly admitted to the active target; review model manifests separately only for source distributions in which they are intentionally included;
- review any third-party framework or asset obligations introduced after this snapshot;
- keep evidence of the source revision, notice text, and license authorization used for the distribution.

The Xcode build completing successfully is not a license grant.

## Product and publisher identification

The application’s Info.plist states:

**Copyright © 2026 Raven Forge Software. All rights reserved.**

The About screen identifies Mirmir as published under the Raven Forge Software brand and developed by James Daley. That product identification coexists with the ASH Model license; it does not replace its terms.

The application currently identifies itself as version **1.2.0**, build **2**. A version number identifies a build line, not a licensing regime.

## Apple frameworks and services

Mirmir can use Apple technologies including AVFoundation, VideoToolbox, Metal, MetalFX, Metal Performance Shaders, Core Image, and Accelerate/vImage. Some methods may require Apple-managed model acquisition.

References to Apple products and APIs describe technical compatibility. They do not imply that Apple endorses Mirmir, the ASH Model, or Raven Forge Software. Distributors remain responsible for applicable Apple developer agreements, platform terms, trademark rules, signing, notarization, and distribution-channel requirements.

The Apple-managed model download is not an ASH asset and should not be described as if Mirmir redistributes that model itself.

## P05/P06 status is not a license status

Technical configuration labels and legal permissions answer different questions:

- **P05 development preview** describes the current deterministic CPU/Metal spatial configuration.
- **P06 release lock** would describe a different technical qualification/artifact state.
- **ASH Model License** governs permitted legal use.

A component can be deterministic yet development-only. It can be technically reproducible yet legally restricted. Conversely, obtaining commercial permission would not convert a P05 preview into a P06 release-locked implementation.

The deterministic Metal route builds a P05 serialized ABI in memory. It must not be marketed as P06 release-locked, and its legal use still depends on the controlling license.

## Repository-wide gaps and boundaries

As of 2026-08-02, the repository root does **not** contain:

- <code>LICENSE</code> or <code>LICENSE.md</code>;
- <code>NOTICE</code> or <code>NOTICE.md</code>;
- <code>PRIVACY</code> or <code>PRIVACY.md</code>;
- <code>SECURITY</code> or <code>SECURITY.md</code>.

Consequences:

- do not assume a common open-source license applies to the whole repository;
- do not infer unrestricted redistribution rights from the absence of a root license;
- do not claim that a general privacy policy or vulnerability-disclosure process exists;
- do not treat this wiki summary as a substitute for those governance documents.

If maintainers add root policies later, they should explicitly explain their relationship to separately governed ASH material. A general project license must not accidentally contradict or obscure the ASH commercial restriction.

## Assets and screenshots

Mirmir includes branded application artwork and wiki screenshots. The repository does not currently include a separate root asset license. Reuse outside the project should therefore not be assumed to be permitted merely because an image is visible in the repository or wiki.

When preparing press, documentation, or redistribution material, confirm authorization for:

- the Mirmir application icon and brand lockups;
- Raven Forge Software names and marks;
- screenshots containing the product UI;
- ASH names, diagrams, manifests, and reference artifacts;
- any sample media not generated by tests.

## Notices in the application

The current user-facing notice surface includes:

- Info.plist copyright text;
- the About Mirmir publisher/developer identification;
- a link to the bundled ASH Model acknowledgments/license;
- links to the ASH website and reference repository;
- version and build display.

Release verification should inspect the built application bundle, not only source paths, to confirm the notice file is actually copied.

## Questions maintainers should resolve before release

1. Is the intended distribution and use permitted by the ASH license or a separate written license?
2. Does the final bundle contain the exact controlling notice?
3. Are all user-facing ASH technical claims accurate—especially P05 development status, nil temporal inputs on CPU, and the lack of CPU/Metal parity?
4. Are product, artwork, sample-media, and third-party obligations documented?
5. Have signing, notarization, export, and distribution-channel terms been satisfied?
6. Should root LICENSE, NOTICE, PRIVACY, and SECURITY documents be added before public distribution?
7. Are the release artifact, source revision, version/build, and notices archived together?

## Source map

- [Mirmir/Resources/Legal/ASH-Model-LICENSE.txt](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Resources/Legal/ASH-Model-LICENSE.txt)
- [Mirmir/Info.plist](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/Info.plist)
- [Mirmir/App/MirmirWorkspaceRootView.swift](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/Mirmir/App/MirmirWorkspaceRootView.swift)
- [README.md](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/README.md)
- [VERSION](https://github.com/flynn33/Mirmir/blob/e4beb6a4325de0577f301581e19709b2c88f9c7e/VERSION)

See [Security and Privacy](Security-and-Privacy), [Versioning and Release Workflow](Versioning-and-Release-Workflow), and the [Glossary](Glossary).
