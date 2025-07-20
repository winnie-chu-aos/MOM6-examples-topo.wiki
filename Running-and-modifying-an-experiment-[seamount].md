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

We don't need to include many commands in the slurm script because the files and instructions for MOM6 are included in the seamount directory. 
