# Sources, Provenance and Epistemic Status

Power Dynamics separates where a claim came from, how mature it is, and what kind of claim it is. The framework should never silently turn a legacy proposal into current doctrine or an analytical reconstruction into a source quotation.


## Source layer

The supplied corpus is the repository's primary evidence base.

Source IDs are stable provenance references. S01–S28 identify the supplied corpus; S29–S30 record architect-confirmed design notes created during repository development. They identify provenance, not endorsement or current status.

The repo distinguishes:

- **FOUNDATIONAL / CURRENT-CORE** source material;
- **CURRENT-EXPERIMENTAL** designs;
- **ANALYTICAL** thesis drafts and reconstructions;
- **LEGACY-PROPOSAL** material preserved for genealogy and stress testing.

The source corpus contains real internal tensions. These should not be silently reconciled.


## Epistemic rules

1. Preserve source terminology when summarizing a source.
2. Label reconstructions and new concepts explicitly.
3. Do not silently convert legacy proposals into current principles.
4. Preserve disagreements among current documents.
5. Treat technical claims about current implementation as provisional unless supported by direct specifications or code.
6. Avoid treating analytical thesis drafts as canonical technical specifications.
7. Do not infer perfect measurement of competence, ethics, credibility, legitimacy, or truth from the presence of a scoring mechanism.
8. Use source IDs for provenance and technical evidence for implementation claims.


## Source status

`CURRENT-CORE` and `CURRENT-EXPERIMENTAL` describe recent design direction. `LEGACY-PROPOSAL` identifies earlier proposals retained for historical and stress-test value. `ANALYTICAL-RECONSTRUCTION` identifies synthesis rather than primary architecture.

Status is not truth ranking. A legacy proposal can still expose a useful mechanism, and a recent analytical document is not automatically a canonical technical specification.

See [Corpus Map](Corpus-Map) for per-source classification.


> **Canonical repo source:** `sources/README.md`, `sources/epistemic-rules.md`, `sources/source-status.md`

---

[Home](Home) · [Power Show](Power-Show) · [Glossary](Glossary)

## Architect-confirmed design

Some current design intentions are explicitly confirmed during repository development but are not yet represented by a canonical specification in the supplied corpus. The repo labels these `USER-CONFIRMED-DESIGN` rather than silently presenting them as source-derived or implemented facts. Koali ownership decoupling and the recognition / coordination design notes are currently in this category.


## v6 maturity notes

- The **Power Surface**, cross-domain conversion model, and routing model are analytical reconstructions built from the corpus and current design discussion.
- **KingCoin** remains `LEGACY-PROPOSAL`: analytically useful for monetary / political / administrative stacking, but not current kOA doctrine.
- **Koali ownership decoupling / plural distributions** remain architect-confirmed design direction until current technical specifications demonstrate the intended portability, policy identity, interoperability, and independent operation.
- Domain profiles in this wiki are reader-facing analytical syntheses. They should not be read as implementation claims.
