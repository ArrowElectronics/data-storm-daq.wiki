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
  

<br><br>  
#### [Return to Building the GHRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/Building-the-GHRD)
#### [Return to DataStorm DAQ GSRD Documentation](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GSRD-Documentation)
#### [Return to Platform Table of Contents](https://github.com/ArrowElectronics/data-storm-daq/wiki#table-of-contents)
