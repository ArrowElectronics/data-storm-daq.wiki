## _Under construction_ 
  
# Compile Hardware Design  

Overview  

This page demonstrates how to compile the FPGA Hardware design that is delivered as part of the GSRD release.  

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/GHRD%20build.PNG"  width="450" hspace="40">  


The compilation will produce the following items:  

| File | Description |  
|------|-------------|
| .sof      |	SRAM Object File - FPGA programming file, resulted from compiling the FPGA hardware project   |  
| .sopcinfo |	SOPC Info File - containing a description of the hardware to be used by Device Tree Generator |  
| .svd	| System View Description File - describes the hardware for the _**DS-5???**_ debugger |  
| Handoff |	Folder containing a description of the hardware to be used by the Preloader Generator |  


# Steps to build the design
1. [Acquiring top-level files](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-top-level-files)  
2. [Creating project framework](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-create-project)
3. [Creating Processor System](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-create-hps)
4. [Adding display IP](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-add-display)
5. [Making connections in Platform Builder](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-finish-qsys)
6. [Creating top-level design](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-create-top-level)
  
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/ghrd_bd.png" width="800" /> 


<br><br>  
#### [Return to Building the GHRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/Building-the-GHRD)
#### [Return to DataStorm DAQ GSRD Documentation](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GSRD-Documentation)
#### [Return to Platform Table of Contents](https://github.com/ArrowElectronics/data-storm-daq/wiki#table-of-contents)
