# Table of Contents

As a prerequisite the [hdl must be built](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-Build-HDL) and referenced when creating a custom version of uboot.

1. [Build with provided Virtual Machine](#build-with-provided-virtual-machine)
2. [Build with user Linux Host](#build-with-user-linux-host) 

## Build with provided Virtual Machine  
1. Open an embedded command shell   

        $ ./intelFPGA/18.0/embedded/embedded_command_shell.sh  
  
2. Launch bsp-editor  

        $ bsp-editor 
  
3. Create a new BSP  
  
        File --> New HPS BSP  

4. Reference the Preloader settings directory  

        Navigate to the hdl project hps_isw_handoff/system_bd_sys_hps sub directory. Select "Open", then select "OK".

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/hps_isw_handoff.png" width="400" hspace="50" /> 

5. Generate the Preloader 

        Select "Generate" to create the Preloader project. Select "Exit" to close bsp-editor.

6. Build Preloader

        $ cd <hdl repository>/hdl/project/adrv9002_fmc/tei0022/software/spl_bsp
        $ make  
  
7. preloader-mkpimage.bin is located in the spl_bsp directory 

8. Build uboot

        $ cd <hdl repository>/hdl/project/adrv9002_fmc/tei0022/software/spl_bsp
        $ make uboot
  
9. u-boot.img is located in the spl_bsp/uboot-socfpga directory
  
## Build with user Linux Host  
### a - Setting up the tool chain  
  
1. Download the [Intel SoC FPGA Embedded Development Suite](http://fpgasoftware.intel.com/soceds/18.0/?edition=standard&platform=linux&download_manager=dlm3)  
  

2. Follow the download and install instructions
 

### b - Building uboot  
  

1. Open an embedded command shell   

        $ ./intelFPGA/18.0/embedded/embedded_command_shell.sh  
  
2. Launch bsp-editor  

        $ bsp-editor 
  
3. Create a new BSP  
  
        File --> New HPS BSP  

4. Reference the Preloader settings directory  

        Navigate to the hdl project hps_isw_handoff/system_bd_sys_hps sub directory. Select "Open", then select "OK".

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/hps_isw_handoff.png" width="400" hspace="50" /> 

5. Generate the Preloader 

        Select "Generate" to create the Preloader project. Select "Exit" to close bsp-editor.

6. Build Preloader

        $ cd <hdl repository>/hdl/project/adrv9002_fmc/tei0022/software/spl_bsp
        $ make  
  
7. preloader-mkpimage.bin is located in the spl_bsp directory 

8. Build uboot

        $ cd <hdl repository>/hdl/project/adrv9002_fmc/tei0022/software/spl_bsp/
        $ make uboot
  
9. u-boot.img is located in the spl_bsp/uboot-socfpga directory
  
<br><br>

**[Next - Update the SD Card](https://github.com/ArrowElectronics/data-storm-daq/wiki/ARV9002-Platform-Build-Update-the-SD-Card)**

**[Return to Build the Example Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/ADRV9002-Platform-Build-the-Example-Design)**  
**[Return to ADRV9002 Platform User Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/ADRV9002-Platform-User-Guide)**  
