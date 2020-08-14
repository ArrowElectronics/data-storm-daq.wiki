# GSRD Documentation - Datastorm DAQ  

## Overview  

The GSRD (Golden System Reference Design) provides a set of essential hardware and software system components that can be used as a known-good starting point for various custom user designs.

The GSRD for the _Datastorm DAQ_ Board consists of a [Bootloader](), [Linux Kernel](), [Root File System](), and example application programs.  It steps through what is necessary to build Linux, the [device tree]() and the components required to [boot]() the [_ARM HPS_ (Hard Processor System)]() to Linux. Components of the [_BSP_ (Board Support Package)]() layer make use of outputs from the Hardware Design (compiled separately).  The BSP is essential code code for that will make the HPS device work with the computer's OS (operating system). The BSP contains a small program called a boot loader or boot manager that places the OS and device drivers into memory. The contents/components of the BSP depend on the particular hardware and OS.
- Hardware components (precompiled):
  - Handoff files
  - FPGA programming file (.rbf)
- Software components:
  - Device Tree and Device Tree Overlay (.dtb and .dtbo)
  - U-Boot _v2019.04???_ (with preloader)
  - Linux Kernel _v4.14.130-ltsi???_ (zImage)
    

## [Building the GHRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/Building-the-GHRD)  
   > An important part of the GSRD is the _Golden Hardware Reference Design_ (GHRD).  It provides a starter reference design for the Datastorm DAQ board. The GHRD includes a _Platform Designer_ reference design that maps a number of HDL based FPGA peripherals to the HPS and the Cortex-A9 processors. This design is intended as a working starting point for new designs.  


## [Building the GSRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/Building-the-GSRD)  
  


  

<br><br>  

#### [Return to Platform Table of Contents](https://github.com/ArrowElectronics/data-storm-daq/wiki#table-of-contents)



