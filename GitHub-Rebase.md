```bash
>> git remote -v

origin  ssh://git@github.com/NCAR/MPAS-Model-ACOM-dev (fetch)
origin  ssh://git@github.com/NCAR/MPAS-Model-ACOM-dev (push)

# Set upstream to MPAS-Dev repo
>> git remote add upstream https://github.com/MPAS-Dev/MPAS-Model

# Check upstream repo
>> git remote -v

origin  ssh://git@github.com/NCAR/MPAS-Model-ACOM-dev (fetch)
origin  ssh://git@github.com/NCAR/MPAS-Model-ACOM-dev (push)
upstream        https://github.com/MPAS-Dev/MPAS-Model (fetch)
upstream        https://github.com/MPAS-Dev/MPAS-Model (push)

# Get latest refs
>> git fetch origin
>> git fetch upstream

# Work on PR source fork/branch
>> git checkout musica_micm_stubs

# Create a backup branch just in case
>> git branch backup/musica_micm_stubs-$(date +%Y%m%d)

# In editor, for each commit message, keep (pick),
# or change to squash (s), or remove fixup (f).
>> git rebase -i upstream/develop

Added subdirs core_atmosphere/chemistry and core_atmosphere/chemistry/musica, with Makefiles.
Modified core_atmosphere/Makefile to build chemistry source.
Added MUSICA MICM stub modules chemistry/mpas_atm_chemistry.F and chemistry/musica/mpas_musica.F.
 Author: dwfncar <fillmore@ucar.edu>
 Date: Fri Aug 22 14:35:18 2025 -0600
 6 files changed, 414 insertions(+), 10 deletions(-)
 create mode 100644 src/core_atmosphere/chemistry/Makefile
 create mode 100644 src/core_atmosphere/chemistry/mpas_atm_chemistry.F
 create mode 100644 src/core_atmosphere/chemistry/musica/Makefile
 create mode 100644 src/core_atmosphere/chemistry/musica/mpas_musica.F
Successfully rebased and updated refs/heads/musica_micm_stubs.

>> git push --force-with-lease origin musica_micm_stubs
```
