Created a new environment called 'regional2' containing [COSIMA's regional-mom6 package](https://github.com/COSIMA/regional-mom6) for converting the ROMS input into MOM6 format.

> Had trouble with using `conda install conda-forge::regional-mom6` because it was taking too long to resolve dependencies for a blank environment... but the `pip` installation worked for me! 
> Had to also `pip install ipykernel matplotlib mkl` in order for it to work with Jupyter notebook + so we can plot

I ran the seamount experiment previously to give me the `ocean_geometry.nc` and `Initial_state.nc` files that are useful for comparing the format with the modified inputs. 

## Grid setup
### Topography file `topog.nc`
From the `neptune_grid.nc` file, there is already a depth variable `h` that we can use to extract the `topog.nc` file for the `INPUT` directory. All we have to do is open the file and rename some coordinates, and then it can be read by MOM6.
```
ds = xr.open_dataset("/MOM6-examples-topo/ocean_only/seamount/sigma/NEPTUNE/neptune_grid.nc")
ds = ds.rename_dims({'xi_rho':'nx','eta_rho':'ny'})               # Name dimensions same as in topog.nc file
topog = ds.h.isel(nx=slice(1,-1),ny=slice(1,-1)).rename('depth')  # Crop edges to match MOM6 grid
topog.to_netcdf("/MOM6-examples-topo/ocean_only/seamount/sigma/INPUT/topog.nc")
```
After producing `topog.nc`, we must also change `MOM_input` parameters like so:
```
TOPO_CONFIG = "file"   ! Change from "seamount"
TOPO_FILE = "topog.nc" ! Must add this parameter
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
THICKNESS_FILE = 'thickness.nc' ! Must add this parameter 
```
This setting is read by the [mom_state_initalization](https://ncar.github.io/MOM6/APIs/namespacemom__state__initialization.html) module which utilizes the [initalize_thickness_from_file()](https://ncar.github.io/MOM6/APIs/namespacemom__state__initialization.html#a847ac374f69c4777e3e49a5ebdcebf43) subroutine to parse `thickness.nc`.
 
Using the initial conditions file from NEPTUNE `neptune_init.nc`, we can translate the ROMS S-coordinate stretching curves at W-points `Cs_w` to an initial interface height `eta` for MOM6 in Python:
```
ds = xr.open_dataset("/MOM6-examples-topo/ocean_only/seamount/sigma/NEPTUNE/neptune_init.nc") # Initialization in NEPTUNE
topog = xr.open_dataset("/MOM6-examples-topo/ocean_only/seamount/sigma/INPUT/topog.nc")       # Topography file, generated above

eta = (topog.depth*np.abs(ds.Cs_w))   # Cs_w is normalized interface height from -1 to 0, take absolute value
eta = eta.rename({'s_w':'nz'})        # Rename the coordinates
eta = eta.to_dataset(name='eta')      # Name the variable, MOM6 is expecting 'eta'
eta = eta.transpose('nz','ny','nx')   # Switch order of dimensions since MOM6 is expecting [nz,ny,nx]
eta.to_netcdf("/MOM6-examples-topo/ocean_only/seamount/sigma/INPUT/thickness.nc")
```
The code above produces a file `thickness.nc` with one variable `eta` and is located in the INPUT folder so it can be read by MOM6. 

> Unclear to me why there is a 'WARNING from PE 0: Thickness initial conditions are inconsistent with topography in 80 places.' try to resolve but by inspection looks ok? need to compare with standard 'seamount' configuration for errors


### Setting layer coordinates `sigma.nc`
The coordinates are initially configured via a given temperature and salinity range. We can change this setting in `MOM_input`:
```
COORD_CONFIG = "file"   ! Change from "ts_range"
COORD_FILE = "layer.nc" ! Must add this parameter 
```
where `sigma.nc` is a file containing a variable `Layer` which has dimensions `NK`, the number of vertical layers in the model. More info can be found in the [mom_coord_initialization](https://ncar.github.io/MOM6/APIs/MOM__coord__initialization_8F90.html) module API.

We use the NEPTUNE coordinates `Cs_r` which are the nondimensional S-coordinate stretching curves at RHO-points. In Python, we can produce `layer.nc`:
```
ds = xr.open_dataset("/MOM6-examples-topo/ocean_only/seamount/sigma/NEPTUNE/neptune_init.nc") # initialization in NEPTUNE

layer = (np.abs(ds.Cs_r))                                   # Cs_r is normalized layer height from -1 to 0, take absolute value
layer = layer[::-1].rename({'s_rho':'nk'}).rename('Layer')  # Rename vertical coordinate and variable name
layer.to_netcdf("/MOM6-examples-topo/ocean_only/seamount/sigma/INPUT/layer.nc")
```


### Setting rotation ($f$-plane)
In `MOM_input`, we must specify $f_0$ and $\beta$ as in NEPTUNE, following the [set_rotation_beta_plane()](https://ncar.github.io/MOM6/APIs/namespacemom__shared__initialization.html#a330014f05a823d5434ad0156d361b6ff) subroutine from the mom_shared_initialization module. 
```
ROTATION = "betaplane"          ! This is default in seamount
F_0 = 8.0e-05                   ! Must add this parameter
BETA = 0.0                      ! Must add this parameter
```


## Initial conditions
### Temperature and salinity `initial_TS.nc`
Similar to above, we must set the initial temperature and salinity via a file rather than function, so we modify `MOM_input`:
```
TS_CONFIG = "file"              ! Change from "seamount"
TEMP_IC_VAR = "temp"            ! Must add this parameter, describes which temp variable name to look for 
SALT_IC_VAR = "salt"            ! Must add this parameter, describes which salt variable name to look for 
TS_FILE = "initial_TS.nc"       ! Must add this parameter 
```
More info can be found in the [mom_state_initialization](https://ncar.github.io/MOM6/APIs/namespacemom__state__initialization.html) module API.

The actual `initial_TS.nc` file comes from `neptune_init.nc`, which we can modify in Python:
```
ds = xr.open_dataset("/MOM6-examples-topo/ocean_only/seamount/sigma/NEPTUNE/neptune_init.nc")

TS = ds[['temp','salt']]
TS = TS.rename({'s_rho':'nz','eta_rho':'ny','xi_rho':'nx'})           # Rename the coordinates
TS = TS.isel(nx=slice(1,-1),ny=slice(1,-1),nz=slice(None, None, -1))  # Crop edges, reverse order of vertical
TS.to_netcdf("/MOM6-examples-topo/ocean_only/seamount/sigma/INPUT/initial_TS.nc")
```

### Random wind surface forcing `surface_frc.nc`
Rather than manually specifying each of the filenames and variables in `MOM_input`, we can simply create a new file called `data_table` which will contain the same information conveniently in a single line:
```
“ATM”, “tau_x”, “sustr”, “./INPUT/surface_forcing.nc”, “bilinear”, 1.0
“ATM”, “tau_y”, “svstr”, “./INPUT/surface_forcing.nc”, “bilinear”, 1.0
```
with details on the format in the [MOM6 documentation](https://mom6.readthedocs.io/en/main/forcing.html). 

Here, our `data_table` entries show that the wind stress surface forcing variables `tau_x` and `tau_y` can be found under the names `sustr` and `svstr`, respectively, in the `surface_forcing.nc` file. To know which forcing variables MOM6 accepts, go to the [flux_exchange page](https://github.com/NOAA-GFDL/FMScoupler/blob/f4782c2c033df086eeac29fbbefb4a0bdac1649f/full/flux_exchange.F90). 

In Python, we must then modify `neptune_frc.nc` to produce `surface_forcing.nc` with the format that MOM6 is looking for. Instead of building from scratch, we can adapt the output `prog.nc` from the original seamount experiment run, which has the same format.
```
ds = xr.open_dataset("/scratch/gpfs/CDEUTSCH/wchu/MOM6-examples-topo/ocean_only/seamount/sigma/NEPTUNE/neptune_frc.nc") # Forcing file

ds = ds[["sustr","svstr"]].isel(xi_rho=slice(140,180),eta_rho=slice(5,7),xi_u=slice(139,180),eta_v=slice(4,7)) # Need to crop less on the velocity grid
ds = ds.isel(frc_time=slice(0,240))                                                                            # Crop to the run time

surface_frc = xr.open_dataset("/scratch/gpfs/CDEUTSCH/wchu/MOM6-examples-topo/ocean_only/seamount/sigma/prog.nc")   # Original output
surface_frc['sustr'] = (('time', 'yh', 'xq'), ds.sustr.values)
surface_frc['svstr'] = (('time', 'yq', 'xh'), ds.svstr.values)
surface_frc[["sustr","svstr"]].isel(xq=slice(0,-1),yq=slice(0,-1)).to_netcdf("/MOM6-examples-topo/ocean_only/seamount/sigma/INPUT/surface_frc.nc")

surface_frc = xr.open_dataset("/MOM6-examples-topo/ocean_only/seamount/sigma/NEPTUNE/neptune_frc.nc")
surface_frc = surface_frc[["sustr","svstr"]]
surface_frc = surface_frc.rename({'xi_rho':'xh','eta_rho':'yh','xi_u':'xq','eta_v':'yq'})

ds = xr.open_dataset("/MOM6-examples-topo/ocean_only/seamount/sigma/prog.nc")
surface_frc['frc_time'] = xr.date_range(start=ds.time.values[0], periods=surface_frc.frc_time.size, freq="D", use_cftime=True, calendar="cftime.DatetimeJulian")
surface_frc = surface_frc.rename({'frc_time':'time'})
surface_frc.to_netcdf("/MOM6-examples-topo/ocean_only/seamount/sigma/INPUT/surface_frc.nc")   
```
Note that we don't actually have to adapt an existing file to format our forcing files. We just need a format where the coordinates are of type 'double' (`neptune_frc.nc` has integer coordinates). 
> Weirdly we had to crop the velocity coordinates to be the same size as the tracer... I would've expected the velocity coordinates to be 1 larger, i.e., 41 and 3 instead of 40 and 2 tracer points, [thread here with the same question](https://bb.cgd.ucar.edu/cesm/threads/ocean_only-configuration-of-regional-mom6-reads-atmospheric-forcing-only-at-initial-time.7043/). 

We also do not have to include the other forcing variables in `neptune_frc.nc` since they are all set to 0. 