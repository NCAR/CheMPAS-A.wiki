## Test Cases

### Simple Chapman Mechanism
$$
\mathrm{O_2} + \gamma \rightarrow \mathrm{O}  + \mathrm{O}
$$
$$
\mathrm{O} + \mathrm{O_2} + \mathrm{M} \rightarrow \mathrm{O_3}  + \mathrm{M}
$$
$$
\mathrm{O_3} + \gamma \rightarrow \mathrm{O}  + \mathrm{O_2}
$$
$$
\mathrm{O} + \mathrm{O_3} \rightarrow \mathrm{O_2}  + \mathrm{O_2}
$$

### Chapman Mechanism with NOx

## MPAS MICM Chapman Chemistry Case init_atmosphere Core

### core_init_atmosphere/Registry.xml

```xml
<var name="O" array_group="passive" units="kg kg^{-1}"
    description="Atomic oxygen mixing ratio"/>

<var name="O3" array_group="passive" units="kg kg^{-1}"
    description="Ozone mixing ratio"/>
```

### namelist.init_atmosphere
```
&chemistry
    config_init_chapman = false
```

### core_init_atmosphere/mpas_init_atm_cases.F90

```fortran
   subroutine init_chem_chapman(mesh, state)

      implicit none

      type (mpas_pool_type), intent(in) :: mesh
      type (mpas_pool_type), intent(inout) :: state

      integer, pointer :: nCells
      integer, pointer :: nVertLevels

      integer, pointer :: index_O
      integer, pointer :: index_O3

      real (kind=RKIND), dimension(:,:,:), pointer :: scalars

      call mpas_log_write('Chapman chemistry case')

      call mpas_pool_get_dimension(mesh, 'nCells', nCells)
      call mpas_pool_get_dimension(mesh, 'nVertLevels', nVertLevels)

      call mpas_pool_get_array(state, 'scalars', scalars)

      call mpas_pool_get_dimension(state, 'index_O',  index_O)
      call mpas_pool_get_dimension(state, 'index_O3', index_O3)

      scalars(index_O,  1:nVertLevels, 1:nCells) = 0.0
      scalars(index_O3, 1:nVertLevels, 1:nCells) = 0.0

   end subroutine init_chem_chapman
```

## MPAS MICM Chapman Chemistry Case atmosphere Core

### chapman.yaml

```
version: "1.0.0"
name: Chapman
species:
  - name: O2
    __tracer type: CONSTANT
    __long name: molecular_oxygen
    __atoms: 2
  - name: O
    __absolute tolerance: 1e-12
    __long name: atomic_oxygen
    __atoms: 1
    __do advect: true
  - name: O3
    molecular weight [kg mol-1]: 0.048
    __absolute tolerance: 1e-12
    __long name: ozone
    __atoms: 3
    __do advect: true

phases:
  - name: gas
    species:
      - O2
      - O 
      - O3

reactions:
  - type: PHOTOLYSIS
    gas phase: gas
    reactants:
      - species name: O2
    products:
      - species name: O
        coefficient: 2
    name: oxygen_photolysis

  - type: ARRHENIUS
    gas phase: gas
    reactants:
      - species name: O
        coefficient: 1
      - species name: O2
        coefficient: 1
    products:
      - species name: O3
        coefficient: 1
    A: 1.0e-16
    name: ozone_creation

  - type: PHOTOLYSIS
    gas phase: gas
    reactants:
      - species name: O3
    products:
      - species name: O
        coefficient: 1
      - species name: O2
        coefficient: 1
    name: ozone_photolysis

  - type: ARRHENIUS
    gas phase: gas
    reactants:
      - species name: O
        coefficient: 1
      - species name: O3
        coefficient: 1
    products:
      - species name: O2
        coefficient: 2
    A: 1.5e-15
    name: ozone_destruction
```
