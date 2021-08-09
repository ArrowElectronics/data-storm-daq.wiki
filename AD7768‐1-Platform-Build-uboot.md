As a prerequisite the [hdl must be built](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768%E2%80%901-Platform-Build-HDL) and referenced when creating a custom version of uboot.

1. Open a shell(Ctrl+Alt+T)

1. Setup the environment for the Bootloader build. 

        $ ./intelFPGA_lite/18.1/embedded/embedded_command_shell.sh  
  
1. Launch bsp-editor  

        $ bsp-editor 
  
1. Create a new BSP  
  
        File --> New HPS BSP  

1. Reference the Preloader settings directory  

        Navigate to the /home/soceds/ad7768-1/hdl/projects/ad77681evb/tei0022/hps_isw_handoff/system_bd_sys_hps directory. 

        Select "Open", then select "OK".

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7768-1/hps_isw_handoff_ad7768-1.png" width="400" hspace="50" /> 

1. Generate the Preloader 

        Select "Generate" to create the Preloader project. Select "Exit" to close bsp-editor.

1. Build Preloader

        $ cd /home/soceds/ad7768-1/hdl/project/ad77681evb/tei0022/software/spl_bsp
        $ make  
  
1. preloader-mkpimage.bin is located in the spl_bsp directory 

1. Build uboot

        $ make uboot
  
1. u-boot.img is located in the spl_bsp/uboot-socfpga directory
  
 
<br>

***

**[Next - Build Linux / Devicetree](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768%E2%80%901-Platform-Build-Linux-&-the-Devicetree)**

OR

**[Next - Build no-OS](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768%E2%80%901-Platform-Build-no%E2%80%90OS)**

**[Return to Build the Example Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768‐1-Platform-Build-the-Example-Design)**  
**[Return to AD7768-1 Platform User Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768‐1-Platform-User-Guide)**  
