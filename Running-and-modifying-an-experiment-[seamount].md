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

**Specifying MOM6 parameters: `MOM_input`**