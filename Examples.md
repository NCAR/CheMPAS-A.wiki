# Examples

Clone this wiki to obtain every listed namelist, streams file, mechanism, and
photolysis/emissions configuration:

```bash
git clone https://github.com/NCAR/CheMPAS-A.wiki.git
cd CheMPAS-A.wiki/examples
```

The examples are declarative inputs. The pages give manual staging and launch
steps, while the source and data remain independently obtainable.

The [Docker](Docker) workflow automates bounded variants of Supercell ABBA,
Supercell LNOx, and Global Chapman + NOx. It does not package the complete
example collection below.

| Case | What it exercises | Nominal run |
|---|---|---|
| [Mountain-wave ABBA](Idealized-Test-Cases#mountain-wave-and-jw-abba) | Runtime species, scalar transport, MICM reversible toy chemistry | 5 hours |
| [JW baroclinic-wave ABBA](Idealized-Test-Cases#mountain-wave-and-jw-abba) | Global transport, runtime species, restart-capable streams | 16 days |
| [Supercell lightning NOx](Idealized-Test-Cases#supercell-lightning-nox) | TUV-x `jNO2`, fixed idealized solar coordinates, lightning source | 60 seconds |
| [Global Chapman + NOx](Chemistry-Test-Cases) | Runtime chemistry tracers, spatial solar geometry, TUV-x upper extension | 24 hours |
| [Global emissions scenarios](Global-Chemistry-and-Emissions) | Prescribed upper O3, CAMS emissions, FINN emissions, attribution differences | 24 hours each |

Quick links to representative files:

- [supercell LNOx namelist](https://raw.githubusercontent.com/wiki/NCAR/CheMPAS-A/examples/idealized/supercell-lnox/namelist.atmosphere)
- [JW ABBA namelist](https://raw.githubusercontent.com/wiki/NCAR/CheMPAS-A/examples/idealized/jw-baroclinic-wave/namelist.atmosphere)
- [Chapman + NOx namelist](https://raw.githubusercontent.com/wiki/NCAR/CheMPAS-A/examples/chemistry/chapman-nox-global/namelist.atmosphere)
- [global No Surface Emissions namelist](https://raw.githubusercontent.com/wiki/NCAR/CheMPAS-A/examples/global-emissions/no-surface-emissions/namelist.atmosphere)
- [global Anthropogenic Emissions namelist](https://raw.githubusercontent.com/wiki/NCAR/CheMPAS-A/examples/global-emissions/anthropogenic/namelist.atmosphere)
- [global Anthropogenic + Fire Emissions namelist](https://raw.githubusercontent.com/wiki/NCAR/CheMPAS-A/examples/global-emissions/anthropogenic-fire/namelist.atmosphere)
- [global data manifest](https://raw.githubusercontent.com/wiki/NCAR/CheMPAS-A/examples/global-emissions/data-manifest.json)

## Interpretation boundary

ABBA is a coupling/transport mechanism. Chapman + NOx is a reduced
photochemistry test. The expanded global mechanism adds a compact
Ox-HOx-NOx-CO-CH4 system. None is a substitute for a fully evaluated chemical
mechanism and spun-up, assimilated global composition state.
