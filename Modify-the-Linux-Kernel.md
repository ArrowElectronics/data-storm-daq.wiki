It is assumed that the reader has [previously built the Linux Kernel](https://github.com/ArrowElectronics/data-storm-daq/wiki/Linux-Kernel) for the GSRD and that the build environment has been sourced appropriately.

## Update the Kernel with provided Virtual Machine or Linux host.  
  
1. Edit [/home/soceds/datastorm_daq/linux/arch/arm/configs/socfpga_tei0022_arrow_ghrd_defconfig](https://github.com/ArrowElectronics/linux/blob/altera_4.19/arch/arm/configs/socfpga_tei0022_arrow_ghrd_defconfig)

        $ gedit /home/soceds/datastorm_daq/linux/arch/arm/configs/socfpga_tei0022_arrow_ghrd_defconfig

1. Add the following line to add driver support for the [AXI SPI ENGINE](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-FPGA-Architecture-SPI-Engine-AXI-Interface-Module)

    - CONFIG_SPI_AXI_SPI_ENGINE=y

1. Add the following line to add a driver to support the AD40xx series of precision converters

    - CONFIG_AD400X=y

1. Save /home/soceds/datastorm_daq/linux/arch/arm/configs/socfpga_tei0022_arrow_ghrd_defconfig
 
1. Set the defconfig

        $ cd ~/datastorm_daq/linux

        $ make socfpga_tei0022_arrow_ghrd_defconfig 
  
1. Build the kernel  
  
        $ make zImage  



<br><br>  
#### [Next - Modify the Linux Devicetree](https://github.com/ArrowElectronics/data-storm-daq/wiki/Modify-the-Linux-Devicetree)

#### [Return to - Modify the GHRD](Modify-the-GHRD)
#### [Return to - Add FMC interface support to the GSRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/Add-FMC-interface-support-to-the-GSRD)
