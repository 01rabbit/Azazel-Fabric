# Fabric source distribution decision

Recorded 2026-12-05 for the forward source candidate under [Azazel #83](https://github.com/01rabbit/Azazel/issues/83).

The Fabric landing page uses its existing Markdown title. The replacement
requires no graphic, font, generated file, or external media request. Contracts,
Python package metadata, and the original [MIT grant](../LICENSE) remain the
basis for the library distribution.

## Historical scope

| Source or artifact | Disposition |
| --- | --- |
| Source archives for `v0.1.0` through `v0.4.0` | Historical references only for this audit. Their source revisions have no LICENSE file and declare the license as TBD. Keep their receipts and exclude those source bytes from new Fabric deliveries under this candidate. |
| Source archives for `v0.5.0` through `v0.10.0`, including recorded release candidates | The tracked repository MIT grant is evidence for the software carrying it. The two bundled artwork files have unresolved original rights. Keep these whole archives as historical evidence and exclude them from new candidate deliveries. |
| Exact legacy consumer wheels | Review their own hashes, wheel manifests and MIT notices. A source archive and its built wheel have different file sets. Review the consumer and build inputs separately before changing any pin. |
| Forward candidate | Source and package checks require retention of the existing MIT notice and absence of the legacy artwork. Record the exact candidate commit, archive digests and verification results before conveying new artifacts. |

The legacy artwork hashes identify the bytes excluded from forward delivery.

| Historical file | SHA-256 |
| --- | --- |
| `assets/branding/Azazel-Fabric_Banner.png` | `49071f3c4ac0ba8ea1ec2e663c397d801a086b4c15f1c492e175ba3bbf0a3021` |
| `images/Azazel-Fabric_Banner.svg` | `1d5e9b3e193bba535396ff244940129bc0bec038f0cb08348d0818ac77bcf6c3` |

Published GitHub tags and their automatically generated archives still exist
and may be downloaded separately. Their availability leaves the historical
rights question unresolved. The [archive audit](https://github.com/01rabbit/Azazel/tree/main/docs/first-light-audit/evidence/fabric-release)
records the bytes previously inspected. The existing MIT grant imposes retention
of the copyright and permission notice when copying or redistributing covered
software.

## Consumer scope

The [release compatibility record](release-compatibility.md) tracks Edge,
Gadget, Knowledge, Deception, Nexus, MIO and Boot. Edge, Knowledge, Deception
and Nexus have existing stable `v0.10.0` references. Gadget uses `v0.9.0`.
Knowledge also declares a separate experimental commit. Nexus's offline
wheelhouse pins an existing `0.10.0` wheel by hash. MIO uses contract interfaces
without a direct runtime dependency. Boot does not ship a Fabric requirement
in its current guidance scaffold.

The PNG was embedded only in this repository's landing page. The SVG had no
tracked renderer or package consumer. Development and release pipelines that
receive a complete legacy source checkout still receive its artwork. Use only
the exact reviewed forward source for new source deliveries. Any consumer
migration requires verification at the owning product's pin and delivery
boundary. This change leaves consumer pins in place.
