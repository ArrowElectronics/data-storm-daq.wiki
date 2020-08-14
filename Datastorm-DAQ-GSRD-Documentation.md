# GSRD Documentation - Datastorm DAQ

## Overview  

The GSRD (Golden System Reference Design) provides a set of essential hardware and software system components that can be used as a starting point for various custom user designs.  

The GSRD for the Datastorm DAQ Board consists of a Yocto BSP layer used to build the components required to boot the ARM HPS (Hard Processor System) to Linux. Components of the BSP layer make use of outputs from the Hardware Design (compiled separately).
- Hardware components (precompiled):
  - Handoff files
  - FPGA programming file (.rbf)
- Software components:
  - Device Tree and Device Tree Overlay (.dtb and .dtbo)
  - U-Boot _v2019.04???_ (with preloader)
  - Linux Kernel _v4.14.130-ltsi???_ (zImage)

## [Building the GHRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/Building-the-GHRD)  
* An important part of the GSRD is the _Golden Hardware Reference Design_ (GHRD).  It provides a starter reference design for the Datastorm DAQ board. The GHRD includes a _Platform Designer_ reference design that maps a number of HDL based FPGA peripherals to the HPS and the Cortex-A9 processors. This design is intended as a starting point for new designs

## [Building the GSRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/Building-the-GSRD)  
  


  

<br><br>  

#### [Return to Platform Table of Contents](https://github.com/ArrowElectronics/data-storm-daq/wiki#table-of-contents)



