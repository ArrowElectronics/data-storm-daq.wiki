# Table of Contents

As a prerequisite the [hdl must be built](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-Build-HDL) and referenced when creating a custom version of uboot.

1. Open an embedded command shell   

        $ ./intelFPGA_lite/18.1/embedded/embedded_command_shell.sh  
  
2. Launch bsp-editor  

        $ bsp-editor 
  
3. Create a new BSP  
  
        File --> New HPS BSP  

4. Reference the Preloader settings directory  

        Navigate to the /home/soceds/ad40xx/hdl/projects/ad40xx_fmc/tei0022/hps_isw_handoff/system_bd_sys_hps directory. 

        Select "Open", then select "OK".

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/hps_isw_handoff.png" width="400" hspace="50" /> 

5. Generate the Preloader 

        Select "Generate" to create the Preloader project. Select "Exit" to close bsp-editor.

6. Build Preloader

        $ cd <hdl repository>/hdl/project/ad40xx_fmc/tei0022/software/spl_bsp
        $ make  
  
7. preloader-mkpimage.bin is located in the spl_bsp directory 

8. Build uboot

        $ cd <hdl repository>/hdl/project/ad40xx_fmc/tei0022/software/spl_bsp
        $ make uboot
  
9. u-boot.img is located in the spl_bsp/uboot-socfpga directory
  
**[Next - Update the SD Card](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-Build-Update-the-SD-Card)**

**[Return to Build the Example Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-Build-the-Example-Design)**  
**[Return to AD40xx Platform User Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-User-Guide)**  
