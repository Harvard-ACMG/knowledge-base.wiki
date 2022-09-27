The Cannon cluster uses the [Slurm](https://slurm.schedmd.com/) to manage its computational resources.  Here we provide a brief overview of how you can use Slurm to schedule jobs.

We also recommend that you read the [Running Jobs](https://docs.rc.fas.harvard.edu/kb/running-jobs/) page on the FASRC documentation site, which contains more detailed information about Slurm.

## Where will I run my jobs?

### The HUCE climate partitions

The Harvard University Center for the Enviroment has purchased several dedicated partitions on Cannon for exclusive use by Harvard atmospheric and climate modeling groups.  These [HUCE partitions](https://docs.rc.fas.harvard.edu/kb/huce-partitions/) have no time and memory limits, and are where you should run 

For most jobs, we recommmend the using `huce_intel` partition, which consists of Intel Haswell and Broadwell CPUs. This should be fine for most purposes.

For more intensive modeling needs (or when `huce_intel` is busy), consider using the `huce_cascade` partition.  This partition contains Intel Cascade Lake CPUs (which are newer and faster than the ones on `huce_intel`).

While it is possible to start interactive sessions in the `huce_intel` or `huce_cascade` partitions, this will likely increase your [fairshare score](https://docs.rc.fas.harvard.edu/kb/fairshare/), which may cause your jobs to to take longer to start. For this reason, we recommend using the `test` partition for all interactive sessions.

### Other available partitions

Cannon has other partitions [(described here in detail)](<https://docs.rc.fas.harvard.edu/kb/running-jobs/#Slurm_partitions>) that you can use.  However, your job will be competing for resources with users across the entire Cannon cluster.

## Useful SLURM commands

Before we go too much further, please take a moment to [review some of the more commonly used SLURM commands](<https://docs.rc.fas.harvard.edu/kb/convenient-slurm-commands/>)

## Requesting interactive jobs

When you log into Cannon, you will be placed into a login node.  The login nodes are sufficient for light computation, but for more CPU-intensive tasks (e.g. running GEOS-Chem in interactive mode, compiling with more than one processor, running IDL scripts), you should request resources with the SLURM `salloc` command, and then log into the resources provided with `ssh`.

### Example: Interactive job (4 cores, 8GB memory, 2 hours)
``` 
salloc --x11=all -c 4 -N 1 --mem=8000 -t 0-02:00 -p test && ssh -CY $SLURM_JOB_NODELIST                 
source ~/envs/gcc_cmake.gfortran102_cannon.env
```
### Example: Interactive job (8 cores, 12GB memory, 8 hours)
```
salloc --x11=all -c 8 -N 1 --mem=12000 -t 0-08:00 -p test && ssh -CY $SLURM_JOB_NODELIST 
source ~/envs/gcc_cmake.gfortran102_cannon.env                               
```
### salloc command syntax

The SLURM `salloc` command takes these arguments:
``` 
salloc --x11=all -c <NUMBER-OF-CORES> -N <NUMBER-OF-NODES> --mem=<MEM> -t <TIME> -p <PARTITION> && ssh -CY $SLURM_JOB_NODELIST 
```

where:

`-p <PARTITION-NAME>`
  - Requests a specific partition (aka queue) for the resource allocation. We recommend starting all interactive sessions in the Cannon `test` partition.                                                                               |

`--x11=all`
  - Starts X11 display (for graphical window display).

`-c <NUMBER-OF-CORES>`
  - Specifies the number of cores per node that your job will use.

`-N <NUMBER-OF-NODES>`
  - Requests the number of nodes that will be allocated to this job.
    - For GEOS-Chem "Classic" simulations, you can only use 1 node due to limitations of the OpenMP parallelization.
    - For GCHP simulations, you may use more than one node.

`--mem=<MB>`
  - Specifies the real memory required per node in MegaBytes.

`-t <TIME>`
  - Specifies the time limit for the interactive job in minutes. Acceptable formats for time are `minutes`, `hours:minutes:seconds`, and `days-hours:minutes`.

`ssh -CY $SLURM_JOB_NODELIST`
  - Logs in to the requested computational resources.  The node name is given by `$SLURM_JOB_NODELIST`.

After you request an interactive session, you may notice that your login prompt may change. For example, when you log into cannon using `login.rc.fas.harvard.edu`, your unix prompt may have looked like this:

``` 
USER@holylogin04 $
```

But in the interactive session, your prompt may look something like this:

``` 
USER@holyc19315 $
```

NOTE: if you are on the one of the `holy*` nodes on cannon, then this means you are on a machine in holyoke, ma (about 100 miles from Harvard).

### Make sure to set OMP\_NUM\_THREADS properly

Note that SLURM only requests a number of CPUs from the system, but it will not actually tell GEOS-Chem how many cores to use. Parallelized GEOS-Chem simulations will use the number of cores specified by the environment variable `$OMP_NUM_THREADS`.

`$OMP_NUM_THREADS` will be set automatically for you when you source one of the [GEOS-Chem environment files](cannon-environment-files.md).  This will set `$OMP_NUM_THREADS` to the same number of CPUs that you requested in your
interactive session.

If for some reason you wanted to change the value of `$OMP_NUM_THREADS` within an interactive session, simply type:

    export OMP_NUM_THREADS=<NUMBER-OF_CORES>

where `<NUMBER-OF-CORES>` is the new number of cores that you want to use.

### Problem with Cannon interactive sessions freezing up

Cannon interactive sessions tend to freeze if you do not type anything at the Unix prompt for a long time.  [Follow these steps]( https://github.com/Harvard-ACMG/knowledge-base/wiki/Set-up-SSH-keys-for-accessing-Cannon-and-other-remote-machines#create-a-ssh-configuration-file) to prevent this behavior.
