# Building the GSRD  

### _Under construction_  

_(should yocto be changed to angstrom here? I can't remember what the latest is now with intel.  A lot of the text here is a placeholder, its meant to get a feeling of the flow)_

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


Create a Yocto build directory:  

    $ cd ~   
    $ mkdir -p work/sockit && cd work/sockit  

Install required packages:  

    $ wget https://raw.githubusercontent.com/arrow-socfpga/build-scripts/gsrd-19.1/yocto-packages.sh --no-check-certificate  
    $ chmod +x yocto-packages.sh  
    $ sudo ./yocto-packages.sh  
  
Download and Run the Yocto Build Script:  

     $ wget https://raw.githubusercontent.com/arrow-socfpga/build-scripts/gsrd-19.1/yocto2.7-build --no-check-certificate  
     $ chmod +x yocto2.7-build  
 
To see all available build options:  

     $ ./yocto2.7-build --help  
 
To build the default minimal image for the Arrow SoCKit board:  

     $ ./yocto2.7-build -i minimal  

To build a fully featured image for the Arrow SoCKit board:  

    $ ./yocto2.7-build -i console  
 
If the build _errors out_, please rerun the build command.  

Follow the instructions displayed in the terminal console after the build is complete to copy the generated image to your SD card.  

The complete build will take approximately a few hours or longer depending on your host system specifications.  

### Modifying the GSRD (Customizing the Yocto BSP)  
The Hardware Reference Design is provided as a starting point to demonstrate the hardware features and peripherals available on the board. It is likely that you will want to generate a custom hardware design or modify the provided reference design to accomplish your design goals. Refer to the _Building a Custom Hardware Design_, or _Modifying the Reference Design_ on the Hardware page. Once your hardware design is complete, you will need to make some modifications to the DataStorm DAQ Yocto BSP layer to include the hardware components in the software system build.  


#### [Software Resources](https://github.com/ArrowElectronics/data-storm-daq/wiki/TEI0022-Software-Resources)  _Will likely remove/replace this link or tweak the content at the other end_
  

<br><br>  
#### [Return to DataStorm DAQ GSRD Documentation](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GSRD-Documentation)
#### [Return to Platform Table of Contents](https://github.com/ArrowElectronics/data-storm-daq/wiki#table-of-contents)