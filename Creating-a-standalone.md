This short tutorial describes the main steps required to create (or update) a standalone from ICON using the scripts provided in eniac-scripts/standalones.

For this tutorial, a standalone for the nsurf_diag routine in atm_phy_echam/mo_surface_diag.f90 will be created. 

### Creating the scripts

1) Create a new directory under `standalones`. By convention, the name of the subroutine used to create the standalone is used.
```
#$> mkdir standalones/nsurf_diag
```
