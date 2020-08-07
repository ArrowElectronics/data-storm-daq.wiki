# Building the GSRD  

### _Under construction_  

### Linux Host Build System Setup  
Building the Software Reference Design requires a Linux host (native or Virtual Machine). If you are building using a Virtual Machine, it is recommended that you set the _Number of processor cores_ option in your Virtual Machine software settings to the maximum number available. For example, for a quad core CPU with hyper-threading, you would use a setting of 8. The `bitbake` task execution engine will run multiple processes in parallel, significantly reducing build times. The number of available processor cores is automatically detected and applied in the local.conf file used by the _Yocto_ build system.  
  
The currently supported and tested host build system Linux distributions for the Yocto Project 2.7:
| Yocto Project 2.7 Supported Distributions| Status |
|--|--|
| Ubuntu (16.04) |	16.04 - PASSED |  

### Using the Yocto Build Scripts  
Rebuilding the Golden System Reference Design (GSRD) User Manuals is accomplished by simply running 2 scripts:
* yocto-packages.sh - detects your host build system Linux distribution and installs a set of essential packages required by the Yocto Project 2.7
* yocto2.7-build - Yocto build script that allows you to build individual components or complete image for the Arrow SoCKit board (use --help to see available build options). The output of this script is a complete SD card image that can be copied to a micro SD card and used to boot the board.

### [Software Resources](https://github.com/ArrowElectronics/data-storm-daq/wiki/TEI0022-Software-Resources)
  

<br><br>  
#### [Return to DataStorm DAQ GSRD Documentation](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GSRD-Documentation)
#### [Return to Platform Table of Contents](https://github.com/ArrowElectronics/data-storm-daq/wiki#table-of-contents)