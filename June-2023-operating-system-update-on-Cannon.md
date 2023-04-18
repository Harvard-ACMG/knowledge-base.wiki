## Overview

### What is happening?

The operating system on Cannon is slated to be replaced during the annual powerdown from June 5-8, 2023.  As FAS Research Computing wrote:

> As part of our [June 5-8, 2023 MGHPCC Downtime](https://www.rc.fas.harvard.edu/blog/2023-downtime/), FASRC will be upgrading the cluster operating system from CentOS 7 to RockyLinux 8. Details as to why the transition is taking place are provided on the [downtime page](https://www.rc.fas.harvard.edu/blog/2023-downtime/).

### Why is this happening?

The current CentOS 7 operating system is going out of support in 2023.  If you want to know the nitty-gritty details, [see this post](https://www.theregister.com/2021/01/26/killing_centos/#:~:text=Interview%20Brian%20Exelbierd%2C%20responsible%20for,refused%20to%20invest%20in%20it). 
TL;DR: RedHat Linux was acquired by IBM, and didn't want to support the open-source CentOS project any longer.

FASRC has chosen to install [RockyLinux](https://phoenixnap.com/kb/rocky-linux-vs-centos) 8.7 as the successor operating system to CentOS.  RockyLinux is a stable fork of RedHat Linux and is bitwise identical with CentOS7.

### How does the OS switch affect me?

All of the software modules (e.g. compilers, netCDF versions, MPI versions, etc.) that you have been currently using under CentOS will no longer work under RockyLinux.  You will need to use updated software modules instead.  See below for details.

FASRC has built some of the most common software modules that we need to run GEOS-Chem.  Other packages that you may need will have to be built using the Spack package manager.  The GEOS-Chem Support Team will create a Spack build for commonly-used software packages.

If you have built one or more Conda environments for Python packages, you will need to rebuild these for RockyLinux.

### Should I panic?

NO! Rest easy, the local GEOS-Chem Support Team has been testing GEOS-Chem and GCHP with the new software modules in order to ensure that these will work under RockyLinux.  Results will be posted below.

FASRC also plans to release a Singularity container with the prior CentOS 7 environment.  This may be useful for you if you need to keep backwards compatibility with code that was compiled before the switchover.

### Can I test my own software on RockyLinux before the switchover?

YES!  FASRC has created a RockyLinux test cluster (`rockylogin.rc.fas.harvard.edu`) that you can use for testing.  See the RockyLinux transition guide here: https://docs.rc.fas.harvard.edu/kb/rocky-8-transition-guide/.  Also see the list of modules that the GEOS-Chem Support Team has tested 

## Modules tested with GEOS-Chem under Rocky Linux

GEOS-Chem and GCHP have been compiled using the following software modules:

### With GNU Compiler Collection 10.2.0

Use these commands:

### With GNU Compiler Collection 12.2.0

### Environment files

The GEOS-Chem Support Team has created a new branch named `rocky-linux` in the [cannon-env repository](https://github.com/Harvard-ACMG/cannon-env) containing new environment files for 

```console
git pull -b rocky-linux https://github.com/Harvard-ACMG/cannon-env
```
