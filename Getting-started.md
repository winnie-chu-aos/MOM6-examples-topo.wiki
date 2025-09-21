This is my personal guide to compiling this version of MOM6-examples on the Princeton Tiger3 cluster. 


### Warnings
Working on a different cluster/computer would require you to have information about the available compiler and libraries to produce a makefile that describes how the model should be built. Alternatively, you can try using the autoconf feature of MOM6 (details in the [MOM6 workshop tutorial](https://www.youtube.com/watch?v=xuqjV1OYjbI) and [slides](https://www.marshallward.org/mom6workshop/build.html#/title-slide)), which conducts a series of tests to figure out the details of the makefile without requiring prior knowledge of the computing system you're working with.

I had difficulty compiling the model using autoconf because of issues with MARBL, so I instead a compile script provided by LR group, `compile_MOM6.sh` and makefile `tiger3-intel_openmpi.mk`, which specifies the compilers and libraries available on the Princeton Tiger3 cluster. In it, MARBL is explicitly specified in the `path_names` file that lists all the paths needed to build FMS and MOM6.

### Downloading and building the model
First, we can clone this fork of MOM6-examples:
```
git clone --recursive https://github.com/winnie-chu-aos/MOM6-examples-topo.git
cd MOM6-examples-topo
```
If you wish to compile an **ocean_only** configuration of MOM6, you can run the compilation script as-is,
```
./compile_mom6.sh
```
However, if you wish to run another configuration, e.g., **ocean_ice_bgc**, you must change the variable `clab` in Line 45 in the compilation script (`compile_mom6.sh`) to the desired configuration before running.

```
clab = 'ocean_only' # only three options: ocean_ice_bgc, ocean_ice, ocean_only
```

For me, the compilation took ~10 minutes. If the model has compiled successfully, you should get an executable called `ocean_only` at this directory: `/MOM6-examples/build/intel/ocean_ice_bgc/repro/`. 

In general, the executable will follow the format `MOM6-examples-topo/build/intel/<configuration>/repro/<configuration>` if you are using the compilation script. 

### Downloading necessary datasets
You can download the datasets via the ftp link for the datasets corresponding to the GFDL version of MOM6-examples: [ftp://ftp.gfdl.noaa.gov/perm/Alistair.Adcroft/MOM6-testing/](ftp://ftp.gfdl.noaa.gov/perm/Alistair.Adcroft/MOM6-testing/).

We must then create a new directory `./datasets` and use the `wget` command to grab them from the ftp link. After unpacking the tar files, we can add a symbolic link to `.datasets`.
```
cd /MOM6-examples-topo/
mkdir datasets
cd ./datasets

# download the datasets and move them into the main datasets directory
wget -r --no-parent ftp://ftp.gfdl.noaa.gov/perm/Alistair.Adcroft/MOM6-testing/
mv -v ftp.gfdl.noaa.gov/perm/Alistair.Adcroft/MOM6-testing/* ./
rm -r ftp.gfdl.noaa.gov

# unpack each .tgz file
for f in *.tgz; do 
  d=`basename "$f" .tgz`
  mkdir "$d"
  (cd "$d" && tar xf "../$f")
done

# once the files are downloaded, link them to the datasets
ln -sf /MOM6-examples-topo/datasets .datasets
```

### Testing the model out!
Once we have built the model and compiled everything, we can run a simple example to check that it works. Let's try the `ocean_only/double_gyre` experiment, since it runs quickly. I've been told it's bad practice to run directly on the login node, so we will submit a slurm job for the double gyre. An introduction to slurm jobs can be found on the [Princeton Research Computing website](https://researchcomputing.princeton.edu/support/knowledge-base/slurm), but below is a basic template for the slurm script (`mom6-test.slurm`):
```
#!/bin/bash
#SBATCH --job-name=double-gyre # create a short name for your job
#SBATCH --nodes=1                # node count
#SBATCH --ntasks=8               # total number of tasks across all nodes
#SBATCH --cpus-per-task=1        # cpu-cores per task (>1 if multi-threaded tasks)
#SBATCH --mem=8G                # total memory required
#SBATCH --time=00:10:00          # total run time limit (HH:MM:SS)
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
srun ../../build/intel/ocean_only/repro/ocean_only
```
The first few lines specify the number of processors (8), the memory (8 GB), and the estimated time it takes to run (10 minutes-- realistically, less). To know how much memory and time to specify, you can guesstimate (my approach, sometimes faulty) or run a [scaling analysis](https://researchcomputing.princeton.edu/support/knowledge-base/scaling-analysis). However, the number of processors _must be consistent_ with the grid layout of the model, specified in the `MOM_input` file. 

```
LAYOUT = 2,4  ! Processor layout that was actually used
```

In the `MOM_input` file of the double-gyre experiment, we see the layout is `2, 4`, which means the number of processors must be 2x4=8. Alternatively, you can change the layout to whatever size you want to match the number of processors you wish to use. 

> For particularly memory-intensive model runs, you may also have to adjust the `domains_stack_size` under `&fms_nml` in the `input.nml` file to a larger number. Otherwise, you may get the error `MPP_DO_GLOBAL_FIELD user stack overflow: call mpp_domains_set_stack_size(******) from all PEs.`

The rest of the slurm script is loading the appropriate libraries for running the executable. The final two lines create the `RESTART` directory, where the files to restart the model will be located, and run the `ocean_only` executable. 

To run the double-gyre experiment, first navigate to its directory and then submit the slurm script (`mom6-test.slurm`), assumed to also be located within the double-gyre directory.
```
cd /MOM6-examples-topo/ocean_only/double_gyre
dos2unix mom6-test.slurm
sbatch mom6-test.slurm
```
The `dos2unix` command simply converts the raw slurm script to a readable version for the computer. You only have to do this with new slurm files, i.e., files that were just created. After you do it once, it will stay in the readable format, even if you edit the slurm script further. 

You can check if the run is successful by checking the slurm output (a file called `slurm-<jobid>.out`) for errors or by checking if the `RESTART` directory has been populated with the files needed to restart the model. More details on changing how the model runs and modifying the examples are included in the [wiki page on running an experiment](https://github.com/winnie-chu-aos/MOM6-examples-topo/wiki/Running-an-experiment-%5Bseamount%5D).