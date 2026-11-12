# CheMPAS-A

> **Warning**
>
> CheMPAS-A is still very much work in progress and there is no published
> description available yet. While the code is available, there are no
> guarantees that any of it works out of the box and scientific validation
> is still ongoing.

CheMPAS-A is an MPAS-Atmosphere fork with online, mechanism-configurable
chemistry. The atmosphere core couples MPAS transport and meteorology to
[MUSICA](https://github.com/NCAR/MUSICA): MICM integrates gas-phase chemistry,
TUV-x supplies photolysis rates, and MIEM applies offline emissions.

This wiki documents the CheMPAS-A 26.08 MVP release,
[`v2026.08.01`](https://github.com/NCAR/CheMPAS-A/tree/v2026.08.01). It also contains the
namelists, streams files, chemistry configurations, data contracts, and manual
staging instructions needed to reconstruct the example runs. The release also
provides a minimal [Docker](Docker) workflow for
three bounded demonstration cases; the wiki's `examples/` tree remains
declarative and contains no run automation.

## Start here

- [Read the CheMPAS-A documentation](https://chempas-a.readthedocs.io/):
  User's Guide, tutorial, and developer notes
- [Build CheMPAS-A and its pinned MUSICA dependency](Building)
- [Build and run the three-case Docker workflow](Docker)
- [Stage and launch a first run](Getting-Started)
- [Understand the coupled features and state conventions](Features-and-Architecture)
- [Look up chemistry namelist options](Configuration-Reference)
- [Choose a reconstructable example](Examples)
- [Reconstruct the global CAMS + FINN emissions experiment](Global-Chemistry-and-Emissions)
- [Acquire and verify the input data](Data-and-Provenance)

## Current feature set

- MICM mechanisms select chemistry species and reactions at run time.
- Runtime MPAS variables expose mechanism tracers, photolysis rates, converted
  tracer output, and bounded emissions diagnostics.
- Transport and restart files retain dry-air mass mixing ratio as the
  authoritative chemistry state.
- TUV-x can use MPAS columns with a static or spatially varying prescribed
  upper atmosphere.
- MIEM can combine exact-grid surface or layered inventories and publish total,
  sector, category, and layer diagnostics.
- Lightning NOx can use vertical-velocity/altitude or isotherm gating.
- Chemistry cadence, substeps, solver tolerance, failure recovery, and a
  duplicate reference solve are configurable.

## Scope

The released examples demonstrate coupling, transport, photolysis, emissions,
restart behavior, and source bookkeeping. The reduced mechanisms and idealized
initial chemistry fields are not a production atmospheric-composition setup,
an operational air-quality forecast, or a chemically assimilated analysis.

CheMPAS-A retains the rest of the MPAS repository. Refer to the
[MPAS-Atmosphere user guide](https://www2.mmm.ucar.edu/projects/mpas/site/documentation/users_guide.html)
for standard MPAS initialization, dynamics, physics, streams, and mesh topics.
