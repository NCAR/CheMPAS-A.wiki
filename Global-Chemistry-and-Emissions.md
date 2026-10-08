# Global Chemistry and Emissions

This example is a three-scenario, one-day global experiment on the x1.40962
mesh. It demonstrates the expanded reduced mechanism, spatially varying
upper-column O3, and additive anthropogenic/fire emissions.

## Experiment

All three scenarios run from `2024-07-01_00:00:00` through
`2024-07-02_00:00:00` with a 450 s dynamics step on eight MPI ranks.

| Scenario | Directory | Applied surface sources | MIEM configuration |
|---|---|---|---|
| No Surface Emissions | `no-surface-emissions/` | none | disabled |
| Anthropogenic Emissions | `anthropogenic/` | CAMS-GLOB-ANT anthropogenic NO, NO2, and CO | `global_mvp_cams.yaml` |
| Anthropogenic + Fire Emissions | `anthropogenic-fire/` | the Anthropogenic Emissions sources plus FINNv2.5.1 fire NO, NO2, and CO | `global_mvp_cams_finn.yaml` |

The intended diagnostic differences are:

- Anthropogenic Emissions minus No Surface Emissions: anthropogenic contribution;
- Anthropogenic + Fire Emissions minus Anthropogenic Emissions: fire contribution; and
- Anthropogenic + Fire Emissions minus No Surface Emissions: combined applied-source
  contribution.

CAMS agricultural waste burning (`awb`) is withheld from every scenario; FINN
alone represents open burning. FINN's provider NO and NO2 are mapped directly,
not reconstructed from `NOXasNO`. All MVP sources use surface injection.

## Published inputs

The `examples/global-emissions/` directory contains:

- concrete [No Surface Emissions](https://raw.githubusercontent.com/wiki/NCAR/CheMPAS-A/examples/global-emissions/no-surface-emissions/namelist.atmosphere),
  [Anthropogenic Emissions](https://raw.githubusercontent.com/wiki/NCAR/CheMPAS-A/examples/global-emissions/anthropogenic/namelist.atmosphere),
  and [Anthropogenic + Fire Emissions](https://raw.githubusercontent.com/wiki/NCAR/CheMPAS-A/examples/global-emissions/anthropogenic-fire/namelist.atmosphere)
  namelists;
- a shared [streams file](https://raw.githubusercontent.com/wiki/NCAR/CheMPAS-A/examples/global-emissions/streams.atmosphere)
  and a scenario-specific output list in each scenario directory;
- the [expanded MICM mechanism](https://raw.githubusercontent.com/wiki/NCAR/CheMPAS-A/examples/global-emissions/global_cams_tropo_ch4nox.yaml);
- the [TUV-x configuration](https://raw.githubusercontent.com/wiki/NCAR/CheMPAS-A/examples/global-emissions/tuvx_tropo.json);
- the [CAMS-only](https://raw.githubusercontent.com/wiki/NCAR/CheMPAS-A/examples/global-emissions/global_mvp_cams.yaml)
  and [CAMS+FINN](https://raw.githubusercontent.com/wiki/NCAR/CheMPAS-A/examples/global-emissions/global_mvp_cams_finn.yaml)
  MIEM configurations;
- WPS, init-atmosphere, and stream inputs for preparing the meteorology; and
- the exact [data manifest](https://raw.githubusercontent.com/wiki/NCAR/CheMPAS-A/examples/global-emissions/data-manifest.json).

## Common run-directory layout

Create a separate directory for A, B, and C. Every directory contains:

```text
atmosphere_model
LANDUSE.TBL
namelist.atmosphere
streams.atmosphere
stream_list.atmosphere.output
global_cams_tropo_ch4nox.yaml
tuvx_tropo.json
data/
prescribed-o3.nc
x1.40962.global-miem.init.nc
x1.40962.graph.info.part.8
```

Stage the expanded chemistry initial condition under the exact alias
`x1.40962.global-miem.init.nc`. Stage the exact-grid monthly upper-O3
package as `prescribed-o3.nc`. Link `data/` to the TUV-x data from the
pinned MUSICA source.

The Anthropogenic Emissions directory additionally contains:

```text
global_mvp_cams.yaml
miem_inventory.cams.nc
```

The Anthropogenic + Fire Emissions directory additionally contains:

```text
global_mvp_cams_finn.yaml
miem_inventory.cams.nc
miem_inventory.finn.nc
```

The MIEM configurations use empty inventory directories, so inventory file
patterns resolve in the run directory.

## Launch

From each scenario directory:

```bash
mpiexec -n 8 ./atmosphere_model
```

Each scenario writes history every three hours, including both endpoints. The
No Surface Emissions output list contains the scalar state and eight photolysis
diagnostics. The two emissions scenarios add total, sector, and category
emissions diagnostics for NO, NO2, and CO.

## Runtime configuration

All scenarios use:

- the expanded Ox-HOx-NOx-CO-CH4 mechanism;
- chemistry and TUV-x every model step;
- MICM relative tolerance `1.0e-15`;
- no duplicate reference solve;
- no lightning NOx;
- cell-local solar coordinates;
- `spatial_climatology` upper-column mode; and
- a cyclic 2024 MERRA-2 monthly O3 package over 45-100 km.

The chemistry initial state contains `qO2`, `qO`, `qO1D`, `qO3`,
`qOH`, `qHO2`, `qH2O2`, `qNO`, `qNO2`, `qHNO3`, `qCO`,
`qCH4`, `qCH3O2`, `qCH3OOH`, and `qCH2O`. Water vapor remains the
host `qv` field, and `M` remains a host-computed third body.

## Relationship to Super-Fast Chemistry

The expanded CheMPAS-A mechanism is a bespoke reduced mechanism, not an
implementation of Super-Fast. It shares the compact background
CH4-CO-HOx-NOx-O3 oxidation core described by
[Brown-Steiner et al. (2018)](https://doi.org/10.5194/gmd-11-4155-2018),
but makes different choices about odd oxygen, precursor chemistry, and
reservoir removal. The reaction counts below exclude CheMPAS-A's three
host-supplied emission-rate processes.

| Feature | CheMPAS-A Expanded Mechanism | Super-Fast |
|---|---|---|
| Size | 17 declared species, including third-body `M` and host-bound H2O; 15 transported tracers | 15 chemical tracers |
| Reactions | 8 photolysis and 20 gas-phase reactions | 6 photolysis and 24 gas-phase reactions |
| Methane state | Transported and chemically consumed; this example has no CH4 emission entry point | Fixed in the 15-tracer CESM configuration evaluated by Brown-Steiner et al. |
| Odd oxygen | Explicit O(3P), O(1D), O3 formation, quenching, and loss | O and O(1D) intermediates are collapsed into final products |
| Carbon precursors | CH4-CO chemistry only | CH4-CO chemistry plus one highly parameterized isoprene tracer |
| Sulfur | Not represented | DMS, SO2, and sulfate chemistry |
| Nitrogen reservoir | Gas-phase OH + NO2 forms HNO3; HNO3 photolyzes | Gas-phase HNO3 formation plus a heterogeneous NO2 conversion |
| Source interface | MICM emission rates for NO, NO2, and CO supplied by MIEM | CAM external forcing for NO, NO2, CO, SO2, and sulfate |
| Deposition | Not included in this example | The evaluated CESM simulations applied ozone dry deposition separately from the mechanism |

The two mechanisms share fifteen gas-phase reaction pathways, including
the CH4 -> CH3O2 -> CH2O -> CO chain and the central O3, HOx, and NOx cycles.
CheMPAS-A adds five explicit odd-oxygen reactions: O + O2 + M, O(1D)
quenching, O(1D) + H2O, O + O3, and NO2 + O. Super-Fast instead spends its
additional chemical scope on the CH3O2 self-reaction, heterogeneous NO2
conversion, sulfur chemistry, and two isoprene oxidation pathways. Some
Super-Fast pathways are implemented as multiple solver reactions, so literal
input-file line counts differ from the published conceptual count. CheMPAS-A
also separates O3 photolysis into O(1D) and O(3P) channels and adds HNO3
photolysis.

The shared rates are generally identical or close, but the mechanisms are not
rate-for-rate copies. In particular:

- CheMPAS-A keeps only the bimolecular part of HO2 + HO2 and omits its
  pressure- and water-vapor-dependent enhancement. This tends to reduce H2O2
  production in moist lower-tropospheric air.
- CheMPAS-A omits CH3O2 + CH3O2. The omission is small for NOx mixing ratios
  near 1 ppbv, but becomes more important in remote low-NOx air.
- The HO2 + NO coefficients differ slightly, and CheMPAS-A uses a simpler
  pressure correction for OH + CO than the two-channel Super-Fast expression.
- Both retain the pressure-dependent OH + NO2 + M -> HNO3 association, while
  CheMPAS-A additionally permits HNO3 photolytic recycling.

These choices give CheMPAS-A more explicit photolysis and odd-oxygen
diagnostics, but a narrower environmental scope. It does not represent
biogenic VOC chemistry, sulfur aerosol, PAN, nighttime NO3/N2O5 chemistry,
halogens, or a complete stratospheric mechanism. With no deposition in this
example, total reactive nitrogen is conserved apart from applied sources, so
reactive nitrogen remains within NO, NO2, and HNO3. In contrast, Super-Fast's
parameterized H2O + NO2 reaction returns only 0.5 HNO3 to the tracked
mechanism; its other nitrogen-containing product is not represented.

The multi-decadal CESM evaluation reported by Brown-Steiner et al. applies to
Super-Fast itself and cannot be treated as validation of this CheMPAS-A
mechanism. It is an appropriate citation for the compact methane-oxidation
precedent; the exact CheMPAS-A formulation is defined by the
[published mechanism](https://raw.githubusercontent.com/wiki/NCAR/CheMPAS-A/examples/global-emissions/global_cams_tropo_ch4nox.yaml).
The exact evaluated input is available in the
[Brown-Steiner et al. data archive](https://dspace.mit.edu/server/api/core/bitstreams/8221e661-a915-4085-bcd3-1e54bd9012a8/content),
and the complete reaction comparison is in the
[Brown-Steiner et al. supplement](https://doi.org/10.5194/gmd-11-4155-2018-supplement).

## Consistency checks

Before comparing scenarios:

1. Confirm all three logs report the same source revision (the
   `git describe` line) and MICM version and name the same prescribed-O3
   package. The two emissions scenarios also log the inventory mesh
   fingerprint.
2. Confirm No Surface Emissions reports MIEM disabled, and that the emissions
   scenarios list the expected species and sector/category diagnostics:
   CAMS only for Anthropogenic Emissions, CAMS plus FINN for
   Anthropogenic + Fire Emissions.
3. Confirm the inventory time ranges bracket the whole run.
4. Confirm all eight photolysis diagnostics are present and finite.
5. Confirm total emissions equal the selected sector/category sums within
   floating-point tolerance.
6. Compare scenarios only at identical `xtime` records and in dry-air mass
   mixing ratio unless an explicitly requested `vmr_*` diagnostic is used.

## Scientific limitation

The meteorology is date-matched GFS, but the chemistry profiles are declared
idealized backgrounds rather than an assimilated or spun-up composition state.
All three scenarios also run with `config_physics_suite = 'none'`: there is no
boundary-layer mixing, convection, or cloud, so TUV-x runs clear-sky and
surface emissions are carried upward only by resolved motion.
This experiment demonstrates source attribution and coupled-process behavior;
it is not a validated global composition simulation.

See [Data and Provenance](Data-and-Provenance) for raw URLs, hashes, and the
manual preparation contract.
