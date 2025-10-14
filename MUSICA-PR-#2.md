## PR #2 MICM config in MPAS namelist, MICM to MPAS initialization errors

### Updates to chemistry/mpas_atm_chemistry.F

```fortran
#ifdef MPAS_USE_MUSICA
        call mpas_pool_get_dimension(dimensions, 'nVertLevels', nVertLevels_ptr)
        nVertLevels = nVertLevels_ptr

        call mpas_pool_get_config(configs, 'config_micm_file', filepath_ptr)

        call musica_init(filepath_ptr, nVertLevels, error_code, error_message)

        if (error_code /= 0) then
            call mpas_log_write(error_message)
        end if
#endif
```

### **Discussion**

* _need to map MUSICA errors onto MPAS log types WARN, ERR, CRIT_

```fortran
        if (error_code /= 0) then
            if (musica_warn) then
                call mpas_log_write(error_message, messageType=MPAS_LOG_WARN)
            else if (musica_err) then
                call mpas_log_write(error_message, messageType=MPAS_LOG_ERR)
            else if (musica_crit) then
                call mpas_log_write(error_message, messageType=MPAS_LOG_CRIT)
            else
                ...
            end if
        end if
```

### Updates to chemistry/musica/mpas_musica.F

* log MICM config variables

```fortran
        micm_version = get_micm_version()

        call mpas_log_write('Initializing MUSICA chemistry package...')
        call mpas_log_write('MICM version: ' // micm_version%value_)
        call mpas_log_write('MICM number of grid cells: $i', intArgs=[number_of_grid_cells])

        micm => micm_t(trim(filename_of_micm_configuration), solver_type, error)
        if (has_error_occurred(error, error_message, error_code)) return

        state => micm%get_state(number_of_grid_cells, error)
        if (has_error_occurred(error, error_message, error_code)) return

        associate(map => state%species_ordering)
            do i_species = 1, map%size( )
                call mpas_log_write('MICM species: ' // map%name(i_species))
            end do
        end associate
```

### Updates to Registry.xml
```xml
#ifdef MPAS_USE_MUSICA
        <nml_record name="musica" in_defaults="true">
                <nml_option name="config_micm_file" type="character" default_value=""
                     units="-"
                     description="MICM configuration file name"
                     possible_values="Any valid filename"/>
        </nml_record>
#endif
```

### MUSICA block in namelist.atmosphere
```
&musica
    config_micm_file = 'chapman.yaml'
/
```

### MICM YAML config chapman.yaml

```
cat chapman.yaml
```

```
version: "1.0.0"
name: Chapman
species:
  - name: M
    is third body: true
  - name: O2
    __tracer type: CONSTANT
  - name: O
    __absolute tolerance: 1e-12
  - name: O1D
    __absolute tolerance: 1e-12
  - name: O3
    molecular weight [kg mol-1]: 0.048
    __absolute tolerance: 1e-12
    __long name: ozone
    __atoms: 3
    __do advect: true

phases:
  - name: gas
    species:
      - M
      - O
      - O2
      - O3
      - O1D
...
```

### Test logs

```
grep MICM log.atmosphere.0000.out 
```

* chapman.yaml

```
 MICM version: 3.9.0
 MICM number of grid cells: 40
 MICM species: O
 MICM species: O1D
 MICM species: O2
 MICM species: O3
```

* ts1.json

```
 MICM version: 3.9.0
 MICM number of grid cells: 40
 MICM species: ACBZO2
 MICM species: ALKNIT
 MICM species: ALKO2
 MICM species: ALKOOH
 MICM species: BCARY
 MICM species: BCARYO2VBS
 MICM species: BENZENE
 MICM species: BENZO2
 MICM species: BENZO2VBS
 MICM species: BENZOOH
 MICM species: BEPOMUC
 MICM species: BIGALD
 MICM species: BIGALD1
 MICM species: BIGALD2
 MICM species: BIGALD3
 MICM species: BIGALD4
 MICM species: BIGALK
 MICM species: BIGENE
 MICM species: BR
 MICM species: BRCL
 MICM species: BRO
 MICM species: BRONO2
 MICM species: BZALD
 MICM species: BZOO
 MICM species: BZOOH
 MICM species: C2H2
 MICM species: C2H4
 MICM species: C2H5O2
 MICM species: C2H5OH
 MICM species: C2H5OOH
 MICM species: C2H6
 MICM species: C3H6
 MICM species: C3H7O2
 MICM species: C3H7OOH
 MICM species: C3H8
 MICM species: C6H5O2
 MICM species: C6H5OOH
 MICM species: CCL4
 MICM species: CF2CLBR
 MICM species: CF3BR
 MICM species: CFC11
 MICM species: CFC113
 MICM species: CFC114
 MICM species: CFC115
 MICM species: CFC12
 MICM species: CH2BR2
 MICM species: CH2O
 MICM species: CH3BR
 MICM species: CH3CCL3
 MICM species: CH3CHO
 MICM species: CH3CL
 MICM species: CH3CN
 MICM species: CH3CO3
 MICM species: CH3COCH3
 MICM species: CH3COCHO
 MICM species: CH3COOH
 MICM species: CH3COOOH
 MICM species: CH3O2
 MICM species: CH3OH
 MICM species: CH3OOH
 MICM species: CH4
 MICM species: CHBR3
 MICM species: CL
 MICM species: CL2
 MICM species: CL2O2
 MICM species: CLO
 MICM species: CLONO2
 MICM species: CO
 MICM species: CO2
 MICM species: COF2
 MICM species: COFCL
 MICM species: CRESOL
 ...
```
