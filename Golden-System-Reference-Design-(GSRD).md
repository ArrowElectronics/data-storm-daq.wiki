# Golden System Reference Design (GSRD) Documentation 

# Table of Contents

1. [Overview](#overview) 
2. [Golden Hardware Reference Design (GHRD)](#golden-hardware-reference-design)
3. [Bootloader](#bootloader) 
4. [Linux Kernel](#linux-kernel)
5. [Linux Devicetree](linux-devicetree)
6. [Root File System](root-file-system)

## Overview  

The GSRD (Golden System Reference Design) provides a set of essential hardware and software system components that can be used as a known-good starting point for various custom user designs.

The GSRD for the _Datastorm DAQ_ Board consists of a 
* Golden Hardware Reference Design (GHRD)
* Bootloader, 
* Linux Kernel,
* Devicetree, 
* Root File System
* Example application programs  

   

## Golden Hardware Reference Design
  
The [Golden Hardware Reference Design (GHRD)](https://rocketboards.org/foswiki/Documentation/GSRDGhrd) for the DataStorm DAQ Board provides a starter reference design. It includes a _Platform Designer_ reference design that maps a number of HDL based FPGA peripherals to the HPS and the _Cortex-A9_ processors. This design is intended as a starting point for new designs.  

## Reference Design Block Diagram
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/ghrd_bd.png" width="800" /> 

<br><br>
Follow these steps to create and build the GHRD
1. [Acquiring top-level files](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-top-level-files)  
2. [Creating project framework](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-create-project)
3. [Creating Processor System](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-create-hps)
4. [Adding display IP](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-add-display)
5. [Making connections in Platform Builder](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-finish-qsys)
6. [Creating top-level design](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-create-top-level)
  
Use Quartus&reg; Prime Lite version 18.1. for the build. A full build should take between 25 to 60 minutes. 

The build will produce the following items:  

| File | Description |  
|------|-------------|
| .sof      |	SRAM Object File - FPGA programming file, resulted from compiling the FPGA hardware project   |  
| Handoff |	Folder containing a description of the hardware to be used by the Preloader Generator |  

  

<br><br>  

#### [Return to Platform Table of Contents](https://github.com/ArrowElectronics/data-storm-daq/wiki#table-of-contents)



