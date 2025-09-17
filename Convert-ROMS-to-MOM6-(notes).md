Created a new environment called 'regional2' containing [COSIMA's regional-mom6 package](https://github.com/COSIMA/regional-mom6) for converting the ROMS input into MOM6 format.

> Had trouble with using `conda install conda-forge::regional-mom6` because it was taking too long to resolve dependencies for a blank environment... but the `pip` installation worked for me! 
> Had to also `pip install ipykernel matplotlib mkl` in order for it to work with Jupyter notebook + so we can plot

### Topography file `topog.nc`
From the `neptune_grid.nc` file, there is already a depth variable we can use to extract the `topog.nc` file for the `INPUT` directory. All we have to do is open the file and rename some coordinates, and then it can be read by MOM6.
```
ds = xr.open_dataset("/MOM6-examples-topo/ocean_only/seamount/sigma/NEPTUNE/neptune_grid.nc")
ds = ds.rename_dims({'xi_rho':'nx','eta_rho':'ny'}) # name dimensions same as in topog.nc file
topog = ds.h.rename('depth').assign_attrs(units='meters',standard_name = "topographic depth at T-cell centers")
topog.to_netcdf("/MOM6-examples-topo/ocean_only/seamount/sigma/NEPTUNE/topog.nc")
```
After producing `topog.nc`, we must also change `MOM_input` parameters like so:
```
TOPO_CONFIG = "file"   ! Change from "seamount"
TOPO_FILE = "topog.nc" ! This might need to be manually added, since the parameter might not already exist in the default file
```
Note: for now the `topog.nc` I'm using is not a seamount but cropped (slightly sloping) because I need to modify the input files before I can run the model with the matching coordinates. Otherwise I get an MPI error because the grids are not matched. Need to consult [CEFI wiki](https://cefi-regional-mom6.readthedocs.io/en/latest/RunNWA12.html) to change `mask_table` for consistency with new grid. 

### Vertical resolution `thickness.nc`
Since we are already working in the `sigma` configuration of the seamount experiment, we only need to change the vertical resolution, which is located in `MOM_input`:
```
NK = 80 ! Number of model layers, default=20
```
We specify 80 layers to match the NEPTUNE grid. We must also specify the interface depths at model initialization via a file with variable `eta`. Again, we modify in `MOM_input`:
```
THICKNESS_CONFIG = "file"       ! Change from "seamount"
THICKNESS_FILE = 'thickness.nc' ! Need to add this parameter 
```
This setting is read by the [mom_state_initalization](https://ncar.github.io/MOM6/APIs/namespacemom__state__initialization.html) module which utilizes the [initalize_thickness_from_file()](https://ncar.github.io/MOM6/APIs/namespacemom__state__initialization.html#a847ac374f69c4777e3e49a5ebdcebf43) subroutine to parse `thickness.nc`.
 
Using the initial conditions file from NEPTUNE `neptune_init.nc`, we can translate the ROMS S-coordinate stretching curves at W-points (`Cs_w`) to an initial interface height (`eta`) for MOM6 in Python:
```
ds = xr.open_dataset("/MOM6-examples-topo/ocean_only/seamount/sigma/NEPTUNE/neptune_init.nc") # initialization in NEPTUNE
topog = xr.open_dataset("/MOM6-examples-topo/ocean_only/seamount/sigma/INPUT/topog.nc")       # topography file, generated above

eta = (topog.depth*np.abs(ds.Cs_w))   # Cs_w is normalized interface height from -1 to 0, take absolute value
eta = eta.rename({'s_w':'nz'})        # rename the coordinates
eta = eta.to_dataset(name='eta')      # name the variable, MOM6 is expecting 'eta'
eta = eta.transpose('nz','ny','nx')   # switch order of dimensions since MOM6 is expecting [nz,ny,nx]
eta.to_netcdf("/MOM6-examples-topo/ocean_only/seamount/sigma/INPUT/thickness.nc")
```
The code above produces a file `thickness.nc` with one variable `eta` and is located in the INPUT folder so it can be read by MOM6. 

> Unclear to me why there is a'WARNING from PE     0: Thickness initial conditions are inconsistent with topography in       80 places.' try to resolve but by inspection looks ok? need to compare with standard 'seamount' configuration for errors