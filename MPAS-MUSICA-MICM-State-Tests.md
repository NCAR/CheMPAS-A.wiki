# TODO: Bidirectional MICM-MPAS State Coupling

## Implementation Status

### Completed

- [x] **Add `MICM_from_chemistry` to `mpas_musica.F`**
  - Added molar mass constants (M_AB, M_A, M_B, M_AIR)
  - Implemented unit conversion: q [kg/kg] -> C [mol/m³]
  - Set MICM state conditions (temperature, pressure, air_density)
  - Set MICM state concentrations using strided array access
  - File: `src/core_atmosphere/chemistry/musica/mpas_musica.F`

- [x] **Add `MICM_to_chemistry` to `mpas_musica.F`**
  - Implemented unit conversion: C [mol/m³] -> q [kg/kg]
  - Read MICM state concentrations using strided array access
  - Update MPAS scalars array
  - File: `src/core_atmosphere/chemistry/musica/mpas_musica.F`

- [x] **Add `chemistry_from_MPAS` to `mpas_atm_chemistry.F`**
  - Extract scalars, rho_zz, zz, theta_m, exner from MPAS pools
  - Calculate rho_air and temperature
  - Call `MICM_from_chemistry()`
  - File: `src/core_atmosphere/chemistry/mpas_atm_chemistry.F`

- [x] **Add `chemistry_to_MPAS` to `mpas_atm_chemistry.F`**
  - Extract scalars and rho_air from MPAS pools
  - Call `MICM_to_chemistry()`
  - File: `src/core_atmosphere/chemistry/mpas_atm_chemistry.F`

- [x] **Modify `chemistry_step` signature and implementation**
  - New signature: `chemistry_step(dt, mesh, state, diag, dimensions, time_lev)`
  - Orchestrates: `chemistry_from_MPAS` -> `musica_step` -> `chemistry_to_MPAS`
  - File: `src/core_atmosphere/chemistry/mpas_atm_chemistry.F`

- [x] **Update call site in `mpas_atm_core.F`**
  - Added local declarations for block_chem, mesh_chem, state_chem, diag_chem, time_lev_chem
  - Added `use mpas_pool_routines`
  - Implemented block loop to extract pools and call `chemistry_step`
  - File: `src/core_atmosphere/mpas_atm_core.F`

- [x] **Build succeeds**
  - `make-mpas` completes with exit code 0
  - `atmosphere_model` executable created

### Testing (Completed)

- [x] **Run supercell test case**
  - Command: `$HOME/bin/run-mpas`
  - Result: Model runs without errors (0 error messages in log)

- [x] **Verify ABBA chemistry evolution**
  - Chemistry evolves correctly over timesteps
  - AB decomposes, A and B produced in equal amounts

- [x] **Inspect output with NCO tools**
  - Command: `ncks -d nCells,0 -d nVertLevels,0 -v qAB,qA,qB output.nc`
  - Results at single point over 3 timesteps:
    - Time 0: qAB=1.000, qA=0.000, qB=0.000 (initial)
    - Time 1: qAB=0.783, qA=0.109, qB=0.109 (reacting)
    - Time 2: qAB=0.787, qA=0.106, qB=0.106 (equilibrating)

- [x] **Add dual MICM state for advection diagnostics**
  - Added `state_ref` for uncoupled reference state (chemistry-only)
  - Added `musica_step_ref()` to solve reference state independently
  - Added `log_column_comparison()` to log coupled vs reference at probe cell
  - Added `copy_state_to_ref()` to sync initial conditions on first timestep
  - Probe cell at nCells/2 logs comparison at levels 1, 11, 21, 31
  - Test results: identical initial conditions, ~0.003% divergence from unit conversion round-trips
  - File: `src/core_atmosphere/chemistry/musica/mpas_musica.F`

- [x] **Add diagnostic logging in coupling routines**
  - Probe cell logging in `MICM_from_chemistry` and `MICM_to_chemistry`
  - Column comparison logging via `log_column_comparison()`
  - First-timestep sync confirmation message
  - File: `src/core_atmosphere/chemistry/mpas_atm_chemistry.F`

### Not Yet Implemented

- [ ] **Error handling improvements**
  - Check for negative concentrations
  - Validate species indices before use

- [ ] **Performance optimization**
  - Currently uses column-by-column processing
  - Consider vectorized approaches for production

### Future Work (Blocked on MPAS Runtime Variables)

- [ ] **Extension to additional species**
  - Currently limited to ABBA test species (qAB, qA, qB)
  - Full tracer mappings for production chemistry mechanisms will come later
  - **Blocked on**: MPAS runtime variables feature (not yet ready)

- [ ] **Dynamic tracer registration**
  - MICM will use MPAS runtime variables to dynamically register species as tracers
  - Will eliminate need for compile-time Registry.xml entries
  - Will remove need for `check_registry_tracer_consistency()` placeholder

- [ ] **Arbitrary chemistry mechanism support**
  - Once runtime variables available, any MICM mechanism can be used
  - Species list read from YAML at runtime, registered dynamically in MPAS

## Files Modified

| File | Status | Description |
|------|--------|-------------|
| `src/core_atmosphere/chemistry/musica/mpas_musica.F` | Modified | Added MICM_from_chemistry, MICM_to_chemistry, molar mass constants, state_ref, musica_step_ref, log_column_comparison, copy_state_to_ref |
| `src/core_atmosphere/chemistry/mpas_atm_chemistry.F` | Modified | Added chemistry_from_MPAS, chemistry_to_MPAS, modified chemistry_step with dual solver and first-call sync |
| `src/core_atmosphere/mpas_atm_core.F` | Modified | Updated chemistry_step call with pool arguments |

## Build and Test Commands

```bash
# Build
make-mpas
# or: make -j4 gnu CORE=atmosphere MUSICA=true AUTOCLEAN=true

# Run test
$HOME/bin/run-mpas

# Inspect output
ncks -v qAB,qA,qB ~/MPAS/supercell/output.nc
ncdump -v qAB ~/MPAS/supercell/output.nc | head -50

# Check log
tail -100 ~/MPAS/supercell/log.atmosphere.0000.out
```
