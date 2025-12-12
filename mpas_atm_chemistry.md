# chemistry/mpas_atm_chemistry.F

```fortran
! Copyright (c) 2025 The University Corporation for Atmospheric Research (UCAR).
!
! Unless noted otherwise source code is licensed under the BSD license.
! Additional copyright and license information can be found in the LICENSE file
! distributed with this code, or at https://mpas-dev.github.io/license.html .
!
!-----------------------------------------------------------------------
!  mpas_atm_chemistry
!
!> \brief Manages interactions with chemistry packages
!> \author CheMPAS-A Developers
!> \date   20 August 2025
!> \details
!>  This module manages the interactions with chemistry packages,
!>  including initialization, time-stepping, and finalization.
!>  It provides a framework for integrating various chemistry models
!>  into the CheMPAS-A system.
!
!-------------------------------------------------------------------------
module mpas_atm_chemistry

    use mpas_kind_types, only : StrKIND, RKIND

    implicit none

    private

    public :: chemistry_init, chemistry_step, chemistry_finalize

    contains

    !------------------------------------------------------------------------
    !  routine chemistry_init
    !
    !> \brief Initializes the chemistry packages
    !> \author CheMPAS-A Developers
    !> \date   20 August 2025
    !> \details
    !>  This routine initializes the chemistry packages, setting up
    !>  necessary parameters and data structures for the simulation.
    !------------------------------------------------------------------------
    subroutine chemistry_init(domain)

#ifdef MPAS_USE_MUSICA
        use mpas_musica, only: musica_init
#endif
        use mpas_log, only : mpas_log_write
        use mpas_derived_types, only: mpas_pool_type, MPAS_LOG_CRIT, domain_type, block_type
        use mpas_pool_routines, only: mpas_pool_get_config, mpas_pool_get_dimension

        type (domain_type), intent(inout) :: domain

#ifdef MPAS_USE_MUSICA
        character(len=StrKIND), pointer :: filepath_ptr
        integer                         :: error_code
        character(len=:), allocatable   :: error_message
        integer                         :: nVertLevels
        integer                         :: total_cells
        integer, pointer                :: nVertLevels_ptr, nCells_ptr
        type(mpas_pool_type), pointer   :: configs
        type(mpas_pool_type), pointer   :: dims
        type(block_type), pointer       :: block
#endif

        call mpas_log_write('Initializing chemistry packages...')

#ifdef MPAS_USE_MUSICA
        configs => domain % blocklist % configs

        call mpas_pool_get_dimension(domain % blocklist % dimensions, 'nVertLevels', nVertLevels_ptr)
        nVertLevels = nVertLevels_ptr

        total_cells = 0
        block => domain % blocklist
        do while (associated(block))
            nullify(dims)
            dims => block % dimensions
            if (associated(dims)) then
                call mpas_pool_get_dimension(dims, 'nCells', nCells_ptr)
                if (associated(nCells_ptr)) total_cells = total_cells + nCells_ptr
            end if
            block => block % next
        end do

        if (total_cells <= 0) then
            call mpas_log_write('[MUSICA Error]: total_cells computed as 0 in chemistry_init', messageType=MPAS_LOG_CRIT)
            return
        end if

        call mpas_pool_get_config(configs, 'config_micm_file', filepath_ptr)

        call musica_init(filepath_ptr, total_cells * nVertLevels, error_code, error_message)

        if (error_code /= 0) then
            call mpas_log_write(error_message, messageType=MPAS_LOG_CRIT)
        end if
#endif

    end subroutine chemistry_init


    !------------------------------------------------------------------------
    !  routine chemistry_step
    !
    !> \brief Steps the chemistry packages
    !> \author CheMPAS-A Developers
    !> \date   20 August 2025
    !> \details
    !>  This routine steps the chemistry packages, updating their state
    !>  based on the current simulation time and conditions.
    !------------------------------------------------------------------------
    subroutine chemistry_step(domain, dt)

#ifdef MPAS_USE_MUSICA
        use iso_fortran_env, only: real64
        use mpas_musica, only: musica_step
#endif
        use mpas_log, only : mpas_log_write
        use mpas_derived_types, only: MPAS_LOG_CRIT, domain_type

        type (domain_type), intent(inout) :: domain
        real (kind=RKIND), intent(in) :: dt

#ifdef MPAS_USE_MUSICA
        real(real64)                  :: time_step
        integer                       :: error_code
        character(len=:), allocatable :: error_message

        time_step = dt

        call mpas_log_write('Stepping chemistry packages...')

        call musica_step(domain, time_step, error_code, error_message)

        if (error_code /= 0) then
            call mpas_log_write(error_message, messageType=MPAS_LOG_CRIT)
        end if
#endif

    end subroutine chemistry_step


    !------------------------------------------------------------------------
    !  routine chemistry_finalize
    !
    !> \brief Finalizes the chemistry packages
    !> \author CheMPAS-A Developers
    !> \date   20 August 2025
    !> \details
    !>  This routine finalizes the chemistry packages, cleaning up
    !>  any resources and data structures used during the simulation.
    !------------------------------------------------------------------------
    subroutine chemistry_finalize()

#ifdef MPAS_USE_MUSICA
        use mpas_musica, only: musica_finalize
#endif
        use mpas_log, only : mpas_log_write

#ifdef MPAS_USE_MUSICA
        call mpas_log_write('Finalizing chemistry packages...')
        call musica_finalize()
#endif

    end subroutine chemistry_finalize

end module mpas_atm_chemistry

```
