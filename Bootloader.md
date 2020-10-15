Complex application class processors, such as the Cortex-A9 found in the Cyclone V SoC FPGA, require a [bootloader](https://en.wikipedia.org/wiki/Das_U-Boot) to boot from reset. The Hard Processor System (HPS) boot flow is described [here](https://rocketboards.org/foswiki/Documentation/GSRDBootFlow). Instructions are provided below for creating a custom Preloader or Secondary Program Loader (SPL) and [U-Boot](https://www.denx.de/wiki/U-Boot) bootloader.

As a prerequisite the [hdl must be built](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-Build-HDL) and referenced when creating a custom version of U-Boot. A hardware to software handoff folder is created during the hdl build process. This folder is referenced during the bootloader build process and is used to convey specific HPS selections made in Platform Designer during the Bootloader build process. An example of this would be to indicate which peripherals (UART, USB, Ethernet etc) were enabled or how the HPS PLLs should be configured (based on the selected clock values).

# Table of Contents

1. [Copy the handoff folder to the Virtual Machine or Linux Host](#copy-the-handoff-folder-to-the-virtual-machine-or-linux-host)
2. [Build with provided Virtual Machine](#build-with-provided-virtual-machine)
3. [Build with user Linux Host](#build-with-user-linux-host) 

## Copy the handoff folder to the Virtual Machine or Linux Host

The [hdl must be built](https://github.com/ArrowElectronics/data-storm-daq/wiki/Golden-Hardware-Reference-Design) prior to building the Bootloader and the handoff folder must be copied from the Windows machine to either the Linux Virtual Machine or Linux host.

### Copy the handoff folder

Open Windows Explorer and navigate to the C:/Projects/hdl/projects/arrow_ghrd/tei0022/ghrd folder

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/hps_isw_handoff_copy.png" width="400" hspace="50" />

Select the hps_isw_handoff folder. Press the copy option.

### Paste the handoff folder to the Virtual Machine

1. Open a terminal

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/terminal.png" width="200" hspace="50" />

2. Use the terminal to create the projects/arrow_ghrd folder        

        $ mkdir projects && cd projects && mkdir arrow_ghrd

3. Open a file viewer and navigate to the projects/arrow_ghrd folder. Right mouse click in the file viewer and select Paste.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/paste_hps_handoff.png" width="400" hspace="50" />

### Paste the handoff folder to a Linux host

1. Paste the handoff folder onto a USB drive.

2. Plug the USB drive into the Linux host. Copy the handoff folder on the USB drive.

3. Open a terminal

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/terminal.png" width="200" hspace="50" />

4. Use the terminal to create the projects/arrow_ghrd folder        

        $ mkdir projects && cd projects && mkdir arrow_ghrd

5. Open a file viewer and navigate to the projects/arrow_ghrd folder. Right mouse click in the file viewer and select Paste.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/paste_hps_handoff.png" width="400" hspace="50" />


## Build with provided Virtual Machine  
1. Setup up the environment for the Bootloader build. Type at the terminal prompt. 

        $ ./intelFPGA/18.0/embedded/embedded_command_shell.sh  
  
2. Launch bsp-editor  

        $ bsp-editor 
  
3. Create a new BSP  
  
        File --> New HPS BSP  

4. Reference the Preloader settings directory  

        Navigate to the /home/soceds/projects/arrow_ghrd/hps_isw_handoff/system_bd_sys_hps sub directory. Select "Open", then select "OK".

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/hps_isw_handoff_ghrd1.png" width="400" hspace="50" /> 

5. Generate the Preloader 

        Select "Generate" to create the Preloader project. Select "Exit" to close bsp-editor.

6. Build Preloader

        $ cd <folder where bsp-editor was invoked from>/software/spl_bsp
        $ make  
  
7. preloader-mkpimage.bin is located in the spl_bsp directory 

8. Build uboot

        $ cd <folder where bsp-editor was invoked from>/software/spl_bsp
        $ make uboot
  
9. u-boot.img is located in the spl_bsp/uboot-socfpga directory
  
## Build with user Linux Host  
### a - Setting up the tool chain  
  
1. Download the [Intel SoC FPGA Embedded Development Suite](http://fpgasoftware.intel.com/soceds/18.0/?edition=standard&platform=linux&download_manager=dlm3)  
  

2. Follow the download and install instructions
 

### b - Building uboot  
  

1. Setup up the environment for the Bootloader build. Type at the terminal prompt.  

        $ ./intelFPGA/18.0/embedded/embedded_command_shell.sh  
  
2. Launch bsp-editor  

        $ bsp-editor 
  
3. Create a new BSP  
  
        File --> New HPS BSP  

4. Reference the Preloader settings directory  

        Navigate to the /home/soceds/projects/arrow_ghrd/hps_isw_handoff/system_bd_sys_hps sub directory. Select "Open", then select "OK".

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/hps_isw_handoff_ghrd1.png" width="400" hspace="50" /> 

5. Generate the Preloader 

        Select "Generate" to create the Preloader project. Select "Exit" to close bsp-editor.

6. Build Preloader

        $ cd <hdl repository>/hdl/project/arrow_ghrd/tei0022/partial_source/software/spl_bsp
        $ make  
  
7. preloader-mkpimage.bin is located in the spl_bsp directory 

8. Build uboot

        $ cd <hdl repository>/hdl/project/arrow_ghrd/tei0022/partial_source/software/spl_bsp
        $ make uboot
  
9. u-boot.img is located in the spl_bsp/uboot-socfpga directory
  
<br>  

***

<br>

**[Next - Build Linux Kernel](https://github.com/ArrowElectronics/data-storm-daq/wiki/Linux-Kernel)**  
**[Return to Golden Hardware Reference Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/Golden-Hardware-Reference-Design)**  
**[Return - GSRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/Golden-System-Reference-Design-(GSRD))**
