# MPAS MUSICA Development

## PR #2

### Updates to chemistry/mpas_atm_chemistry.F


```fortran
#ifdef MPAS_USE_MUSICA
        call mpas_pool_get_config(configs, 'config_micm_file', filepath_ptr)

        call musica_init(filepath_ptr, nVertLevels, error_code, error_message)

        if (error_code /= 0) then
            call mpas_log_write(error_message)
        end if
#endif
```

### Update to chemistry/musica/mpas_musica.F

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
    config_micm_file = 'chapman.json'
/
```

### MICM JSON config chapman.json

```
cat chapman.json 
```

```
{
  "version": "1.0.0",
  "name": "Chapman",
  "species": [
    {
      "name": "M",
      "is third body": true
    },
    {
      "name": "O2",
      "__tracer type": "CONSTANT"
    },
    {
      "name": "O",
      "__absolute tolerance": 1e-12
    },
    {
      "name": "O1D",
      "__absolute tolerance": 1e-12
    },
    {
      "name": "O3",
      "molecular weight [kg mol-1]": 0.048,
      "__absolute tolerance": 1e-12,
      "__long name": "ozone",
      "__atoms": 3,
      "__do advect": true
    }
  ],
  "phases": [
    {
      "name": "gas",
      "species": [
        "M",
        "O",
        "O2",
        "O3",
        "O1D"
      ]
    }
  ]
...
```

### Test logs

```
grep MICM log.atmosphere.0000.out 
```

```
   - MICM version: 3.9.0
 MICM version: 3.9.0
 MICM number of grid cells: 40
 MICM species: O
 MICM species: O1D
 MICM species: O2
 MICM species: O3
```
