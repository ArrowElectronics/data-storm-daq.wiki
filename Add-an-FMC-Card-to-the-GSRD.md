An [FMC](https://en.wikipedia.org/wiki/FPGA_Mezzanine_Card) Card Reference Design takes the GSRD and adds specific hardware and software necessary for the appropriate functions of the FMC Card. This could generically apply to several different FMC cards.  This page, as an example, will provide the specific steps required on how to add an AD40xx FMC card to an existing GSRD design. __This section assumes that the reader has previously built a GSRD__ using the [steps described.](https://github.com/ArrowElectronics/data-storm-daq/wiki/Golden-System-Reference-Design-(GSRD))

The GSRD for the _Datastorm DAQ_ Board will start with the default GSRD and make the following modifications.

# Table of Contents

1. [Modify the GHRD](Modify-the-GHRD)
1. [Modify the Linux Kernel](Modify-the-Linux-Kernel)
1. [Modify the Linux Devicetree](Modify-the-Linux-Devicetree)
1. [Update the Bootable SD Card image](Update-the-Bootable-SD-Card-image)
1. [Power on and Boot the DataStorm DAQ with FMC Card](power-on-and-boot-the-datastorm-daq-with-fmc-card)
1. [Run the Demonstration](run-the-demonstration) 

After these steps are complete the user may wish to boot the DataStorm DAQ using the Bootable SD Card image. Follow the steps in the __AD40xx Platform Quick Start Guide__, starting [here](Install-Required-Hardware-(AD40xx)).

<br>

***  

**[Return - Developer Resources](https://github.com/ArrowElectronics/data-storm-daq/wiki#developer-resources)**