An FMC Card Reference Design takes the GSRD and adds specific hardware and software necessary for the appropriate functions of the FMC Card. This page will provide the specific steps required to add an AD40xx FMC card to an existing GSRD design. This section assumes that the reader has previously built a GSRD using the [steps described.](https://github.com/ArrowElectronics/data-storm-daq/wiki/Golden-System-Reference-Design-(GSRD))

The GSRD for the _Datastorm DAQ_ Board will start with the default GSRD and make the following modifications.

# Table of Contents

1. [Modify the GHRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/Modify-the-GHRD)
2. [Modify the Linux Kernel](https://github.com/ArrowElectronics/data-storm-daq/wiki/Modify-the-Linux-Kernel)
3. [Modify the Linux Devicetree](https://github.com/ArrowElectronics/data-storm-daq/wiki/Modify-the-Linux-Devicetree)
4. [Update the Bootable SD Card image](https://github.com/ArrowElectronics/data-storm-daq/wiki/Update-the-Bootable-SD-Card-image)

After these steps are complete the user may wish to boot the DataStorm DAQ using the Bootable SD Card image. Follow the steps in the AD40xx Platform Quick Start Guide(AD40xx-Platform-Quick-Start-Guide), starting [here](Install-Required-Hardware-(AD40xx)).

<br>

**[Return - Developer Resources](https://github.com/ArrowElectronics/data-storm-daq/wiki#developer-resources)**