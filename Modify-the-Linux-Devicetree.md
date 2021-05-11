# Modify and build the Device Tree 

1. Edit the [/home/soceds/datastorm_daqlinux/arch/arm/boot/dts/socfpga_cyclone5_tei0022_03_arrow_ghrd.dts](https://github.com/ArrowElectronics/linux/blob/altera_4.19/arch/arm/boot/dts/socfpga_cyclone5_tei0022_03_arrow_ghrd.dts) [device tree](https://en.wikipedia.org/wiki/Device_tree#:~:text=In%20computing%2C%20a%20device%20tree,the%20buses%20and%20the%20peripherals.).

        $ gedit /home/soceds/datastorm_daq/linux/arch/arm/boot/dts/socfpga_cyclone5_tei0022_03_arrow_ghrd.dts

Search for the keywords **_uncomment_**. Remove the comments around those sections of code to enable them to be added to the tree. The reader will notice that the additional text enables a _spi_engine_ source clock, the _axi_spi_engine_ and an _rx-dma_ used to transmit converter samples. Save the file once the modifications have been made.

2. Build the modified device tree blob  

        $ make socfpga_cyclone5_tei0022_03_arrow_ghrd.dtb 


<br><br>  
#### [Next - Update the Bootable SD Card image](https://github.com/ArrowElectronics/data-storm-daq/wiki/Update-the-Bootable-SD-Card-image)
#### [ Return to - Modify the Linux Kernel](Modify-the-Linux-Kernel)
#### [ Return to - Add FMC interface support to the GSRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/Add-FMC-interface-support-to-the-GSRD)
