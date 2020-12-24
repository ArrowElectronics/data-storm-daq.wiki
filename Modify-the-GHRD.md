# Table of Contents

The user can either __Create the Design__ from scratch or __Use the Completed Design__

Follow these steps to add an AD40xx FMC Evaluation card to the GHRD

1. [Overview](#overview)
1. Create the Design
    1. [Build GHRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/Golden-Hardware-Reference-Design). If already built, skip to step ii              
    1. [Adding AD40xx SPI IP](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-add-ad40xx-spi)
1. [Use the Completed Design](use-the-completed-design)

# Overview
  
The DataStorm DAQ supports the addition of [FMC](https://en.wikipedia.org/wiki/FPGA_Mezzanine_Card) plug in cards. The reader can modify the GHRD to support FMC card functionality. As an example these pages will show how to modify the GHRD to support an AD40xx FMC Evaluation Card. The Diagram below shows how additional functional blocks are added to the [Platform Designer](https://www.youtube.com/watch?v=d43Pqc_IZpg) project to support the AD40xx.

## Reference Design Block Diagram
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/ad40xx_bd.png" width="700" /> 

<br>

# Use the Completed Design

## Acquiring Source Files    
  
- Open a shell (Ctrl+Alt+T)

- navigate to the datastorm_daq directory  
  
        $ cd ~/datastorm_daq
  
- clone the HDL repository 

        $ git clone https://github.com/ArrowElectronics/hdl.git 

  
- then do the following to update the files in the working tree...  

        $ cd hdl  
        $ git checkout R18.1_TE_DSD_1.3

- copy the completed files to the partial source directory

        $ cp -R ~/datastorm_daq/hdl/projects/arrow_ghrd/tei0022/complete_design/ghrd_ad40xx/* ~/datastorm_daq/hdl/projects/arrow_ghrd/tei0022/partial_source


<br>  

**[Return - FMC Card Reference Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/FMC-Card-Reference-Design)**

**[Next   - Modify the Linux Kernel](https://github.com/ArrowElectronics/data-storm-daq/wiki/Modify-the-Linux-Kernel)**
