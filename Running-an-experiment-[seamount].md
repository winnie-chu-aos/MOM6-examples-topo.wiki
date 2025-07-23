Since we are focused on reproducing the UCLA-ROMS idealized topography experiment, we will start by running the seamount example. The seamount has been written as a MOM6 module called "seamount initialization" ([Github](https://github.com/NOAA-GFDL/MOM6/blob/ad6f2185453917c02dbfd4c5cfe3f5a47723aa7e/src/user/seamount_initialization.F90), [documentation](https://mom6.readthedocs.io/en/main/api/generated/modules/seamount_initialization.html#f/seamount_initialization)). The seamount is a "Gaussian bump for spontaneous motion test case."

Let's start by running the seamount example as is. To run an experiment, we must call the MOM6 executable via the scheduling system if you're working on a cluster. On Princeton's Tiger3 cluster, we use slurm as our job scheduler so here is the slurm script for running the 'sigma' vertical coordinate configuration of the seamount example:

```
#!/bin/bash
#SBATCH --job-name=seamount   # create a short name for your job
#SBATCH --nodes=1                # node count
#SBATCH --ntasks=2               # total number of tasks across all nodes
#SBATCH --cpus-per-task=1        # cpu-cores per task (>1 if multi-threaded tasks)
#SBATCH --mem=600M                # total memory required
#SBATCH --time=00:05:00          # total run time limit (HH:MM:SS)
#SBATCH --mail-type=begin        # send email when job begins
#SBATCH --mail-type=end          # send email when job ends

module purge
module load intel-tbb/2021.13
module load intel-rt/2024.2
module load intel/2024.2
module load intel-oneapi/2024.2
module load openmpi/oneapi-2024.2/4.1.6
module load hdf5/oneapi-2024.2/openmpi-4.1.6/1.14.4
module load netcdf/oneapi-2024.2/hdf5-1.14.4/openmpi-4.1.6/4.9.2

mkdir -p RESTART
srun ../../../build/intel/ocean_only/repro/ocean_only
```
We use `srun` here instead of `mpirun` because `srun` is recommended for our machine. The path after `srun` points to the `ocean_only` executable which starts MOM6. 

To submit the slurm job, navigate to the seamount directory in your terminal. Then you can submit the job:
```
cd /MOM6-examples-topo/ocean_only/seamount/sigma/
dos2unix seamount.slurm # only the first time you run a new slurm
sbatch seamount.slurm
```

There aren't many commands in the slurm script because the files and instructions for MOM6 are included in the seamount directory. Below is a basic description of the different files and how to modify them (see the [CEFI-regional-MOM6 wiki](https://cefi-regional-mom6.readthedocs.io/en/latest/InputsOutputs.html) for more details).

**Specifying diagnostics and output filenames: `diag_table`**

The `diag_table` is where we can control which diagnostics the model outputs and temporal output frequency. The top of the `diag_table` file is mandatory and specifies the title and reference time. In this case, `1 1 1 0 0 0` is Year 1, Month 1, Day 1. 
```
"GOLD Experiment"
1 1 1 0 0 0
```
The next few lines describe the output filename:
```
"prog",     1,"hours",1,"days","time"
```
which means the model output will be in `prog.nc` with diagnostics that are sampled at a hourly frequency. In general, the format of the file section is
```
"file_name",  output_freq,  "output_freq_units",  file_format,  "time_axis_units",  "time_axis_name"
```
Following the file section, we have the field section where we can specify which diagnostics get written to `prog.nc`. 
```
"ocean_model","u","u","prog","all",.false.,"none",2
"ocean_model","v","v","prog","all",.false.,"none",2
"ocean_model","h","h","prog","all",.false.,"none",1
```
The format of the field section is
```
"module_name", "field_name", "output_name", "file_name", "time_sampling", "reduction_method", "regional_section", packing
```
so in the first line, for example, we are telling the model to output zonal velocity "u" from the ocean_model module as the variable "u" in `prog.nc`. 

(As a side-note, you can specify a regional section by giving the longitude, latitude, and depth range, but this will result in the model being output as many .nc files representing a tiled model domain instead of one .nc file. You will then need to post-process the data with `mppnccombine` or `mppnccombine-fast` if you want a single file regional output. We don't need to use this option for the idealized model, but it's convenient for other models.)

**Specifying run-time MOM6 parameters: `MOM_input`**

The `MOM_input` file is where you can adjust the values for run-time MOM6 parameters. It includes the default values needed to run the seamount configuration without edits, but it's useful if you wish to customize the experiment. As mentioned in the [Getting Started](https://github.com/winnie-chu-aos/MOM6-examples-topo/wiki/Getting-started) page, one of the most important parameters is `Layout`, whose product must equal the number of processors you're using. 

<img width="1432" height="40" alt="image" src="https://github.com/user-attachments/assets/a9775cfa-d3db-4183-91cf-89cc72d28ccb" />

For example, here the layout is `2, 2` which means the number of processors we use for the run is 2x2=4. The number of processors is specified in the slurm script: 
```
#SBATCH --cpus-per-task=4        # cpu-cores per task (>1 if multi-threaded tasks)
```

**Specifying model run parameters: `input.nml`**

Unlike `MOM_input`, the `input.nml` contains the parameters that control the details of the model run itself. Here is where you can change how long the model runs for and whether you want to run the model from the beginning or restart from existing files. (There are other parameters you can change as well, but these are the most important in my opinion.)

To change how long the model runs, you must change the time parameters (`year`,`month`,`days`, etc.) of the `ocean_solo_nml`:

<img width="1371" height="170" alt="image" src="https://github.com/user-attachments/assets/f8aeec89-e548-4500-be8a-89c5da4b20fc" />

In the example, if you wish to run the model for 10 days, you must specify `days = 10`.

To change whether or not the model starts from the beginning or restarts from an existing run, you must change the `input_filename` of `MOM_input_nml`

<img width="1665" height="120" alt="image" src="https://github.com/user-attachments/assets/d2687430-6d75-44ec-b4ad-31421d47c4e0" />

from `input_filename = 'n'` to `input_filename = 'r'`. This tells the model not to initialize but rather to continue an existing run. However, you must also move the contents of the `RESTART` folder to the `INPUT` folder so that the model will have the data from the existing run.
