# CAWFE: model and integration guide

The Coupled Atmosphere-Wildland Fire Environment model links a numerical atmospheric model with fire growth to investigate fire–weather feedbacks. Janice Coen’s 2013 technical note documents the system.

## Formulation and scientific context

CAWFE couples the Clark–Hall atmospheric model with a surface fire-spread representation. Fire heat release modifies local flow, and the resulting winds alter subsequent spread.

The 2013 technical note anchors the model profile. Earlier coupled-atmosphere research and later wildfire reconstructions supply context, while WRF-based descendants should retain their separate identities.

## Inputs and outputs

**Inputs.** Atmospheric initial/boundary conditions, nested terrain and fuel fields, fuel moisture and ignition; atmospheric and fire-grid numerical settings.

**Outputs.** Fire progression together with atmospheric flow and plume diagnostics. Preserve grid geolocation, simulation clock and the definition of burned area for perimeter extraction.

## Scope and limitations

This is a distinct system from WRF-SFIRE and WRF-Fire. Case-study reconstructions illuminate coupled mechanisms but do not establish transferable forecasting accuracy across all conditions.

Published evaluation belongs to the scenario, implementation and observations tested.
The synthetic square example in this repository checks interchange mechanics; it is
not a CAWFE simulation or a measure of predictive accuracy.

## Obtain and verify the engine

Begin with Coen’s model documentation and developer resources. Establish authorized access to the exact implementation, its build dependencies and a reference case before proposing a runnable container.

**Access and rights.** A public technical note is not an executable distribution license. Record the access and reuse terms supplied by the model custodians; do not bundle code without confirmed rights.

These are upstream setup requirements, not an automated installation supplied here.
Keep the simulator separate from the shared Python contract package. The baseline
container currently runs contract tools only.

## Burnament adapter boundary

Use `cawfe` as the `model_id` in a genuine CAWFE run manifest. Keep
`model_id: synthetic` in the shared example so that a fixture cannot be mistaken for
model evidence. Record the engine version/commit, executable checksum, complete
configuration, hardware, runtime and input provenance for real runs.

1. Prepare the native inputs described above; retain source, access method, format,
   license, required citations, units and checksums. No model data is downloaded by
   this documentation update.
2. Run a documented upstream reference case and preserve its logs before adapting
   a tournament scenario. Record numerical resolution and any configuration changes.
3. Convert the native output to cumulative burned-area polygons at the requested
   elapsed seconds. Declare CRS, no-data handling, threshold, holes and boundary
   clipping. Never substitute an intensity or probability map for burned area.
4. Validate the resulting manifest and polygons with the [shared contract](contract.md),
   then return a provenance-preserving bundle through [coordination](coordination.md).

**Current implementation:** shared validation, polygon normalization and request/return
handling exist. Native CAWFE execution and an end-to-end CAWFE adapter have not
been implemented or scientifically validated here.

The template also carried an [ELMFIRE historical importer](elmfire-import.md).
It is retained as inherited tooling and is not a native adapter for this model.

## Authoritative starting points

- [Developer model overview](https://www2.mmm.ucar.edu/people/coen/files/newpage_c.html)
- [2013 technical description](https://doi.org/10.5065/D6K64G2G)
- [Developer publications](https://www2.mmm.ucar.edu/people/coen/)

[References and citing literature](literature.md) record the seed publications and
the scope of the citation search. Sources reviewed on 2026-12-04.
