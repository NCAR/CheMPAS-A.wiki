# MPAS MUSICA Development

## PR #2

### **mpas_musica.F**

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
