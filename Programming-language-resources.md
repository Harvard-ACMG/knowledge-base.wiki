## Fortran
Many numerically-intensive science applications (such as GEOS-Chem) are written in Fortran, which generates highly-optimized executables suitable for running on HPC installations. There are several Fortran compilers available, but we recommend the GNU Fortran (aka gfortran), which is open-source, and therefore suitable for running in cloud computing environments.

  - [_GNU Fortran Compiler_ page on the GEOS-Chem wiki](http://wiki.geos-chem.org/GNU_Fortran_compiler)
  - [_Intel Fortran Compiler_ page on the GEOS-Chem wiki](http://wiki.geos-chem.org/Intel_Fortran_Compiler)
  - [FortranTutorial.com](http://www.fortrantutorial.com/)
  - [_Introduction to Modern Fortran_ (by Cambridge Univ, UK)](http://people.ds.cam.ac.uk/nmm1/Fortran/index.html)
  - [Fortran tutorial (by Victor Decyk, UCLA](http://exodus.physics.ucla.edu/Fortran95/PSTIResearchLecSeries1.html)
  - [_Fortran 90 for the Fortran 77 programmer_](https://www.nsc.liu.se/~boein/f77to90/f77to90.html)
  - [_Using OpenMP parallelization with Fortran_ (by openmp.org)](http://openmp.org/wp/2008/11/sc08-openmp-hands-on-tutorial-available/)
  - [*Degenerate Conic* blog by Jacob Williams -- interesting Fortran developments](http://degenerateconic.com/)

## Python

We use GCPy and other Python code to analyze and visualize output from GEOS-Chem simulations.  Python, which is open-source, contains many packages that are suitable for scientific applications.  Please also see our [list of Python tools for GEOS-Chem](http://wiki.geos-chem.org/Python_tools_for_use_with_GEOS-Chem).

### Installing your own Python environments

By default `mamba` (a fast replacement for the `conda` package manager) installs your packages in your home directory under `~/.conda`. While a safe place to keep this data it is also very low performance due to filesystem latency. It also makes it hard to share your Python environments with other people on the cluster.

You can tell mamba to install to a different location.  We recommend using your holylabs directory space (e.g. `/n/jacob_lab/Lab/seasfs01/Users/YOUR-USERNAME`) as it should have very low latency.  Follow these steps:

1. Make sure that the Python 3.10.9 module is loaded into your Linux environment.  This also loads the `mamba` package manager.

   ```console
   module list python

   Currently Loaded Modules Matching: python
     1) module load python/3.10.9-fasrc01
   ```
   If python is not loaded, then type:
   ```console
   $ module load python/3.10.9-fasrc01
   ```

2. Create the following directory:
   ```console
   $ cd /n/jacob_lab/Lab/seasfs01/Users/YOUR-USERNAME
   $ mkdir -p mamba
   ```
3. Add the following environment variables to your `~/.my_personal_settings` or `~/.bash_aliases` file (whichever one you have):

   ```bash
   # Specify installation path for Python packages and environments
   export CONDA_PREFIX="/n/jacob_lab/Lab/seasfs01/Users/YOUR-USERNAME/mamba"
   export CONDA_ENVS_PATH="${CONDA_PREFIX}/envs"
   export CONDA_PKGS_DIRS="${CONDA_PREFIX}/pkgs"
   ```

4. Apply the changes by typing one of these commands:
   ```console
   $ source ~/.my_personal_settings   # If you have a ~/.my_personal_settings file
   $ source ~/.bash_aliases           # If you have a ~/.bash_aliases file
   ```
  
5. Create the environment.  We recommend using a YAML configuration file (such as 

   ```console
   $ mamba env create -n ENV-NAME --file=CONFIG-FILE-NAME
   ```
   where `ENV-NAME` is the name of your Python environment and `CONFIG-FILE-NAME` is the name of a YAML configuration file containing a list of packages to be installed.  If you don't have a configuration file, you can modify an existing configuration file ([such as the `environment.yml` file that ships with GCPy](https://github.com/geoschem/gcpy/blob/main/docs/environment_files/environment.yml)).

6. To activate the environment, type:

   ```console
   $ conda activate ENV-NAME
   ```
   and to deactivate the environment, type:
   ```console
   $ conda deactivate
   ``` 

### Recreating a Conda environment

Follow these instructions to recreate a Conda environment on a new machine.

1. Activate your current Conda environment and export the package list to a YAML file:
   ```console
   $ conda activate my-env
   $ conda env export > my-environment.yml
   $ conda deactivate
   ```

2. Log into the new machine and transfer the `my-environment.yml` file there.  Then use the following commands:
   ```console
   $ conda create --name my-env
   $ conda activate my-env
   $ conda env update --name root --file my-environment.yml
   $ conda deactivate my-env
   ```
3. Delete your original conda environment on the old machine (if necessary):
   ```console
   $ conda remove --name my-env --all
   ```

## Matlab
Group members: Feel free to add Need links here.
