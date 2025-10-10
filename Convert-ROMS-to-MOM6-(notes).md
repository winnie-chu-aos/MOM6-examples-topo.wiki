**Some notes:**

Here are the changes I made to configure the seamount experiment to match the ROMS NEPTUNE setup (branch `setup`). I ran the seamount experiment previously to give me the `ocean_geometry.nc` and `Initial_state.nc` files that are useful for comparing the format with the modified inputs. The code is set to format three files from the NEPTUNE configuration: `neptune_grid.nc`, `neptune_init.nc`, and `neptune_frc.nc`. 

As a general rule of thumb, the `MOM_parameter_doc.all` file lists all the options we can use to configure the model. 

All the Python code I used to modify/generate the input files can be found in [this Jupyter notebook](https://github.com/winnie-chu-aos/MOM6-examples-topo/blob/setup/ocean_only/seamount/sigma/NEPTUNE/neptune-conversion.ipynb). 

Define the home directory:
```
path = '\scratch\gpfs\'
```

## Grid setup

### Horizontal grid
In `MOM_input`, we must change the grid spacing and domain size:
```
NIGLOBAL = 500
NJGLOBAL = 250 
LAYOUT = 4, 2     ! Processor layout
LENLAT = 1000.0   ! 1000 km in y-direction
LENLON = 2000.0   ! 2000 km in x-direction
```

### Topography file `topog.nc`
From the `neptune_grid.nc` file, there is already a depth variable `h` that we can use to extract the `topog.nc` file for the `INPUT` directory. All we have to do is open the file and rename some coordinates, and then it can be read by MOM6.
```
ds = xr.open_dataset(path+"/MOM6-examples-topo/ocean_only/seamount/sigma/NEPTUNE/neptune_grid.nc")
ds = ds.rename_dims({'xi_rho':'nx','eta_rho':'ny'})               # Name dimensions same as in topog.nc file
topog = ds.h.isel(nx=slice(1,-1),ny=slice(1,-1)).rename('depth')  # Crop edges to match MOM6 grid
topog.to_netcdf(path+"/MOM6-examples-topo/ocean_only/seamount/sigma/INPUT/topog.nc")
```
After producing `topog.nc`, we must also change `MOM_input` parameters like so:
```
TOPO_CONFIG = "file"   ! Change from "seamount"
TOPO_FILE = "topog.nc" ! Must add this parameter
```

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
ds = xr.open_dataset(path+"/MOM6-examples-topo/ocean_only/seamount/sigma/NEPTUNE/neptune_init.nc") # Initialization in NEPTUNE
topog = xr.open_dataset(path+"/MOM6-examples-topo/ocean_only/seamount/sigma/INPUT/topog.nc")       # Topography file, generated above

eta = (topog.depth*ds.Cs_w[::-1])     # Cs_w is normalized interface height from -1 to 0, reverse order but keep postive upwards convention
eta = eta.rename({'s_w':'nz'})        # Rename the coordinates
eta = eta.to_dataset(name='eta')      # Name the variable, MOM6 is expecting 'eta'
eta = eta.transpose('nz','ny','nx')   # Switch order of dimensions since MOM6 is expecting [nz,ny,nx]
eta.to_netcdf(path+"/MOM6-examples-topo/ocean_only/seamount/sigma/INPUT/thickness.nc")
```
The code above produces a file `thickness.nc` with one variable `eta` and is located in the INPUT folder so it can be read by MOM6. 

### Setting layer coordinates
The coordinates are initially configured via a given temperature and salinity range. We can change this setting in `MOM_input` to use the Arbitrary Lagrangian-Eulerian (ALE) for vertical remapping:
```
COORD_CONFIG = "ALE"    ! Change from "ts_range"
ALE_COORDINATE_CONFIG = "PARAM"  
ALE_RESOLUTION = 0.00018696, 0.00056141, 0.00093742, 0.00131602, 0.00169826,&
       0.00208515, 0.00247773, 0.00287698, 0.00328391, 0.00369949,&
       0.00412467, 0.00456038, 0.00500751, 0.00546691, 0.00593939,&
       0.00642572, 0.00692658, 0.00744258, 0.00797426, 0.00852206,&
       0.0090863 , 0.00966715, 0.01026468, 0.01087874, 0.01150905,&
       0.01215506, 0.01281604, 0.01349097, 0.01417856, 0.0148772 ,&
       0.01558496, 0.01629953, 0.01701822, 0.01773792, 0.0184551 ,&
       0.01916577, 0.01986546, 0.02054926, 0.02121175, 0.02184707,&
       0.02244893, 0.02301062, 0.02352506, 0.02398491, 0.02438262,&
       0.02471052, 0.02496098, 0.02512656, 0.02520014, 0.02517515,&
       0.02504576, 0.02480709, 0.02445546, 0.02398861, 0.02340592,&
       0.02270865, 0.02190004, 0.02098553, 0.0199728 , 0.01887176,&
       0.01769452, 0.01645523, 0.01516977, 0.01385545, 0.01253055,&
       0.01121377, 0.00992365, 0.00867796, 0.00749303, 0.00638318,&
       0.00536018, 0.00443286, 0.00360682, 0.00288433, 0.00226446,&
       0.00174329, 0.00131435, 0.00096918, 0.00069797, 0.00049017
```
`ALE_RESOLUTION` is a list of the vertical difference in the nondimensional interface fractions of the water column depth, calculated below. More info can be found in the [mom_coord_initialization](https://ncar.github.io/MOM6/APIs/MOM__coord__initialization_8F90.html) module API.

We use the NEPTUNE coordinates `Cs_w` which are the nondimensional S-coordinate stretching curves at W-points (essentially, interface height expressed as a fraction of the water column depth). In Python, we can calculate the thickness of these layers to put into `MOM_INPUT`:
```
ds = xr.open_dataset(path+"/MOM6-examples-topo/ocean_only/seamount/sigma/NEPTUNE/neptune_init.nc") # initialization in NEPTUNE

ALE_RESOLUTION = (np.abs(ds.Cs_r[::-1])).diff('s_w')  # Cs_w is interface height from -1 to 0, take absolute value, reverse, and take vert diff
print(ALE_RESOLUTION)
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
ds = xr.open_dataset(path+"/MOM6-examples-topo/ocean_only/seamount/sigma/NEPTUNE/neptune_init.nc")

TS = ds[['temp','salt']]
TS = TS.rename({'s_rho':'nz','eta_rho':'ny','xi_rho':'nx'})           # Rename the coordinates
TS = TS.isel(nx=slice(1,-1),ny=slice(1,-1),nz=slice(None, None, -1))  # Crop edges, reverse order of vertical
TS.to_netcdf(path+"/MOM6-examples-topo/ocean_only/seamount/sigma/INPUT/initial_TS.nc")
```

### Random wind surface forcing `surface_frc.nc`
We can specify the wind forcing in `MOM_input` like so:
```
VARIABLE_WINDS = True           ! Winds vary in time
WIND_CONFIG = "file"            ! Get winds from forcing file
WIND_FILE = "surface_frc.nc"    ! Surface forcing file
WINDSTRESS_X_VAR = "sustr"      ! Must add this parameter, surface u-momentum stress [N/m^2]
WINDSTRESS_Y_VAR = "svstr"      ! Must add this parameter, surface v-momentum stress [N/m^2]
VARIABLE_BUOYFORCE = False      ! Surface buoyancy forcing does not vary in time
BUOY_CONFIG = "zero"            ! No surface buoyancy forcing
WIND_FILE_DAYS_PER_RECORD = 1   ! Wind forcing is daily, so 1 day of wind stress per time level in WIND_FILE
```

Here, we tell the model that the wind stress surface forcing variables `tau_x` and `tau_y` can be found under the names `sustr` and `svstr`, respectively, in the `surface_frc.nc` file. There is no prescribed surface buoyancy forcing, so we can leave those as-is.

In Python, we must then modify `neptune_frc.nc` to produce `surface_frc.nc` with the format that MOM6 is looking for. We need to make sure that we crop `xi_rho` and `eta_rho` to match the MOM6 grid, which has velocity coordinates on the domain borders, and to have the `surface_frc` date range match `date_init = 1,1,1,0,0,0` from `input.nml`. 
```
surface_frc = xr.open_dataset(path+"/MOM6-examples-topo/ocean_only/seamount/sigma/NEPTUNE/neptune_frc.nc")
surface_frc = surface_frc[["sustr","svstr"]]
surface_frc = surface_frc.rename({'xi_rho':'xh','eta_rho':'yh','xi_u':'xq','eta_v':'yq'})

surface_frc['frc_time'] = xr.date_range(start=cftime.DatetimeJulian(1,1,1,1,0,0,0), periods=surface_frc.frc_time.size, freq="D", use_cftime=True, calendar="cftime.DatetimeJulian")
surface_frc = surface_frc.rename({'frc_time':'time'})
surface_frc = surface_frc.isel(xh=slice(1,-1),yh=slice(1,-1),xq=slice(0,-1),yq=slice(0,-1)) # Crop to MOM6 grid
surface_frc.to_netcdf(path+"/MOM6-examples-topo/ocean_only/seamount/sigma/INPUT/surface_frc.nc",unlimited_dims='time',encoding={"time": {"dtype": "double"}})  
```
> We had to crop the velocity coordinates to be the same size as the tracer... I would've expected the velocity coordinates to be 1 larger, i.e., 41 and 3 instead of 40 and 2 tracer points, [thread here with the same question](https://bb.cgd.ucar.edu/cesm/threads/ocean_only-configuration-of-regional-mom6-reads-atmospheric-forcing-only-at-initial-time.7043/). 

We also do not have to include the other forcing variables in `neptune_frc.nc` since they are all set to 0. 

## Other settings + parameterizations
In `MOM_input`, we modified:
```
USE_KPP = True              ! Change from False, turn on KPP parameterization
BUOY_CONFIG = "zero"        ! Necessary to run with KPP
REMAPPING_SCHEME = "PPM_H4" ! Works better than PPM_IH4 for thin layers (no matrix inversion)
MIN_THICKNESS = 0.001       ! Change from 0.1 m, since layers are thinner
DRHO_DT = -0.2              ! Restore to default
DRHO_DS = 0.8               ! Restore to default
```
In `MOM_override` (where you can change `MOM_input` parameters and keep track of changes more easily during testing), we tuned some parameters to get solutions closer to the ROMS output. 
```
! Avoid time-stepping issues
#override DT = 700.0
#override DT_FORCING = 1400.0

! Tuning to get similar to ROMS
#override HMIX_FIXED = 200.0  ! Change from 20.0 to get a smaller vertical viscosity at the surface
#override CDRAG = 0.02        ! Change from 0.003 to get a larger vertical viscosity at the BBL
```
Further analysis must be done to ensure these are reasonable values. 

For larger processor layouts, we also had to change a namelist parameter in `input.nml`:
```
&fms_nml
         domains_stack_size = 8000000
```
to prevent the model from crashing. 

### To-do list:
1. Do tests for hydrostatic consistency
2. Check parameter values
3. Integrate with COBALT