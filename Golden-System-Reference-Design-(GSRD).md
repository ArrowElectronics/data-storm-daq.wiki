# Golden System Reference Design (GSRD) Documentation 

# Table of Contents

1. [Overview](#overview) 
2. [Golden Hardware Reference Design (GHRD)](#golden-hardware-reference-design-(ghrd))

## Overview  

The GSRD (Golden System Reference Design) provides a set of essential hardware and software system components that can be used as a known-good starting point for various custom user designs.

The GSRD for the _Datastorm DAQ_ Board consists of a 
* Golden Hardware Reference Design (GHRD)
* [Bootloader](), 
* [Linux Kernel](), 
* [Root File System]()
* Example application programs  

The following pages demonstrate the steps necessary to create a bootable Linux system on the DataStorm DAQ board.
    

## Golden Hardware Reference Design (GHRD)
  
The [Golden Hardware Reference Design (GHRD)](https://rocketboards.org/foswiki/Documentation/GSRDGhrd) for the DataStorm DAQ Board provides a starter reference design. It includes a _Platform Designer_ reference design that maps a number of HDL based FPGA peripherals to the HPS and the _Cortex-A9_ processors. This design is intended as a starting point for new designs.  

## Building the Hardware Reference Design

The steps described below are for building the Hardware Reference Design using Quartus&reg; Prime version 18.1. \
In the future, Makefile and .tcl scripts will be available to speed up this process.

## _Under construction_ 
  
# Compile Hardware Design  

## Overview  

This page demonstrates how to compile the FPGA Hardware design that is delivered as part of the GSRD release.  

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/GHRD%20build.PNG"  width="450" hspace="40">  


The compilation will produce the following items:  

| File | Description |  
|------|-------------|
| .sof      |	SRAM Object File - FPGA programming file, resulted from compiling the FPGA hardware project   |  
| .sopcinfo |	SOPC Info File - containing a description of the hardware to be used by Device Tree Generator |  
| .svd	| System View Description File - describes the hardware for the Intel debugger |  
| Handoff |	Folder containing a description of the hardware to be used by the Preloader Generator |  

## Reference Design Block Diagram
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/ghrd_bd.png" width="800" /> 

## Steps to build the design
1. [Acquiring top-level files](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-top-level-files)  
2. [Creating project framework](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-create-project)
3. [Creating Processor System](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-create-hps)
4. [Adding display IP](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-add-display)
5. [Making connections in Platform Builder](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-finish-qsys)
6. [Creating top-level design](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-create-top-level)
  
<br><br>  

A full build should take between 25 to 60 minutes.
  


  

<br><br>  

#### [Return to Platform Table of Contents](https://github.com/ArrowElectronics/data-storm-daq/wiki#table-of-contents)



