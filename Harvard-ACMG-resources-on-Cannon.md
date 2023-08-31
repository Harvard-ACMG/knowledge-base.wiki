This page summarizes resources available to Harvard-ACMG group members on the FAS Research Computing Cannon (FASRC) cluster.  See also the [Cluster Storage](https://docs.rc.fas.harvard.edu/kb/cluster-storage/) page on the FASRC documentation site.

## Partitions on Cannon

Harvard-ACMG group members can [submit computational jobs](using-slurm-on-cannon-2.md) to the following partitions:
- [SEAS partitions](https://docs.rc.fas.harvard.edu/kb/seas-compute-resources/) ( `seas_compute`, `seas_gpu`)
  - No memory or time limits
  - `seas_compute` should be used for GEOS-Chem simulations
  - `seas_gpu` can be used for GPU-appropriate tasks, such as machine learning or big-data analysis

- `shared`
  - 48 cores per node
  - 184 GB memory per node
  - 3 days max per job

- `serial_requeue`
  - 8 cores max per job (good for short simulations like testing and debugging)
  - Jobs can be halted if a higher-priority job needs the cores
  - *CAVEAT: Only use this queue for short jobs, or for jobs that can be easily restarted from a checkpoint!*

You can request multiple partitions by adding a command such as these into your run script:
```bash
#SBATCH -p seas_compute,shared                     # or
#SBATCH -p seas_compute,shared,serial_requeue
```
Your job will start in whichever partition first has free resources.

For [interactive jobs](https://github.com/Harvard-ACMG/knowledge-base/wiki/Using-Slurm-to-submit-jobs-on-Cannon-(Part-1)) (i.e. compiling, plotting, etc.), we recommend using the `test` partition.  You can use up to:
- Up to 5 concurrent jobs per user
- Up to 12 hours time.
- Up to 96 total cores per user
- Up to 384 total GB memory per user.

## Storage space

### Home directory

The `/n/home*` directories are your primary storage location for analysis and data processing. Your home directory is the initial working directory upon login and can always be returned to by typing `cd ~`. Every Cannon user has a 100 GB size limit in their home directory. This directory is backed up daily. You can find the address of another user's
home directory by typing 
```console
$ file ~username
```
filling in the username of the person whose directory you are looking for.

You can check the quota for your home directory, including how much space you are using, with the following command from anywhere on Cannon:
```bash
$ df -h ~
```

### Shared scratch storage

The [home directory](https://github.com/Harvard-ACMG/knowledge-base/wiki/Harvard-ACMG-resources-on-Cannon#home-directory) may be sufficient for most tasks. However, if your job will produce many files and/or large files, then we recommend using the scratch filesystems offered on Cannon. The scratch filesystem is ideal for I/O intensive jobs.

ACMG members have access to 150 TB (total) of shared scratch space in the directory:

```console
$SCRATCH/jacob_lab/
```

where `$SCRATCH` is a system-defined environment variable that points to the root scratch disk directory. As of Jan 2023, `$SCRATCH` points to `/n/holyscratch01`, but this could change in the future. We recommend that you create the subdirectory `$SCRATCH/jacob_lab/YOUR-USERNAME` in which to run your simulations and/or do your data analysis.

****There is a 90 day time limit for files on the `$SCRATCH` disk space and a 150 TB limit per group.**** However, if the `$SCRATCH` disk starts to approach its storage capacity, Research Computing will begin deleting files that are older than 90 days. This space is not backed up.

If you plan on storing large amounts of data, even for just a short time period, you should first check how much space is available for the group. Run the following command to view the quota status of the group's scratch space:
```bash
$ lfs quota -hg jacob_lab $SCRATCH
```

If you want to check how much space you are currently using you can use the unix command for checking disk usage `du`. Below is an example of using this tool to print a human-readable summary for all subdirectories in the directory you are currently in.
```bash
$ du -sh *
```

NOTE: If the `$SCRATCH` disk fills up to ~95% of full, FASRC will start removing older files in order to prevent degradation of performance.  Therefore, consider moving all files off `$SCRATCH` into storage as soon as you can.

You can use this command at the Unix prompt to check the age of a file or directory:
```bash
$ echo $((($(date +%s) - $(date +%s -r "FILENAME")) / 86400)) days
```
where FILENAME is the file or directory that you wish to test.  This may help you to know when your files on scratch are getting close to the 90-day limit.

### Private scratch and/or storage space

ACMG members have an additional 145 TB of scratch and/or storage space in the directory:

```console
$ /n/holylfs05/LABS/jacob_lab
```
We recommend that you create the subdirectory `/n/holylfs05/LABS/jacob_lab/YOUR-USERNAME` in which to run your simulations and/or do your data analysis.

Unlike the [main scratch disk](https://github.com/Harvard-ACMG/knowledge-base/wiki/Harvard-ACMG-resources-on-Cannon#shared-scratch-storage) described above, **data files placed in `/n/holylfs05/LABS/jacob_lab` WILL NOT be removed if they are older than 90 days**.  Whatever data you place in this directory structure will remain in place until you manually remove it.

The `/n/holylfs05/LABS/jacob_lab` disk is therefore ideal for running long GEOS-Chem simulations, running inversions, or storing data that you need for more than 90 days.  However, please be aware that it is possible to fill up this disk, as the contents are not automatically removed.  If you plan on storing large amounts of data, even for just a short time period, you should first check how much space is available for the group. Run the following command to view the quota status of the group's scratch space:
```bash
$ lfs quota -hg jacob_lab /n/holylfs05
```

If you want to check how much space you are currently using you can use the unix command for checking disk usage `du`. Below is an example of using this tool to print a human-readable summary for all subdirectories in the directory you are currently in.
```bash
$ du -sh *
```

### Long-term storage

ACMG members have access to 40 TB of long-term storage space in:
```console
/n/jacob_lab/Users     # For your private research files 
/n/jacob_lab/Lab       # For data to be shared w/ other ACMG members
/n/jacob_lab/Everyone  # For data to be shared publicly
```
which may also be reached by these paths:
```console
/net/holy-nfsisilon/ifs/rc_labs/jacob_lab/Users    
/net/holy-nfsisilon/ifs/rc_labs/jacob_lab/Lab
/net/holy-nfsisilon/ifs/rc_labs/jacob_lab/Everyone
```
Each Jacob Group user has a folder (or can create a folder) in that location with a quota of 500 GB. There is also a `share` folder which can be used to share files with other group members. This space is backed up. 

**NOTE: You should only use the `/n/jacob_lab/` directories for storage.**  Because this space is on an Dell/EMC Isilon disk, it is significantly slower to access than your home directory or scratch directories (which are on faster Lustre disks).  

## Shared data directories

The GEOS-Chem data directories are located at:
```console
/n/holyscratch01/external_repos/GEOS-CHEM/gcgrid/gcdata/ExtData
```
The first time you create a GEOS-Chem run directory, you will be asked to supply this path.  It will be stored in your `~/.geoschem/config` file for subsequent use.

## Common software

### Spack libraries for RockyLinux

Please see our _[Loading software packages into your Cannon login enviroment](https://github.com/Harvard-ACMG/knowledge-base/wiki/Loading-software-packages-into-your-Cannon-login-environment)_ section for more information.

### Python environments
We encourage users to create their own Python environments for RockyLinux, [following these instructions](https://github.com/Harvard-ACMG/knowledge-base/wiki/Programming-language-resources#installing-your-own-python-environments).  You can install Python environments into your `/n/jacob_lab/Users/$USER` directory tree (where `$USER` is an environment variable that stores your Cannon username).

We also have built the following common Python environments in the folder `/n/jacob_lab/Lab/mamba/envs`:

|  Environment   | Used with                                                         | 
| -------------- | ---------                                                         |
| `gcpy_140_env` | [GCPy, the GEOS-Chem Python toolkit](https://gcpy.readthedocs.io) |
| `imi_2_env`    | [Integrated Methane Inversion](https://imi.readthedocs.io)        |

If you wish to use these environments, add the following lines to your `~/.bashrc` or `~/.bash_aliases` file:

```bash
# Specify installation path for Python packages and environments
export MAMBA_PREFIX="/n/jacob_lab/Lab/RockyLinux/mamba"
export MAMBA_ENVS_PATH="${MAMBA_PREFIX}/envs"
export MAMBA_PKGS_DIRS="${MAMBA_PREFIX}/pkgs"
```
then run this command:
```console
$ source ~/.bashrc
```
to apply the changes.

You can then activate/deactivate these environments with:

```console
$ mamba activate gcpy_140_env
$ mamba deactivate
```
or
```console
$ mamba activate imi_2_env
$ mamba deactivate
```
NOTE: The `imi_2_env` has all of the required packages for GCPy, plus some additional packages not used by GCPy.  So you can use `imi_2_env` for both the IMI and GCPy.
