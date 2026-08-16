# Global Chemistry and Emissions

This example is a three-member, one-day global experiment on the x1.40962
mesh. It demonstrates the expanded reduced mechanism, spatially varying
upper-column O3, and additive anthropogenic/fire emissions.

## Experiment

All members run from `2024-07-01_00:00:00` through
`2024-07-02_00:00:00` with a 450 s dynamics step on eight MPI ranks.

| Member | Applied surface sources | MIEM configuration |
|---|---|---|
| A | none | disabled |
| B | CAMS-GLOB-ANT anthropogenic NO, NO2, and CO | `global_mvp_cams.yaml` |
| C | member B plus FINNv2.5.1 fire NO, NO2, and CO | `global_mvp_cams_finn.yaml` |

The intended diagnostic differences are:

- `B - A`: anthropogenic contribution;
- `C - B`: fire contribution; and
- `C - A`: combined applied-source contribution.

CAMS agricultural waste burning (`awb`) is withheld from every member; FINN
alone represents open burning. FINN's provider NO and NO2 are mapped directly,
not reconstructed from `NOXasNO`. All MVP sources use surface injection.

## Published inputs

The `examples/global-emissions/` directory contains:

- concrete [member A](https://raw.githubusercontent.com/wiki/NCAR/CheMPAS-A/examples/global-emissions/A/namelist.atmosphere),
  [member B](https://raw.githubusercontent.com/wiki/NCAR/CheMPAS-A/examples/global-emissions/B/namelist.atmosphere),
  and [member C](https://raw.githubusercontent.com/wiki/NCAR/CheMPAS-A/examples/global-emissions/C/namelist.atmosphere)
  namelists;
- a shared [streams file](https://raw.githubusercontent.com/wiki/NCAR/CheMPAS-A/examples/global-emissions/streams.atmosphere)
  and a member-specific output list in each member directory;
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

Member B additionally contains:

```text
global_mvp_cams.yaml
miem_inventory.cams.nc
```

Member C additionally contains:

```text
global_mvp_cams_finn.yaml
miem_inventory.cams.nc
miem_inventory.finn.nc
```

The MIEM configurations use empty inventory directories, so inventory file
patterns resolve in the run directory.

## Launch

From each member directory:

```bash
mpiexec -n 8 ./atmosphere_model
```

Each member writes history every three hours, including both endpoints. Member
A's output list contains the scalar state and eight photolysis diagnostics.
Members B and C add total, sector, and category emissions diagnostics for NO,
NO2, and CO.

## Runtime configuration

All members use:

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

## Acceptance checks

Before comparing members:

1. Confirm all three logs report the same source revision, MUSICA revision,
   initial-condition hash, mesh fingerprint, and prescribed-O3 hash.
2. Confirm A reports MIEM disabled, B reports only the CAMS source group, and C
   reports CAMS plus FINN.
3. Confirm the inventory time ranges bracket the whole run.
4. Confirm all eight photolysis diagnostics are present and finite.
5. Confirm total emissions equal the selected sector/category sums within
   floating-point tolerance.
6. Compare members only at identical `xtime` records and in dry-air mass
   mixing ratio unless an explicitly requested `vmr_*` diagnostic is used.

## Scientific limitation

The meteorology is date-matched GFS, but the chemistry profiles are declared
idealized backgrounds rather than an assimilated or spun-up composition state.
This experiment demonstrates source attribution and coupled-process behavior;
it is not a validated global composition simulation.

See [Data and Provenance](Data-and-Provenance) for raw URLs, hashes, and the
manual preparation contract.
