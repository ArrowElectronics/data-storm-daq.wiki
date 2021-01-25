Complex application class processors, such as the Cortex-A9 found in the Cyclone V SoC FPGA, require a [bootloader](https://en.wikipedia.org/wiki/Das_U-Boot) to boot from reset. The Hard Processor System (HPS) boot flow is described [here](https://rocketboards.org/foswiki/Documentation/GSRDBootFlow). Instructions are provided below for creating a custom Preloader or Secondary Program Loader (SPL) and [U-Boot](https://www.denx.de/wiki/U-Boot) bootloader.

As a prerequisite the hdl must be built and referenced when creating a custom version of U-Boot. A hardware to software handoff folder is created during the hdl build process. This folder is referenced during the bootloader build process and is used to convey specific HPS selections made in Platform Designer during the Bootloader build process. An example of this would be to indicate which peripherals (UART, USB, Ethernet etc) were enabled or how the HPS PLLs should be configured (based on the selected clock values).

# Build the Bootloader

1. Open a shell (Ctrl+Alt+T)

1. Setup up the environment for the Bootloader build. Ignore the DS-5 installation warning. It will not be utilized here.

        $ ~/intelFPGA_lite/18.1/embedded/embedded_command_shell.sh  
  
1. Launch bsp-editor  

        $ bsp-editor 
  
1. Create a new BSP  
  
        File --> New HPS BSP  

1. Reference the Preloader settings directory  

        Navigate to the /home/soceds/datastorm_daq/hdl/projects/arrow_ghrd/tei0022/partial_source/hps_isw_handoff/system_bd_sys_hps directory. 

        Select "Open", then select "OK".

   <img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/hps_isw_handoff_ghrd2.png" width="600" hspace="50" /> 

1. Generate the Preloader 

        Select "Generate" to create the Preloader project. Select "Exit" to close bsp-editor.

1. Build Preloader

   Return to the Embedded Command Shell and enter the following:

        $ cd /home/soceds/datastorm_daq/hdl/projects/arrow_ghrd/tei0022/partial_source/software/spl_bsp

        $ make  
  
1. The newly created preloader-mkpimage.bin is now located in the spl_bsp directory 

1. Build uboot

        $ make uboot
  
1. The newly created u-boot.img is now located in the spl_bsp/uboot-socfpga directory
  

<br>  

***

<br>

**[Next - Build Linux Kernel](https://github.com/ArrowElectronics/data-storm-daq/wiki/Linux-Kernel)**  
**[Return to Golden Hardware Reference Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/Golden-Hardware-Reference-Design)**  
**[Return - GSRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/Golden-System-Reference-Design-(GSRD))**
