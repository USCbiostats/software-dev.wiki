
# Setup

## Loading R

```shell
$ source /usr/usc/R/3.4.0/setup.sh
```

After sourcing the setup bash file, you can start using R by just typing `R` on the console:

```shell
$ R
```

**IMPORTANT: NEVER EVER RUN JOBS ON THE HEAD NODE, I.E. WITHOUT CALLING `sbatch`/`srun`/`salloc` FIRST**

## Installing R packages

Suppose that you have a folder that has significant space for storage, e.g. `/home/pmd-01/ttrojan`. You will want to install your R packages there instead of the home directory, and to make everything work, you'll need to create a symbolic link from your home directory to that:

```shelll
$ mkdir /home/pmd-01/ttrojan/R # Will create a folder named R
$ ln -s /home/pmd-01/ttrojan R # Will create a symbolic link to it
```

This way, anything 

1.  The first time that you try to install a package, R will tell you that it cannot write on the shared library (which is located at),
2.  so it will prompt a question on whether you want R to create a new library folder for you in your home directory `~/R`.
3.  Once you type `Y` + Enter, it will actually create a library at `/home/pmd-01/ttrojan/R` as it will be accessing the symbolic link.

This way, all your R packages will be installed there and not in your home folder (`~`)

# Running R

## Interactively

While not entirely recomended, you can run R interactively. To run R interactively you can do the following:

```shell
$ salloc # Will request a compute node
$ source /usr/usc/R/default/setup.sh # Will load the default version of R on HPC
$ R # Will start R
```

The allocation of computation resources on HPC can be further tailored to your needs. By default, `salloc` will allocate a single node for a max time of 30min. For more on this checkout the salloc manual page [here](https://slurm.schedmd.com/salloc.html).

## Batch JOBS

Prepare a bash file for slurm

```shell
#!/bin/bash
# SBATCH --time=01:00:00
# SBATCH --
source /usr/usc/R/default/setup.sh
Rscript --vanilla ~/my-simulations.R 
```

And then execute it using `sbatch`

```shell
$ sbatch my-simulations.sh
```

