# CAWFE: research and citation context

The 2013 technical note anchors the model profile. Earlier coupled-atmosphere research and later wildfire reconstructions supply context, while WRF-based descendants should retain their separate identities.

## Reviewed starting points

- [Developer model overview](https://www2.mmm.ucar.edu/people/coen/files/newpage_c.html)
- [2013 technical description](https://doi.org/10.5065/D6K64G2G)
- [Developer publications](https://www2.mmm.ucar.edu/people/coen/)

## Seed publications

These are the explicit starting works for the network below. They include model
descriptions and selected later applications or evaluations, where listed.

- [Modeling wildland fires : A description of the Coupled Atmosphere-Wildland Fire Environment model (CAWFE)](https://doi.org/10.5065/d6k64g2g) — Janice L. Coen (2013).

## Search scope and coverage

Source review: **2026-12-04**. Metadata retrieved: **2026-12-04T18:24:07.840514+00:00**.

Discovery used model names, developer documentation and primary publication titles.
The reproducible citation search resolves the listed seeds in OpenAlex, retrieves
their indexed references, and pages through every result of `filter=cites:SEED_ID`.
Crossref DOI lookups additionally preserve deposited reference lists in the JSON.

| Seed | OpenAlex references | Crossref deposited references | Citing records captured / query total |
| --- | ---: | ---: | ---: |
| [2013 · W2169306628](https://openalex.org/W2169306628) | 28 | not indexed by Crossref | 68 / 68 |

Across these seeds: **28 distinct indexed references**,
**68 distinct indexed citing works**, and **96 directed citation edges**.

This is a **one-hop citation neighborhood**, not an exhaustive bibliography of the
model or a recursive expansion of every cited paper. Zero references means no
references were supplied by that index, not that the source has no bibliography.
OpenAlex headline citation counts may differ from its retrievable query results;
both values are retained in the snapshot. Non-DOI reports, manuals, unresolved
references and recently published works may be missing. Crossref references are
deposits and are not all resolved to OpenAlex graph nodes.

Citation links are index assertions. They do not establish that a paper used the
simulator, independently validated it, or endorsed its performance. Check the
original source and tested configuration before using a work as scientific evidence.

## Download the complete captured records

- [Indexed references (CSV)](research/references.csv)
- [Indexed citing works (CSV)](research/citing-works.csv)
- [Seeds, works, directed edges, counts and Crossref reference deposits (JSON)](research/citation-network.json)

The CSVs contain all unique OpenAlex works captured in each direction; the JSON
preserves which seed cites, or is cited by, each work. Crossref-only reference
strings appear in the JSON rather than being silently omitted or guessed.

## A sample of recent citing literature

The following is an automatically selected discovery sample of up to eight records,
ordered by publication year and title. It is not a quality ranking or a manually
verified list of model applications. The downloads retain the complete captured set.

- [WildFireGS: Physics-Based Wildfire Simulation in Large-Scale Semantics-Enriched Gaussian Splatting Forest Scenes](https://doi.org/10.48550/arxiv.2608.11100) — Nienke Driessen; Joris Rijsdijk; Sören Pirk; Wojtek Pałubicki; Dominik Ludewig Michels; Michael Weinmann (2026).
- [Towards a fit-for-purpose fire simulator ecosystem](https://doi.org/10.1186/s42408-026-00566-5) — Hamish G. Clarke; Kate A. Parkins; Erica Marshall; Alexander I. Filkov; Timothy Neale; Gabrielle Miller; Thomas Duff; C. Symon; Trent D. Penman (2026).
- [The Western United States Large Forest-Fire Stochastic Simulator (WULFFSS) 1.0: a monthly gridded forest-fire model using interpretable statistics](https://doi.org/10.5194/gmd-19-1157-2026) — A. Park Williams; Winslow D. Hansen; Caroline S. Juang; John T. Abatzoglou; Volker Christian Radeloff; Bowen Wang; Jazlynn S Hall; Jatan Buch; Gavin D. Madakumbura (2026).
- [The Community Fire Behavior model for coupled fire–atmosphere modeling: implementation in the Unified Forecast System](https://doi.org/10.5194/gmd-19-3035-2026) — Pedro A. Jiménez; Maria E. B. Frediani; Masih Eghdami; Daniel Rosen; Michael J. Kavulich; Timothy W. Juliano (2026).
- [Reply on CEC1](https://doi.org/10.5194/egusphere-2026-5430-ac1) — Ye Liu (2026).
- [Modeling of Wildland Fires and WUI Fires](https://doi.org/10.1007/978-3-031-59212-6_103) — Chris Lautenberger; Maria Theodori; Delaney Seeburger (2026).
- [Leveraging drone-based thermal imagery and artificial intelligence to advance wildland fire behavior quantification and prediction](https://doi.org/10.1071/wf25133) — Phinehas Lampman; Eric M. Rowell; Adam Krzysztof Kochanski; Jan U.H. Eitel; Jason W. Karl; Leda N. Kobziar (2026).
- [FIRE-VLM: A Vision-Language-Driven Reinforcement Learning Framework for UAV Wildfire Tracking in a Physics-Grounded Fire Digital Twin](https://doi.org/10.1109/wacvw68408.2026.00161) — Chris Webb; Mobin Habibpour; Mayamin Hamid Raha; Ali Reza Tavakkoli; Janice L. Coen; Fatemeh Afghah (2026).

## Reuse and refresh

OpenAlex supplies its metadata under [CC0](https://docs.openalex.org/additional-help/faq).
Crossref bibliographic metadata is generally reusable; deposited reference strings
may have third-party terms. Article full text, figures, simulator code and model
datasets retain their own rights. No article full text or model data is included.

The reviewed seed catalog and explicit refresh script live in the
[administration repository](https://github.com/Burnament/administration-).
See its `docs/model-catalog.md` for the command, coverage gaps and review procedure.
Refresh does not run during site builds. [Model assumptions and integration status](model.md)
remain separate from bibliographic discovery.
