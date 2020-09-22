# Modify and build the Device Tree 

1. View the linux/arch/arm/boot/dts/socfpga_cyclone5_tei0022_arrow_ghrd.dts Device Tree. Search for the keyword uncomment. Remove the comments around those section of code to enable them to be added to the tree. The reader will notice that the additional text enables a spi_engine source clock, the axi_spi_engine and an rx-dma used to transmit converter samples. Save the file once the modifications have been made.

2. Build the modified device tree blob  

        $ make socfpga_cyclone5_tei0022_arrow_ghrd.dtb 


<br><br>  
#### [Next - Update the Bootable SD Card image](https://github.com/ArrowElectronics/data-storm-daq/wiki/Update-the-Bootable-SD-Card-image)
#### [Return to FMC Card Reference Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/FMC-Card-Reference-Design)
