Download [osl2.0.3.2.tar.gz](http://www.fmrib.ox.ac.uk/~woolrich/osl2/osl2.0.3.2.tar.gz).

### Prerequisites

In order to use OSL, you must have FSL already installed - see [https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FslInstallation](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FslInstallation). 

When you start up OSL for the first time, a file `fsl_location.txt` will be created in your OSL directory (i.e. the path returned by the function `osldir()`). This file contains a list of locations for components of FSL, specifying where the binaries, libraries, and Matlab utilities are located. By default, OSL will look in some standard locations for FSL and use those if FSL is present. If FSL is in an unexpected location, an error will be raised, and you will need to specify the location of FSL manually. Edit `fsl_location.txt` to specify the directories on your system. 

You can also use this facility to specify which version of FSL you want to use, if you have multiple versions of FSL on your system.

There are some OSL functions that rely on Workbench. As with FSL, after you have run OSL for the first time,  you can edit `workbench_location.txt` to specify the location of Workbench on your system.

##### MATLAB version

Matlab R2014b and newer are fully supported. Matlab R2012b-R2014a have basic testing for processing, but there are known graphics incompatibilities. We have not tested functionality for versions of Matlab below R2012b.

### Getting started

You should have the following directory structure

	- osl
		- osl-core
		- ohba-external
		- HMM-MAR
		- GLEAN
		- MEG-ROI-nets
		- spm12
		- layouts
		- std_masks
		- parcellations

To start using OSL, add the `osl-core` folder to your path, and run `osl_startup`

### Check Installation

To check if there are any compatibility issues, add the `osl-core` folder to your path and run `osl_check_installation`

### Other information

- OSL includes its own version of SPM12 because we have made some changes to functions within SPM. Some functions in OSL may not work correctly if you use an unsupported version of SPM.
- For some additional troubleshooting information, see `osl/osl-core/README.md`

### Github Repository

The code for osl-core and owl-external is maintained via Github. See: 
[https://github.com/OHBA-analysis/osl-core](https://github.com/OHBA-analysis/osl-core)
and
[https://github.com/OHBA-analysis/osl-external](https://github.com/OHBA-analysis/osl-external)