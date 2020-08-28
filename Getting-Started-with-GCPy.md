This page describes the installation process for GCPy and how to test to make sure GCPY is installed correctly. 

* [Installing GCPy](#install_general)
    * [Software Prerequisites](#reqs)
    * [Installing normally through Conda (for non-developers)](#install_regular)
    * [Installing in development mode through Conda-build (for developers)](#install_dev)
    * [Manual install using source code (pre-1.0.0)](#install_old)
* [Testing your installation](#testing)

<a name="install_general"/>

## Installing GCPy

GCPy and its dependencies can be installed using [Conda](https://github.com/conda/conda) in either standard user mode (allow Conda to handle installation without Git support) or development mode using Conda and [Conda-build](https://github.com/conda/conda-build) (install from a Git clone). You can also manually install GCPy using a clone of the source code, but this option requires you to add the package to your `PYTHONPATH` manually and to install properly versioned dependencies on your own.

<a name="reqs"/>

### Software Prerequisites

The only essential software package you need before installing GCPy is a distribution of the Conda package manager, which is used to install GCPy and its dependencies. It is also highly recommended that you create an environment in Conda for working with GCPy. Steps to setup Conda are described below:

1. Install [Miniconda or Anaconda](https://github.com/conda/conda). Miniconda is much more lightweight and functions perfectly well for GCPy purposes, while Anaconda automatically includes many extra packages that are not directly relevant to GCPy. 
2. After installing Miniconda or Anaconda, create a Conda environment for using GCPy. The basic usage (also found on the [Conda Github hompeage](https://github.com/conda/conda)) is:

    ```bash
    # Create a Conda environment for working with GCPy
    conda create -n gcpy_env
    
    # Activate (enter) your new Conda environment
    $ source activate gcpy_env #Linux / MacOS
    > activate gcpy_env        #Windows

    # Deactivate (exit) your Conda environment
    $ source deactivate #Linux / MacOS
    > deactivate        #Windows
    ```
From within your Conda environment, you can follow the instructions on [Installing normally through Conda (if you don't plan on developing GCPy)](#install_regular) or [Installing in development mode through Conda-build (for developers)](#install_dev).

#### Python dependencies
Conda handles the installation of all dependencies for GCPy automatically. The list of Python packages used by GCPy (not including sub-dependencies) that are installed by Conda includes:
- [Python >= 3.6](https://www.python.org/)
- [cartopy](https://scitools.org.uk/cartopy/docs/latest/)
- [matplotlib](https://matplotlib.org/)
- [numpy](http://www.numpy.org/)
- [scipy](http://www.scipy.org/)
- [xarray](http://xarray.pydata.org)
- [xesmf](https://xesmf.readthedocs.io)
- [esmpy](https://www.earthsystemcog.org/projects/esmpy/)
- [pypdf2](https://pythonhosted.org/PyPDF2/)
- [joblib](https://joblib.readthedocs.io/en/latest/)
- [xbpch](https://github.com/darothen/xbpch)
- [pandas](https://pandas.pydata.org/docs/)

A full list of package version requirements can be found in `requirements.txt`.

<a name="install_regular"/>

### Installing GCPy for non-developers using Conda

GCPy is available through the `conda-forge` channel under the name `geoschem-gcpy`. Installing GCPy in your Conda environment can be done with a single command:

```bash
conda install geoschem-gcpy
```

Conda will handle the installation of all dependencies and sub-dependencies for GCPy, which includes many Python packages and several non-Python packages.

<a name="install_dev"/>

### Installing GCPy in development mode through Conda-build (for developers) (TODO: Test to ensure conda develop functions correctly, else will need to instruct developers to manually install non-Python dependencies through Conda and then follow instructions in [this comment](https://github.com/conda/conda-build/issues/1992#issuecomment-322588270)).

If you wish to make changes to the GCPy source code with the goal of contributing to GCPy development, you will need to install GCPy from a clone of the GCPy Git repository:

```bash
git clone https://github.com/geoschem/gcpy.git
cd gcpy
```

Conda/PyPi will handle the installation of dependencies when you install from this clone and will point all GCPy links to this directory.

TODO: Figure out whether conda develop functions correctly and adjust instructions accordingly

<a name="install_old"/>

### Manual install using source code (pre-1.0.0)

Versions of GCPy prior to 1.0.0 do not support installation through Conda. However, you can still use Conda to install requisite dependencies by [creating a Conda environment from the sample environment file](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#creating-an-environment-from-an-environment-yml-file) at `docs/environment.yml`. Then clone the GCPy repository using `git clone https://github.com/geoschem/gcpy.git`. You will also need to add the GCPy directory to the Python path using `export PYTHONPATH=/path/to/gcpy:$PYTHONPATH`, where `/path/to/gcpy/` is the top-level directory of the GCPy repository.

<a name="testing"/>

## Testing your GCPy installation

Once you've installed GCPy using one of the methods installed above, you should make sure the package functions correctly. From within your Conda environment, type:

```
$    python
>>>  import gcpy
```

If no errors appear, congratulations! GCPy is probably properly installed. If you run into any problems, feel free to open an issue at [the GCPy Issues page on Github](https://github.com/geoschem/gcpy/issues).
