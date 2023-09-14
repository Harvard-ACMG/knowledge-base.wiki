The Cannon cluster uses the [Slurm](https://slurm.schedmd.com/) to manage its computational resources.  Here we provide a brief overview of how you can use Slurm to schedule jobs.

We also recommend that you read the [Running Jobs](https://docs.rc.fas.harvard.edu/kb/running-jobs/) page on the FASRC documentation site, which contains more detailed information about Slurm.

## Where will I run my jobs?

### The SEAS partitions

As of Jan 1, 2023, all of the hardware owned by PIs in Harvard-SEAS has been pooled together into the following partitions:

- **seas_compute**: Approximately 5000 compute cores.  Suitable for GEOS-Chem and/or GCHP simulations.
- **seas_gpu**: Approximately 2500 Graphical Processor Units (GPUs).  Suitable for Machine Learning and related applications.

For more information, please see the [SEAS compute resources](https://docs.rc.fas.harvard.edu/kb/seas-compute-resources/) page at the FASRC documentation site.

### The test partition

You can submit [interactive jobs](https://github.com/Harvard-ACMG/knowledge-base/wiki/Using-Slurm-to-submit-jobs-on-Cannon-(Part-1)#requesting-interactive-jobs) (i.e. a command-line window on a computational node) to any partition.  Interactive jobs are particularly useful for compiling GEOS-Chem and/or GCHP, or for running interative data analysis/plotting code. 

Submitting your interactive jobs to the **seas_compute** partition might result in long wait times, and might also increase your [fairshare score](https://docs.rc.fas.harvard.edu/kb/fairshare/). For this reason, we recommend using the **test** partition for all interactive sessions.  The **test** partition allows you to
use the following resources:
- Up to 5 simultaneous interactive sessions
- Up to 12 hours of requested time
- 96 cores per user
- 384 GB memory per user

### Other available partitions

Cannon has other partitions [(described here in detail)](<https://docs.rc.fas.harvard.edu/kb/running-jobs/#Slurm_partitions>) that you can use.  However, your job will be competing for resources with users across the entire Cannon cluster.

### IMPORTANT: The HUCE partitions are now obsolete!

As of Jan 1, 2023, all of the computational cores in the [Harvard University Center for the Environment (HUCE) partitions](https://docs.rc.fas.harvard.edu/kb/huce-partitions/]), including

- **huce_intel**
- **huce_intel_priority**
- **huce_cascade**
- **huce_cascade_priority**

have now been folded into **seas_compute**.  You should use **seas_compute** in your run scripts instead of the huce_partitions listed above.

The nodes that comprise the **huce_intel** partition are old and will be decommissioned by the end of 2023.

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
Cannon interactive sessions will freeze if left idle for more than an hour.  An easy way to prevent this from happening is to open a new tmux session once your interactive job starts.  Use this command:

```console
$ tmux -a -t my_session
```
Before logging out of the interactive session, terminate the tmux session by typing:
```console
$ exit
```

### Accessing sites via SSH from Cannon interactive jobs
We have found that [forwarding your SSH private key from your PC or Mac](https://github.com/Harvard-ACMG/knowledge-base/wiki/Set-up-SSH-keys-for-accessing-Cannon-and-other-remote-machines#ssh-agent-and-agent-forwarding) does not propagate to Cannon interactive sessions properly.  We recommend [setting up another keypair](https://github.com/Harvard-ACMG/knowledge-base/wiki/Set-up-SSH-keys-for-accessing-Cannon-and-other-remote-machines#for-linux-or-mac-users-1) on Cannon and adding the corresponding public key to any sites that you need to access via ssh (such as GitHub).  Once your Cannon interactive job starts, run the `ssh-agent` with these commands:

```console
$ eval $(ssh-agent -s)
$ ssh-add ~/.ssh/YOUR-PRIVATE-KEY-ON-CANNON
```

Then add the corresponding public key to all websites (e.g. GitHub) that you would like to access from within the interactive session.

Note that `YOUR-PRIVATE-KEY-ON-CANNON` must be readable and editable only by you (i.e. with  `rw-------`, aka `chmod 600`).  For more information, please see the [_Set up SSH keys_](https://github.com/Harvard-ACMG/knowledge-base/wiki/Set-up-SSH-keys-for-accessing-Cannon-and-other-remote-machines) page.